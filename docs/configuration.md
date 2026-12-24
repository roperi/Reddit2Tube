# Configuration

`.env.example` is the complete configuration reference. The most important
values are:

| Variable | Purpose |
| --- | --- |
| `DATABASE_FILE` | SQLite file used to prevent duplicate processing |
| `DOWNLOAD_DIR` | Directory for downloaded media |
| `REDDIT_CLIENT_ID` / `REDDIT_CLIENT_SECRET` | Reddit application credentials |
| `REDDIT_USERNAME` / `REDDIT_PASSWORD` | Reddit account used by PRAW |
| `REDDIT_USER_AGENT` | Descriptive Reddit API user agent |
| `CLIENT_SECRETS_FILE` | Google OAuth desktop-client JSON file |
| `SCOPES` | Comma-separated YouTube OAuth scopes |

## Reddit cookies

For Reddit anti-bot challenges, configure exactly one of
`REDDIT_COOKIES_FROM_BROWSER` or `REDDIT_COOKIES_FILE`. Cookie contents are
never logged. Keep `.env`, `config/`, and cookie files private.

Reddit-hosted videos are downloaded from the direct `v.redd.it` media URL
returned by the Reddit API, so `yt-dlp` does not call Reddit's JSON metadata
endpoint. This avoids the `Your IP address is unable to access the Reddit API`
error that can occur even when browser cookies are valid. Cookies are only
necessary when a submission has no direct media URL.

If yt-dlp reports `Account authentication is required`, log into Reddit in
Firefox on the machine running Reddit2Tube and add this to `.env`:

```dotenv
REDDIT_COOKIES_FROM_BROWSER=firefox
```

Use another browser name (`chrome`, `chromium`, `brave`, `edge`, ...) if that is
your logged-in browser; see yt-dlp's `--cookies-from-browser` documentation for
the full list. To select a specific profile, use `browser:/absolute/path/to/profile`.
Cookies are optional: if the configured browser or profile cannot be read or
decrypted, Reddit2Tube logs a warning and continues without cookies.

On Linux, Chromium-based browsers (Chromium, Chrome, Brave, Edge) encrypt cookies
with the desktop keyring, and yt-dlp needs the `secretstorage` package to read
them. Install the optional extra:

```bash
uv sync --extra cookies          # uv
pip install "reddit2tube[cookies]"   # pip
```

Firefox and cookie-file exports do not need it.
For a server without a local
browser, export the logged-in Reddit cookies in Mozilla/Netscape format and set
`REDDIT_COOKIES_FILE=/absolute/path/to/reddit-cookies.txt` instead. Set only one
cookie option, then rerun your original command. If authentication still fails,
refresh the browser login or export fresh cookies.

The `REDDIT_USERNAME` and `REDDIT_PASSWORD` settings authenticate PRAW's API
requests; yt-dlp uses a separate session and needs these browser cookies.
See the [yt-dlp cookie FAQ](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#how-do-i-pass-cookies-to-yt-dlp)
for export instructions.

## Templates

Copy the examples into `templates/` and customize them:

```bash
mkdir -p templates
cp examples/templates/* templates/
```

Both templates use Python `str.format` fields. Available fields include:
`title`, `id`, `author`, `selftext`, `url`, `score`, `num_comments`,
`created_utc`, `subreddit`, `is_self`, `link_flair_text`, and `locked`.

Deleted Reddit accounts render as `[deleted]`. Titles longer than 70 characters
are shortened before template rendering.

## Command-line options

| Option | Default | Description |
| --- | --- | --- |
| `--subreddit_name` | — | Subreddit to query |
| `--reddit_num_submissions` | `2` | Number of top submissions to inspect |
| `--time_filter` | `day` | Reddit period, such as `day` or `week` |
| `--category` | `22` | YouTube category ID |
| `--privacy_status` | `private` | `private`, `unlisted`, or `public` |
| `--made_for_kids` | off | Set YouTube’s self-declared kids flag |
| `--just_download` | off | Skip YouTube authentication and upload |
| `--verbose` | off | Enable debug logging |
| `--troubleshooting-upload` | off | Private, long-form-only uploads with a six-attempt UTC-day cap |
| `--retry-failed` | off | Re-upload videos recorded as pending after a failure |

The troubleshooting upload profile is temporary and opt-in. It validates and
fully decodes each candidate with `ffprobe`/`ffmpeg`, skips likely Shorts, and
records upload-attempt reservations in SQLite before starting an upload. It
requires both `ffprobe` and `ffmpeg` to be available on `PATH`.

The process exits non-zero for invalid configuration or failed submissions.
Independent submissions continue to be attempted, and the final log includes a
run summary.

## Other entrypoints

The original script and the module form take the same options as the `reddit2tube` command:

```bash
uv run --locked python Reddit2Tube.py --subreddit_name cats --just_download
uv run --locked python -m reddit2tube --subreddit_name cats --just_download
```
