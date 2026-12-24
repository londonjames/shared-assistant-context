# Scheduled writer and daily check

These are optional. Get the owner's approval for the sources, destinations, data types and schedule before enabling either job. Record the timezone and which writer owns each assistant/day. The assistant that reads live and the job that writes later can differ.

## Scheduled writer

1. Read only the authorized source for the local day. If the source is unavailable or incomplete, mark the gap. Don't treat missing data as no use. Skip days with confirmed no use. Count owner-originated sessions and messages; record app counts or clearly labeled estimates where available.
2. Redact secrets and apply privacy exclusions before any content is copied, stored or sent for processing. If an assistant has no transcript access, an approved digest or work summary can supply a short log row; it doesn't stand in for an archive. Don't send source material to an additional service without approval.
3. Produce the short log row. Use the same assistant/day key as the live writer and update in place after checking for an existing row. A retry must not overwrite a newer human edit or duplicate a row. Preserve `Lasting` entries and other updates the job didn't author. Read back key fields before calling it saved.
4. Skip archive writes unless separately approved. If enabled, write redacted, approved material in chronological chunks; use stable source IDs or checkpoints to avoid duplicate chunks after retries. Mark `Complete` and link the page only once verified. If older text must be edited or removed, get the relevant authorization first.
5. Start with a few days and verify coverage. A short one-time backfill is optional; the original setup used up to 30 days of log rows and 7 days of archives, only where sources were accessible. This is a limit, not a promise or a reason to broaden access.

## Daily check

A single designated assistant can review yesterday's log and unresolved inbox items. Deduplicate against canonical records, move owner-confirmed `Lasting` facts to the existing private Memories database without creating duplicates, and keep a source and date. An incomplete row or an approval-needed request should remain visible; contact the owner only for a consequential gap, unresolved conflict, or action that needs a decision. Keep routine health checks quiet after verifying they worked.

Check for updates using [Notion's setup changelog](https://developers.notion.com/prompts/setup/changelog) or the update mode of its setup-guide tool. Propose changes to the private operating guide or the installed instructions; don't install them silently. Notion's daily memory loop looks at approved sources for durable memories and useful artifacts, not full transcripts. Keep it separate from a workspace's optional archive writer.
