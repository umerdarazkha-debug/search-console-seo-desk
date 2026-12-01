# The 12 prompts

Run these in order in one Claude Desktop chat. Each one builds on the last. `seo-desk.html` in this repo is roughly what steps 3 to 7 produce, so you can also start from that file and paste only the steps you want.

## Step 1: Check you have it

Paste into a new chat in Claude Desktop so Claude knows the job and the rules before it builds anything.

```
I want to build a small desktop app as an artifact and then install it with
"Install as app" in Claude Desktop.

The app is an SEO desk for one website that reads Google Search Console
Performance report exports. Before we write anything, tell me:
1. What an installed artifact app can do with default permissions only.
2. Which features need me to click Allow (notifications, menu bar item,
   keyboard shortcuts, floating window, full access).
3. Which of those this app actually needs.
4. Whether the app's saved data should use personal or shared storage.

Rules for the whole build: it must never need full access to my computer,
and my Search Console data uses personal storage only.
Everything it reads, I give it by uploading a file.
```

## Step 2: Get your data out of Search Console

In Search Console: Performance, Search results, date filter, Compare, two ranges of the same length. Export once from the Pages tab and once from the Queries tab, then attach both CSV files with this prompt.

```
Here are two Google Search Console Performance report exports (Pages and
Queries) in compare mode.

Before any analysis:
1. List every column in each file exactly as written.
2. Tell me which columns hold the earlier period and which the later one.
3. Count the rows in each file. If either has 1,000 rows, warn me that the
   export is probably truncated.
4. Tell me anything odd: empty rows, totals rows, percent signs, commas in
   numbers, zeros that might have been "~" or "-" in the report.

Do not guess a column's meaning. If a header is unclear, ask me.
```

## Step 3: The shell

Builds the empty app. Upload your files afterwards and check the status line shows the right names and date ranges.

```
Build the app as a single artifact. Call it "SEO Desk".

Layout:
- An upload area at the top: "Drop your Pages and Queries CSV here."
- Under it, four tabs: Drops, Explain, Titles, Settings.
- A status line at the bottom: file names loaded and their date ranges.

Rules:
- Parse the CSV files inside the app.
- Save the last loaded files and settings in personal storage, so only I can
  see them, and give me a "Clear data" button in Settings.
- Use the column mapping we agreed. Show it in Settings so I can fix it if
  Search Console changes its headers or I export in another language.
- If a file doesn't match, show a plain error that names the missing column.
  Never fill in a number.
```

## Step 4: Make it check the files before it shows anything

Adds the check that runs before any table shows. Bad files make confident wrong charts.

```
Add a check that runs every time files are loaded, before any table shows.

Check:
- Both periods are the same number of days.
- Show the sum of clicks per period from the Pages file, and remind me to
  compare it with the totals above the chart in Search Console. They only
  match when the export has fewer than 1,000 rows, because report totals
  include rows the export cuts off.
- No page appears twice.
- If a file has exactly 1,000 rows, show a yellow note: "Search Console
  export limit reached. Smaller pages may be missing."
- Flag rows with under 50 impressions in both periods as "too small to judge"
  and hide them from the drop table by default.

If any check fails, show a red banner with the reason and stop there.
```

## Step 5: The drop table

The screen you look at every week.

```
Build the Drops tab.

For each page: clicks before, clicks after, change in clicks, change in
percent, average position before and after, impressions before and after,
CTR before and after.

Group pages by their first folder in the URL (for example /blog/, /tools/,
/vs/). Each folder row shows its totals and opens to show its pages.

Sort folders by lost clicks, biggest loss first.

Add a label column with these rules, and show the rule on hover:
- "Lost rank": average position worse by 2 or more.
- "Lost clicks, same rank": position within 1, CTR down by a quarter or more.
- "Less demand": impressions down by a quarter or more, position within 1.
- "Fine": everything else.

At the top, one line: "This week vs last: X clicks (Y%). Biggest folder
loss: /folder/ (Z clicks)."
```

## Step 6: The explainer, with Claude inside the app

Claude answers inside the app, using your Claude plan, only when you press the button.

