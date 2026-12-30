---
name: splatchat-meeting-bot
description: Send a Splatchat character into a video meeting (Google Meet, Microsoft Teams, Jitsi and others) as a talking participant. Use when launching a meeting bot, checking avatar_ready, or collecting the recording, notes and deliverables.
---

# Splatchat meeting bot

A Splatchat character joins the meeting as a participant with a face on camera and a voice. Use it when the user wants notes taken, an expert in the room, or their own character on a call they can't attend.

Needs scopes `characters` and `bots`: Characters and Meeting Bots on the Splatchat sign-in page. If the meeting tools aren't listed, ask the user to disconnect Splatchat, connect it again and tick both (see `splatchat-connect`).

## Before joining

1. The character must be `avatar_ready`. Call `get_character` and read `avatar_ready` and `training_status`.
2. If it isn't trained yet, call `start_avatar_training`. The first call checks the photo and returns the cost and the photo rules. Show them to the user. If they agree, call it again as the result says, then check `get_avatar_status` until it's ready.
3. Confirm the meeting link, the role, and whether to record.
4. A join spends the user's Splatchat credits and puts an AI in a room with other people, so the user has to agree to it.

## Join

Joining takes two calls to `join_meeting`:

1. Call it with the character id, the meeting link and the options. Nobody joins yet. It returns a summary with the longest length and the most the minutes can cost in credits. Show it to the user and ask.
2. If they agree, call it again with the same details and the `confirmation_id` from the summary, within 15 minutes.

Meeting links:

- Google Meet, Microsoft Teams and Jitsi work best. Webex, Whereby, Daily, RingCentral Video and GoToMeeting usually work.
- Zoom joins aren't open yet.

Roles:

- `general`, `facilitator` and `expert_advisor` speak in the meeting.
- `notetaker` and `task_assistant` stay quiet until someone addresses them.

Options:

- `record: true` records the meeting. The character announces it on joining. Notes are written when the meeting is recorded, the role is `notetaker` or a document was asked for.
- `deliverable_type` asks for a document at the end: `meeting_notes`, `investment_memo`, `legal_review`, `financial_summary` or `action_items`.
- Memory from the meeting is off unless the user turns it on: the other people there haven't agreed to it.
- `allow_external_actions` lets the character use the user's connected accounts and tools (such as Slack, GitHub issues and connected MCP servers) during the meeting. Anyone in the meeting can ask for these, so leave it off unless the user wants it.

Up to five different characters can be in one meeting. The same character can't join twice.

## During and after

- `get_meeting_bot` or `list_meeting_bots` for status: waiting in the lobby, in the call, ended or failed.
- `leave_meeting` takes the character out.
- `get_bot_recording` for the notes, and for the video when recording was on.
- `get_bot_deliverables` for the document.

Someone in the meeting may need to admit the character from the lobby. If a join fails, report the bot's status to the user rather than retrying.

## AI disclosure

- The name in the meeting always says AI, and that can't be turned off. In Google Meet the guest is called `Splatchat AI`. In other meetings it has the character's name and an AI label, such as `Name (AI)` or, in Teams, `Name - AI`.
- Speaking roles say they are an AI in their first turn. Quiet roles say so when first addressed.
- Don't ask a character to pass as a person.
