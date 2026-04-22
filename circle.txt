import os
import re
import asyncio
import logging
import subprocess
import tempfile
from pathlib import Path

from dotenv import load_dotenv
from telegram import Update
from telegram.ext import (
    ApplicationBuilder,
    ContextTypes,
    MessageHandler,
    CommandHandler,
    filters,
)

# ---------------------------------------------------------------------------
# Configuration
# ---------------------------------------------------------------------------
load_dotenv()
BOT_TOKEN = os.getenv("BOT_TOKEN")

MAX_FILE_SIZE_BYTES = 20 * 1024 * 1024
CIRCLE_SIZE = 400
MAX_DURATION_SECONDS = 60

logging.basicConfig(
    format="%(asctime)s | %(levelname)s | %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger(__name__)


# ---------------------------------------------------------------------------
# Get video duration via FFprobe
# ---------------------------------------------------------------------------
def get_duration(input_path: str) -> float:
    """Return video duration in seconds (0.0 if unknown)."""
    result = subprocess.run(
        [
            "ffprobe", "-v", "error",
            "-show_entries", "format=duration",
            "-of", "default=noprint_wrappers=1:nokey=1",
            input_path,
        ],
        capture_output=True,
        text=True,
    )
    try:
        return float(result.stdout.strip())
    except ValueError:
        return 0.0


# ---------------------------------------------------------------------------
# Convert with live progress via asyncio subprocess
# ---------------------------------------------------------------------------
async def convert_to_circle_async(
    input_path: str,
    output_path: str,
    on_progress=None,   # async callable(percent: int)
) -> None:
    """
    Convert video to a 400×400 circle video note using asyncio subprocess
    so the event loop stays unblocked during encoding.

    Speed tweaks:
    - `-preset ultrafast`  fastest x264 preset
    - `-threads 0`         use all CPU cores
    - `-crf 28`            slightly lower quality, faster encode
    - `-progress pipe:1`   real-time progress timestamps on stdout
    """
    duration = get_duration(input_path)

    vf = (
        f"scale='if(gt(iw,ih),{CIRCLE_SIZE}*iw/ih,{CIRCLE_SIZE})'"
        f":'if(gt(iw,ih),{CIRCLE_SIZE},{CIRCLE_SIZE}*ih/iw)',"
        f"crop={CIRCLE_SIZE}:{CIRCLE_SIZE}"
    )

    cmd = [
        "ffmpeg", "-y",
        "-i", input_path,
        "-t", str(MAX_DURATION_SECONDS),
        "-vf", vf,
        "-c:v", "libx264",
        "-preset", "ultrafast",
        "-crf", "28",
        "-threads", "0",
        "-c:a", "aac",
        "-b:a", "96k",
        "-movflags", "+faststart",
        "-pix_fmt", "yuv420p",
        "-progress", "pipe:1",
        "-nostats",
        output_path,
    ]

    process = await asyncio.create_subprocess_exec(
        *cmd,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )

    time_pattern = re.compile(rb"out_time_ms=(\d+)")
    last_percent = -1
    cap = min(duration, MAX_DURATION_SECONDS) if duration > 0 else 0

    while True:
        line = await process.stdout.readline()
        if not line:
            break
        match = time_pattern.match(line.strip())
        if match and cap > 0 and on_progress:
            elapsed_sec = int(match.group(1)) / 1_000_000
            percent = min(int(elapsed_sec / cap * 100), 99)
            if percent != last_percent:
                last_percent = percent
                await on_progress(percent)

    await process.wait()

    if process.returncode != 0:
        err = (await process.stderr.read()).decode()
        raise RuntimeError(f"FFmpeg error:\n{err}")

    if on_progress:
        await on_progress(100)


# ---------------------------------------------------------------------------
# Progress bar helper
# ---------------------------------------------------------------------------
def make_bar(percent: int, length: int = 12) -> str:
    filled = int(length * percent / 100)
    return f"[{'█' * filled}{'░' * (length - filled)}] {percent}%"


# ---------------------------------------------------------------------------
# Handlers
# ---------------------------------------------------------------------------
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    await update.message.reply_text(
        "👋 Send me a video and I'll turn it into a Telegram circle video!\n\n"
        "⚠️ Maximum file size: 20 MB\n"
        f"⏱ Maximum duration used: {MAX_DURATION_SECONDS} seconds\n\n"
        "⚖️ Бот не несёт ответственности за контент, который присылают пользователи."
    )


async def handle_video(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    message = update.message
    video = message.video or message.document

    if video is None:
        await message.reply_text("Please send a video file.")
        return

    # ------------------------------------------------------------------
    # Size check
    # ------------------------------------------------------------------
    file_size = video.file_size or 0
    if file_size > MAX_FILE_SIZE_BYTES:
        size_mb = file_size / (1024 * 1024)
        await message.reply_text(
            f"❌ Your video is too large ({size_mb:.1f} MB).\n"
            "Telegram's Bot API limit is 20 MB. Please compress and try again."
        )
        return

    status_msg = await message.reply_text("📥 Downloading… " + make_bar(0))

    with tempfile.TemporaryDirectory() as tmp_dir:
        input_path = os.path.join(tmp_dir, "input_video")
        output_path = os.path.join(tmp_dir, "circle.mp4")

        try:
            # --- Download ---
            tg_file = await context.bot.get_file(video.file_id)
            await tg_file.download_to_drive(input_path)
            await status_msg.edit_text("📥 Download complete ✅\n⚙️ Converting… " + make_bar(0))

            # --- Convert with live progress ---
            last_edit: list[int] = [-1]

            async def on_progress(percent: int) -> None:
                # Edit only every 10% to stay within Telegram rate limits
                if percent == 100 or percent - last_edit[0] >= 10:
                    last_edit[0] = percent
                    try:
                        await status_msg.edit_text(
                            "📥 Download complete ✅\n"
                            f"⚙️ Converting… {make_bar(percent)}"
                        )
                    except Exception:
                        pass   # ignore "message not modified" errors

            await convert_to_circle_async(input_path, output_path, on_progress=on_progress)

            # Output size guard
            out_size = Path(output_path).stat().st_size
            if out_size > MAX_FILE_SIZE_BYTES:
                await status_msg.edit_text(
                    "❌ The converted video exceeds 20 MB. "
                    "Please send a shorter or lower-resolution clip."
                )
                return

            await status_msg.edit_text(
                "📥 Download complete ✅\n"
                "⚙️ Conversion complete ✅\n"
                "📤 Sending…"
            )

            with open(output_path, "rb") as f:
                await message.reply_video_note(video_note=f)

            await status_msg.delete()

        except RuntimeError as exc:
            logger.error("Conversion failed: %s", exc)
            await status_msg.edit_text(
                f"❌ Conversion failed. Make sure the file is a valid video.\n{exc}"
            )
        except Exception as exc:
            logger.exception("Unexpected error")
            await status_msg.edit_text(f"❌ An unexpected error occurred: {exc}")


# ---------------------------------------------------------------------------
# Entry point
# ---------------------------------------------------------------------------
def main() -> None:
    if not BOT_TOKEN:
        raise ValueError("BOT_TOKEN is not set. Please check your .env file.")
    app = ApplicationBuilder().token(BOT_TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.VIDEO | filters.Document.VIDEO, handle_video))
    logger.info("Bot is running…")
    app.run_polling()


if __name__ == "__main__":
    main()