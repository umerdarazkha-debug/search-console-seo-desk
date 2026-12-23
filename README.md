# SEO Desk: a Google Search Console app you install from Claude Desktop

A one-file app that reads your Google Search Console Performance exports and shows which folders and pages lost clicks, why each one dropped (lost rank, lost clicks at the same rank, or less demand), and which pages probably need a better title. When you install it with **Install as app** in Claude Desktop, it can ask Claude to explain a drop or write new title tags, using your own Claude plan.

The repo has the app, made-up sample data and the 12 prompts that build it step by step in a Claude chat. The full walkthrough is in [this X article](https://x.com/umerdarazkha/status/2127657789489315889).

![SEO Desk Drops tab with the /blog/ folder open](images/03-drops-blog-open.png)

- **One HTML file.** No build step, no server, no API key.
- **Your data stays on your device.** The app reads the CSV files you choose. It saves the last files and your copied titles in local storage and sends nothing anywhere. The only exception is the Claude buttons: pressing one sends that page's numbers to Claude on your account.
- **Never needs full access.** It doesn't run programs or read files you didn't pick.

## What it does

| Tab | What you get |
|---|---|
| **Drops** | Clicks, impressions, CTR and average position for both periods, grouped by first URL folder (`/blog/`, `/compare/`, `/tools/`) and sorted by lost clicks. Each page gets a label. |
| **Explain** | Shows the exact prompt for the selected page, then asks Claude when you press the button: what most likely changed, how to check it in five minutes, one fix to try, or "don't touch". |
| **Titles** | Lists every "Lost clicks, same rank" page with a button that returns 3 title tags under 60 characters, plus a quick box and a log of titles you copied with the date. |
| **Settings** | The columns it matched, what it stores and a Clear data button. |

The labels:

- **Lost rank:** average position worse by 2 or more.
- **Lost clicks, same rank:** position within 1, CTR down by a quarter or more. Usually a title, snippet or results page change.
- **Less demand:** impressions down by a quarter or more, position within 1. Fewer people searched. Don't rewrite the page.
- **Fine:** everything else.

Before any table shows, the app checks the files: it finds two periods, flags duplicate pages, warns when a file hits Search Console's 1,000-row export limit, hides rows under 50 impressions in both periods and shows the click totals so you can compare them with the report.

## Try it in 30 seconds

```bash
git clone https://github.com/umerdarazkha-debug/search-console-seo-desk
cd search-console-seo-desk
open seo-desk.html        # Windows: start seo-desk.html
```

Click **Choose files** and pick both files in `sample/`. They describe a made-up coffee gear shop on example.com, so every number is invented.

In a normal browser, Drops, Titles and Settings work. The Claude buttons only answer when the file runs inside Claude Desktop, and until then they say so.

## Use it with your own data

1. In Search Console, open **Performance**, then **Search results**.
2. Click the date filter, choose **Compare** and set two ranges of the same length (for example, last 7 days against the 7 days before).
3. Export as CSV from the **Pages** tab, then again from the **Queries** tab.
4. Drop both files on the app.

The app matches columns by name (`<period> Clicks`, `<period> Impressions`, `<period> CTR`, `<period> Position`), which is how an English compare export is labelled. If you export in another language, ask Claude to add your header names.

## Install it as a desktop app

**Install as app** is a beta feature Anthropic released on November 24, 2026. It turns a Claude artifact into an app with its own icon and window on macOS or Windows. You need Claude for Mac or Windows version 6.28899.0 or later. It is not available in the browser, on Linux or on mobile. See [Anthropic's launch post](https://claude.com/resources/articles/install-as-app) and the [Help Center guide](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app).

Two ways to get SEO Desk there:

- **Start from this file.** In a Claude Desktop chat, attach `seo-desk.html` and ask: "Make this file an artifact exactly as it is." Then right click the artifact (or open its title menu), choose **Install as app**, then **Install**.
- **Build your own version.** Paste the prompts in [PROMPTS.md](PROMPTS.md) one at a time. You end up with the same app, shaped to how you work.

When the app asks for permissions, allow only what you use: notifications (weekly reminder), menu bar item or system tray icon (headline number) and keyboard shortcuts (quick box). Say no to full access.

This file covers the four tabs. The menu bar line, the Monday reminder and the global shortcut use features that only installed apps have, so you add them after installing with prompts 7, 9 and 10.

Every Claude request the app makes counts toward your plan's usage limits, which is why Claude only runs when you press a button.

## Files

```
seo-desk.html            the app
PROMPTS.md               the 12 prompts that build it in a Claude chat
sample/                  made-up Pages and Queries exports (example.com)
images/                  screenshots
fonts/                   Inter and JetBrains Mono (SIL Open Font License 1.1, see fonts/OFL-*.txt)
```

## Limits

- It reads the compare-mode CSV export only. It doesn't connect to the Search Console API.
- Search Console exports stop at 1,000 rows, so on a large site small pages are missing and the sums come out lower than the report totals. The app warns you when a file hits the limit.
- Claude's answers are based on Search Console numbers only. Claude hasn't read the page or seen the results page, so treat each answer as a lead to check, not a diagnosis.
- Tested on the made-up sample files in a desktop browser, with the Claude calls simulated. Not yet run on a real Search Console export or as an installed app.

## Screenshots

| | |
|---|---|
| ![Drops tab](images/02-drops-folders.png) | ![Explain tab](images/04-explain.png) |
| ![Titles tab](images/05-titles.png) | ![Settings tab](images/06-settings.png) |

## Who made this

Built by [Umer Daraz Khan](https://umerdarazkha-debug.github.io/), an SEO and AI search consultant. If you'd like me to check how ChatGPT, Gemini, Perplexity and Google AI Overviews describe your business, see the [AI Search Visibility Audit](https://umerdarazkha-debug.github.io/#audit).

## License

MIT for the code. Fonts are under the SIL Open Font License 1.1.
