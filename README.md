# SpeakUp for Claude

SpeakUp pairs event organizers with verified speakers and experts for keynotes,
panels, podcast guests, masterclasses and advisory sessions. This plugin
connects Claude to your SpeakUp account so you can work on your events in plain
language.

## What you can do

- Search speakers and experts by topic, industry, language and location, and
  read a speaker's profile and reviews. SpeakUp computes no score or rank
  for people. A profile shows facts: verified status, whether the speaker is new,
  and the average star rating and reviews that other SpeakUp users wrote.
  Each search result lists which of your own criteria it matches, such as
  topic, language or location. You decide whom to contact, invite or book.
- Review your speaker requests, events, bookings, chats and notifications.
- Ask Claude to make changes for you (see the list below).

## What the SpeakUp tools can change

In plain words, with read-and-write access the SpeakUp server's tools can:

- **Send:** chat messages, speaker invitations, and replies to speaker requests.
- **Publish:** posts and expertise topics on your public SpeakUp profile.
- **Edit:** the content of your existing speaker requests and events, your
  topics, and your speaker profile.
- **Create:** topic drafts, request reply forms, lists of speakers you picked
  for a request, and reviews of speakers after a completed booking (a review
  carries the 1-5 star rating you give and is public on the speaker's
  profile).
- **Book and cancel:** book a speaker directly; confirm, accept or cancel
  request bookings.
- **Delete and archive:** delete, archive or restore your topics; archive
  speaker requests and events.
- **Change access:** invite people to your organizer team.
- **Read state:** mark your chats or messages as read or unread.

Each change runs as soon as you allow the tool call in Claude. There is no
separate approval step in SpeakUp, so read what Claude is about to do before
you allow it. Invitations, replies, booking changes, direct bookings, reviews
and team invitations notify the other person. Which booking status changes
are allowed depends on your role and the booking's current status; SpeakUp
refuses a change that is not allowed. Deleted topics cannot be restored;
archived requests and events can be unarchived in SpeakUp. There is no tool that creates a speaker request or an event: you
create them in SpeakUp, and Claude can then edit their content. No tool pays
or moves money.

Examples:

- "Find three sustainability speakers for our Berlin summit."
- "Show my open speaker requests and who replied to each."
- "Summarize my unread speaker chats."
- "Invite Jane Doe to our keynote request with a short note about the date."

## Setup

1. Install the plugin. In Claude Code:

   ```
   /plugin install speakup --marketplace TheSpeakUp/speakup-claude-plugin
   ```

   On claude.ai and in Cowork, add it from the plugin directory.
2. The first time Claude uses SpeakUp, sign in with your SpeakUp account in the
   browser window that opens and choose, area by area, what Claude may do:
   read only, or also make changes. Claude sees the full list of SpeakUp tools
   either way; SpeakUp refuses a call that needs access you did not give, and
   nothing changes.
3. You can revoke Claude's access to SpeakUp at any time.

You need an existing SpeakUp account on a Business or Scale plan, which
includes AI assistant access.

## What is in the plugin

- `.mcp.json`: the SpeakUp server at `https://mcp.speak-up.pro/mcp`
  (OAuth sign-in).
- `skills/speakup-get-started`: how Claude should use the SpeakUp tools and
  what each change does.

## Privacy and support

- Privacy policy: https://speak-up.pro/en/privacy
- Terms: https://speak-up.pro/en/terms
- Website: https://speak-up.pro/en
