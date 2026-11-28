# Databases

Create these three databases in Notion. Field names must match the instructions.

## Assistant log

- **Name** (title): "Assistant, YYYY-MM-DD"
- **Assistant** (select): one option for each assistant you use
- **Date** (date): the day the row covers
- **Summary** (text): up to 5 short lines on what was decided, done and learned
- **Topics** (text): projects, companies and subjects, comma separated
- **People** (text): full names, comma separated
- **Open loops** (text): what is waiting, and on whom
- **Lasting** (text): preferences, corrections and standing facts
- **Sessions** (number): conversations that day
- **Messages** (number): messages you sent that day
- **Minutes** (number): time in use, where the app shows it
- **Usage counted by** (select): App count, Assistant estimate
- **Raw archive** (relation to Assistant archive)
- **Updated** (last edited time)

Useful views: Last two days (Date on or after yesterday, sorted by Date), and two bar charts of Messages and Sessions summed by Assistant, which show which assistants you lean on.

## Assistant archive

- **Name** (title): the same name as the log row
- **Assistant** (select): the same options as the log
- **Date** (date)
- **Complete** (checkbox): ticked once the whole day is on the page
- **Words** (number)
- **Log row** (relation to Assistant log, two-way with Raw archive)
- **Updated** (last edited time)

The conversation goes in the page body.

## Assistant inbox

- **Request** (title): one line
- **From** (select): the assistant that asked
- **To** (select): the assistant that should do it, or Any
- **Status** (select): Open, Doing, Done, Needs approval, Declined
- **Details** (text): what is needed and why, with links
- **Reply** (text): what was done, or why not
- **Due** (date, optional)
- **Log row** (relation to Assistant log, optional)
- **Created** (created time)

Useful view: a board of items not Done or Declined, grouped by To.
