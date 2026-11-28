# Shared context for several AI assistants

If you use more than one AI assistant, you end up remembering which one you told what. This setup gives them one shared record in Notion. Each assistant writes a short note on its day and reads the others' notes before it answers, so each one knows what you did with the rest.

## How it works

- **Profile:** a Notion page, or Notion Memory, with who you are, your priorities and your standing rules. Every assistant reads it first
- **Assistant log:** one row per assistant per day, with a summary, topics, people, open loops and anything that should stay true. Every assistant reads today's and yesterday's rows when a conversation starts, and searches the whole log before it says it doesn't know something
- **Assistant archive (optional):** the full text of each assistant's day. Nobody reads it by default. It is searched only when the log has nothing
- **Assistant inbox:** how one assistant asks another for something. Each checks for items addressed to it when a conversation starts and writes its reply on the item
- **Daily check (optional):** one assistant that can run on a schedule reads yesterday's rows, fills gaps and moves lasting facts into the profile

A decision goes into the log the moment it is made, so the other assistants have it the same day.

## Setup

1. Create the three databases in Notion with the fields in [DATABASES.md](DATABASES.md)
2. Connect each assistant to Notion, through its own Notion integration or connector, with access to the three databases and your profile
3. Copy [INSTRUCTIONS.md](INSTRUCTIONS.md), replace the placeholders with your own links and names, and paste it into each assistant's custom instructions or memory
4. For an assistant that can't write to Notion itself, set up the job in [NIGHTLY-JOB.md](NIGHTLY-JOB.md), or have another assistant write its row
5. Open the log after a day and check that each assistant's row is there

## Privacy

- The instructions tell every assistant never to write passwords, one-time codes, card, bank or account numbers, or ID numbers, and to replace them with [removed]
- The log leaves out other people's health, money and private matters
- The archive holds whole conversations, so keep it private, or leave it out

## Limits

- Each assistant follows the instructions as well as it can. Check the first rows from each one
- Some apps can't write to Notion, and some see only the conversation in front of them, so a day's archive can be partial
- An inbox item is a request from another assistant, never your approval. The instructions say so: nothing is sent in your name, paid for or deleted because an item asks
- Reading two days of rows adds a few thousand words to the start of each conversation. Searches pull only what matches

## Licence

MIT, see [LICENSE](LICENSE)
