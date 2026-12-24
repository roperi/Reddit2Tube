# Reddit2Tube

![CI](https://github.com/roperi/Reddit2Tube/actions/workflows/ci.yml/badge.svg)

Repost a subreddit's top videos to your YouTube channel with one command. Reddit2Tube picks the
top posts for a period, downloads their videos, writes each YouTube title and description from
your templates, uploads them, and remembers what it has already uploaded.

It is for people comfortable with a terminal who have the right to republish the videos, such as
moderators or creators collecting their community's own clips. You can also use it only to
download. [Get started](#quick-start).

## Not for you if

- **You do not have permission to republish the videos.** Most videos on Reddit belong to
  someone else. Reddit2Tube does not check rights.
- **You want it to choose or check content.** It takes whatever is top, with no filter for
  adult or unsuitable material. Uploads are private unless you say otherwise, so look first.
- **You want videos hosted outside Reddit.** It handles Reddit-hosted videos only and skips
  links to other sites.
- **You want a hosted service or a graphical interface.** It is a command-line program that you
  set up with your own Reddit and Google credentials.

## Before you start

Check that you can get both sets of credentials, because neither is instant or guaranteed:

- **Reddit:** you need API credentials. Read Reddit's
  [Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy)
  for how new access is granted.
- **YouTube (only for uploading):** you need your own Google Cloud project. YouTube limits how
  much you can upload, and may keep uploads from unaudited projects private. See the
  [upload API documentation](https://developers.google.com/youtube/v3/docs/videos/insert).

Respect Reddit's, YouTube's and content owners' terms, copyright and community rules.

## Quick start

You need Python 3.10 or newer, [uv](https://docs.astral.sh/uv/getting-started/installation/) and
[FFmpeg](https://ffmpeg.org/download.html) (`ffmpeg` and `ffprobe`). Type these commands in a
terminal.

1. Download and install:

   ```bash
   git clone https://github.com/roperi/Reddit2Tube.git
   cd Reddit2Tube
   uv sync --locked
   ```

2. Create your settings and templates:

   ```bash
   cp .env.example .env
   mkdir -p templates
   cp examples/templates/* templates/
   ```

3. Get Reddit credentials from <https://www.reddit.com/prefs/apps/> (a "script" application).
   Open `.env` in a text editor and fill in the five `REDDIT_` values at the top of that section.

4. Try it without uploading:

   ```bash
   uv run --locked reddit2tube --subreddit_name cats --reddit_num_submissions 3 --just_download
   ```

   This looks at the top 3 posts of the day and downloads those that are Reddit videos, so you
   may get fewer than 3. They go to `/tmp/reddit2tube`.

5. Set up YouTube. In Google Cloud, create a project, enable **YouTube Data API v3**, add the
   upload scope to the OAuth consent screen, create an OAuth client ID for a **desktop
   application**, and save its JSON file as `config/client_secret.json`
   (create the `config` folder first).

6. Upload one video as private:

   ```bash
   uv run --locked reddit2tube --subreddit_name cats --reddit_num_submissions 1
   ```

   The first time, a browser opens so you can authorize your channel. If the top post is not a
   Reddit video, try a higher number.

Change what the title and description say by editing the files in `templates/`.

## Good to know

- A video is recorded as uploaded only after YouTube accepts it. A failed upload is kept and can
  be retried with `uv run --locked reddit2tube --retry-failed`.
- Download-only runs are not recorded, so the same video can be downloaded again.
- Some videos need your Reddit browser cookies. See
  [Reddit cookies](docs/configuration.md#reddit-cookies).

## More

- [Configuration, templates and options](docs/configuration.md)
- [Retries and scheduling](docs/running.md)
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md) and [changelog](CHANGELOG.md)

Never commit `.env`, OAuth files, cookies, databases, downloaded videos or logs.

## License

[MIT License](LICENSE).
