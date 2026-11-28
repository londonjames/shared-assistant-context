# Nightly job

For an assistant that can't write to Notion itself but keeps its conversations somewhere a script can read, such as local session files or its own database.

1. **Read the day.** Collect the conversations from the day that just ended, in your time zone. Count sessions and the messages you sent. Skip days with no use, so a missing row means no use
2. **Remove secrets.** Before anything leaves your machine, replace passwords, keys, one-time codes and long digit runs (account, card and ID numbers) with [removed]
3. **Summarise.** Send the transcript to a model with a tool or JSON schema that returns Summary, Topics, People, Open loops and Lasting. Ask it to leave out other people's health, money and private matters. Keep each field under 2,000 characters, Notion's limit for a text property
4. **Write the log row.** Look for a row with the same Name first and update it if found, so a rerun never makes a second row
5. **Write the archive page (optional).** On a rerun, replace the old page rather than adding to it. Notion takes at most 100 blocks per request, so write long days in parts, then tick Complete and link the page to the log row
6. **Backfill once.** On the first run, write log rows for the last 30 days and archive pages for the last 7 days only. After that, run once a day, early enough that the rows are there before your first conversation

Schedule it with cron, launchd, Task Scheduler or any job runner you already use.