```
Build the Explain tab.

When I click a page in the Drops tab, add an "Explain" button. When pressed,
the app asks Claude, using my Claude account, with:
- The page URL
- Its before and after numbers and its label
- If I add it, a queries export for that one page, with before and after
  clicks, impressions and average position. (The site wide Queries file
  doesn't say which page each query belongs to. In Search Console I click
  the page row, open the Queries tab and export.)

Ask Claude to answer in this shape:
1. What most likely changed, in two sentences.
2. What would prove or disprove that, which I can check in five minutes
   (for example: a competitor's new page, an AI Overview on the query,
   a seasonal dip in impressions, a title change on my side).
3. One fix to try first. Only one.
4. "Don't touch" if the page is labelled Less demand or Fine, because
   Google advises against changing content that already performs well.

Rules:
- Only explain a page when I press the button. Never run it on every page,
  because each request uses my plan.
- Show "based on Search Console numbers only, Claude has not read the page"
  under every answer.
- Save each answer with the date so I can compare weeks.
```

## Step 7: The title box on a keyboard shortcut

For pages that rank the same but get fewer clicks: usually the title tag or meta description.

```
Build the Titles tab and a small quick box.

Quick box:
- Opens with a global keyboard shortcut (suggest one that doesn't clash with
  common Mac and Windows shortcuts, and let me change it in Settings).
- One text field: I paste a page title and, if I want, its main query.
- Claude returns 3 new title tags under 60 characters:
  1. One that answers the query in the first 4 words.
  2. One with a number or the year 2026.
  3. One that names who the page is for.
- Each shows its character count and a copy button.

Titles tab:
- Lists every "Lost clicks, same rank" page with a "Suggest titles" button.
- Logs titles I copied with the date, so I can check CTR in two weeks.

Ask for the keyboard shortcut permission only when I turn the quick box on.
```

## Step 8: Install, and allow only what it needs

Right click the artifact in Claude Desktop (or open its title menu), choose Install as app, then Install. Then ask this in the same chat. Allow notifications, the menu bar item and keyboard shortcuts only if you use them. Say no to full access.

```
I just installed SEO Desk. List every permission it will ask me for, why it
needs each one, and what breaks if I say no.

Then confirm in plain words: this app never asks for full access to my
computer, never runs programs and never reads files I didn't upload.
```

## Step 9: The menu bar line

Your headline number, visible without opening the app.

```
Add a menu bar item (system tray icon on Windows).

It shows one short line from the last loaded files, for example:
"Clicks -12% · /blog/ -340"

Clicking it opens a small menu:
- Open SEO Desk
- This week: total clicks before and after
- Top 3 folder losses
- Load new files

If no files are loaded, show "SEO Desk: load this week's files".
```

## Step 10: The Monday reminder

The app can't log into Search Console for you, so it reminds you to export.

```
Add a weekly reminder.

Every Monday at 10:00 my local time, if the app is running, send a
notification: "SEO Desk: export last 7 days vs the 7 days before, then load
the files."

Clicking it opens the app on the upload area.

In Settings, let me change the day and time, or turn it off.

If the app was not running at that time, show the reminder once the next
time I open it.
```

## Step 11: Change it by talking

Go back to the chat where you built the app. The installed app updates with the artifact. Repeat the rules every time.

```
Changes to SEO Desk after a week of use:
1. In the Drops tab, add a "Compare to 4 weeks ago" toggle using a third
   file I can upload.
2. Let me pin up to 10 pages that make money (pricing, alternatives,
   comparison pages). Show them first in every tab whatever their change.
3. Add an "Export report" button that copies a short summary for Slack:
   total change, top 3 folder losses, top 3 wins, fixes logged this week.

Keep every rule from before: no full access, personal storage only, Claude
only runs when I press a button, never fill in missing numbers.
```

## Step 12: Share it with your team

A teammate who installs it uses their own Claude plan. Run this before you share the link.

```
I'm about to share SEO Desk with my team. Check the app and tell me:
1. Which data uses personal storage and which uses shared storage. Anything
   with Search Console numbers must be personal.
2. Is there anything in the app that names my site, my numbers or clients?
3. Write a 5 line "how to use it" note I can send with the link.
```
