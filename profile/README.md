# YouTubeTranscript.net

**Every word of any YouTube video, as text.** Paste a link to a video, a Short, a playlist or a whole channel and get the transcript with a timestamp on every line. Search it, copy it, or download TXT, SRT, VTT, CSV, JSON, Markdown or PDF. Videos without captions are transcribed from the speech, at the same price.

Everyone gets 3 free credits a day, with no account and no credit card. One credit covers up to 5 minutes of video.

## Use it

| Page | What it does |
| --- | --- |
| [Get a transcript](https://youtubetranscript.net/) | One video in about two seconds, in any caption language the video has |
| [Bulk transcripts](https://youtubetranscript.net/bulk) | A playlist, a channel, a list of links or a CSV, up to 50 videos per batch, as one ZIP or one CSV |
| [YouTube Channel ID Finder](https://youtubetranscript.net/youtube-channel-id-finder) | A channel link or @handle to its permanent channel ID and uploads playlist ID, free, no sign-up |
| [Chrome extension](https://chromewebstore.google.com/detail/youtube-transcript/oegenacmchmplkfhmeodchfpcffcjpdf) | The transcript next to the YouTube player: read along, search, copy and download |
| [Pricing](https://youtubetranscript.net/pricing) | One-time credit packs from 200 credits for $10, valid 12 months, no subscription |
| [YouTube Transcript API](https://youtubetranscript.net/api) | REST API with API keys and an OpenAPI 3.1 description, using the same credits as the website |

Watch the [2-minute demo of the Chrome extension](https://www.youtube.com/watch?v=tww0z0RJce8) on YouTube.

## Official SDKs

Every SDK reads `YTT_API_KEY`, waits for long jobs, retries safely with an `Idempotency-Key`, and raises one error type that carries the error code.

| Language | Install | Repository |
| --- | --- | --- |
| Python | `pip install youtubetranscript-net` | [youtubetranscript-python](https://github.com/youtube-transcript/youtubetranscript-python) |
| JavaScript / TypeScript | `npm install youtubetranscript-net` | [youtubetranscript-js](https://github.com/youtube-transcript/youtubetranscript-js) |
| Go | `go get github.com/youtube-transcript/youtubetranscript-go` | [youtubetranscript-go](https://github.com/youtube-transcript/youtubetranscript-go) |
| Rust | `cargo add youtubetranscript-net` | [youtubetranscript-rust](https://github.com/youtube-transcript/youtubetranscript-rust) |
| Ruby | `gem install youtubetranscript-net` | [youtubetranscript-ruby](https://github.com/youtube-transcript/youtubetranscript-ruby) |
| PHP | `composer require youtubetranscript-net/youtubetranscript-net` | [youtubetranscript-php](https://github.com/youtube-transcript/youtubetranscript-php) |
| Java | `implementation("net.youtubetranscript:youtubetranscript-net:0.1.1")` | [youtubetranscript-java](https://github.com/youtube-transcript/youtubetranscript-java) |
| C# / .NET | `dotnet add package youtubetranscript-net` | [youtubetranscript-dotnet](https://github.com/youtube-transcript/youtubetranscript-dotnet) |
| Elixir | `{:youtubetranscript_net, "~> 0.1"}` | [youtubetranscript-elixir](https://github.com/youtube-transcript/youtubetranscript-elixir) |

The [developer guide](https://youtube-transcript.github.io/) has a quick start for the API and every SDK.

---

YouTubeTranscript.net is an independent tool, not affiliated with YouTube or Google.
