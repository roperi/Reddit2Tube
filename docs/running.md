# Retries and scheduling

## How a submission is processed

```text
Reddit API
  -> filter video submissions
  -> render templates
  -> SQLite duplicate check
  -> yt-dlp download
  -> record pending upload (SQLite)
  -> YouTube upload (optional)
       -> success: record the upload
       -> failure: keep the pending row for --retry-failed
```

In upload mode the application records a submission in two stages. It writes a
pending row before uploading and marks the submission as uploaded only once
YouTube returns an upload ID. A failed or interrupted upload keeps its pending
row, so it can be retried later with `--retry-failed` regardless of whether the
submission is still in the listing window.

Download-only runs neither write pending rows nor mark submissions as uploaded.
Re-uploading a download-only video later therefore still depends on the
submission appearing in the top submissions again.

## Resuming failed uploads

Uploads that fail are recorded in the `pending_uploads` table in the SQLite
database. Retry them with:

```bash
uv run --locked reddit2tube --retry-failed
```

A retry reuses the recorded local file when it still exists, otherwise it
downloads the video again from the recorded URL. Pending rows written by older
versions store a Reddit permalink; those are resolved to a direct `v.redd.it`
media URL through the Reddit API when credentials are available. Because the
source URL and the rendered title and description are stored, retrying does not
need the submission to still be in the listing window. Retries use the current
command-line options for category, privacy status, and made-for-kids.

Add `--subreddit_name` to retry failures first and then process new submissions
in the same run:

```bash
uv run --locked reddit2tube --retry-failed --subreddit_name cats --time_filter day
```

Retry mode needs YouTube credentials, plus Reddit cookies only when a video has
to be downloaded again. It cannot be combined with `--just_download`. When
`--troubleshooting-upload` is also passed, retries respect the same six-attempt
UTC-day cap.

## Scheduled runs

For scheduled personal automation, call the installed command from cron or a
systemd timer with an absolute working directory and a private environment
file. Keep the process single-instance if multiple schedules could overlap.

Example cron entry:

```cron
0 5 * * 1 cd /path/to/Reddit2Tube && uv run --locked reddit2tube --subreddit_name cats --reddit_num_submissions 3 --time_filter week --privacy_status private
```

Start with `private` or `unlisted` uploads while validating templates, quota,
and content policy. YouTube upload quota is finite and can make a failed retry
expensive.

A failed upload is recorded rather than lost when the listing moves on. To
recover failures automatically, schedule a follow-up retry:

```cron
30 6 * * * cd /path/to/Reddit2Tube && uv run --locked reddit2tube --retry-failed
```
