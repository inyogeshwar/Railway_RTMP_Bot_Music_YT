# Production-Ready Telegram RTMP Bot

A highly optimized, multi-user Telegram bot for streaming to YouTube Live (or any RTMP server) via Railway.

## Features
- **Multi-Stream Support**: Each chat has its own isolated stream.
- **Railway Optimized**: Ultra-low CPU usage with custom ffmpeg flags.
- **Per-Chat Storage**: Files are stored in `storage/<chat_id>/`.
- **Robust Process Management**: Handles process killing and status checks safely.

## Commands
- `/start` - Show help menu.
- `/set_stream <key>` - Set your YouTube Stream Key.
- `/set_video <link>` - Set video from GDrive link (or just upload a file).
- `/set_audio <link>` - Set audio from GDrive link (or just upload a file).
- `/start_stream` - Begin the live stream.
- `/stop_stream` - Stop the live stream.
- `/status` - Check if your stream is running.
- `/logs` - View the last 200 lines of ffmpeg logs.

## 📂 How to Upload Files Manually
Instead of links, you can directly send files to the bot:
1. **Video:** Just send any `.mp4` or `.mkv` file to the chat. The bot will save it as the video source.
2. **Audio:** Just send any `.mp3` file to the chat. The bot will save it as the audio source.

## Deployment on Railway

1. **Fork/Upload** this repository to GitHub.
2. **Create a Service** on Railway connected to your repo.
3. **Set Environment Variables**:
    - `BOT_TOKEN`: Your Telegram Bot Token (from @BotFather).
4. **(Optional) Attach Volume**:
    - Mount a volume to `/app/storage` to keep files across restarts.

## Technical Specs
- **Base Image**: `python:3.11-slim`
- **FFmpeg Preset**: `veryfast`
- **Video Bitrate**: 1500k
- **Audio Bitrate**: 96k
- **Buffer**: 3000k

## Recommended YouTube Settings
For the best 24/7 experience, use these settings in your YouTube Live Dashboard:
- **Enable Auto-Start**: ✅ ON (Stream starts automatically)
- **Enable Auto-Stop**: ❌ OFF (Prevents stream end on small disconnects)
- **Enable DVR**: ✅ ON (Allows rewind)
- **Unlist Live Replay**: ✅ ON (Keeps channel clean)

## Troubleshooting
- **Stream not starting?** Check if your GDrive link is Public (Anyone with link).
- **Lag?** Ensure you are not running more than 2 streams on the free plan.
- **Stops after sometime?** Railway might have restarted. Just run `/start_stream` again.
