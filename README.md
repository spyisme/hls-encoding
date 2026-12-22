# HLS Cloud Encoder

This project packages recorded lessons as HTTP Live Streaming (HLS) video and uploads them to Cloudflare R2 for embedded playback.

Zoom records each lesson, and a separate workflow backs up the original MP4 to Google Drive. This repository handles the next step, from selecting a recording to publishing the stream. The lesson site embeds the player separately.

## From recording to playback

1. Upload a local video or paste a Google Drive sharing link into the dashboard. The Express server dispatches a GitHub Actions job to fetch the recording.
2. FFmpeg creates **one source-quality rendition**. It copies the video stream without re-encoding it and converts the first audio track to stereo AAC when present.
3. The workflow uses rclone to upload the master playlist (`master.m3u8`), its media playlist (`source.m3u8`), the video segments (`.ts`), and a poster image (`thumbnail.jpg`) to R2.
4. To preview the lesson, open **Stream Player** in the dashboard and paste the URL of `master.m3u8`.

## Why R2?

R2 charges no egress fees for streaming data out of storage. Storage and requests can still incur charges, and Infrequent Access adds retrieval fees. See [Cloudflare’s R2 pricing](https://developers.cloudflare.com/r2/pricing/).

## Setup

Follow the [setup guide](./steps.md) to configure GitHub Actions, connect R2, and run the dashboard locally.

The cloud encoding architecture was inspired by developedbyed on YouTube.
