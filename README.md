# SpeakUp for Claude

SpeakUp pairs event organizers with verified speakers and experts for keynotes,
panels, podcast guests, masterclasses and advisory sessions. This plugin
connects Claude to your SpeakUp account so you can work on your events in plain
language.

## What you can do

- Search speakers and experts by topic, industry, language and location, and
  read a speaker's profile and reviews. SpeakUp does not score, rank or
  flag people: you see the facts and decide whom to contact, invite or book.
- Review your speaker requests, events, bookings, chats and notifications.
- Ask Claude to make changes for you (see the list below).

## What the SpeakUp tools can change

In plain words, with read-and-write access the SpeakUp server's tools can:

- **Send:** chat messages, speaker invitations, and replies to speaker requests.
- **Publish:** posts and expertise topics on your public SpeakUp profile.
- **Create and edit:** speaker requests, events, request reply forms, lists of
  speakers you picked for a request, your speaker profile, and your own
  speaker reviews.
- **Book and cancel:** book a speaker directly; confirm, accept or cancel
  request bookings.
- **Delete and archive:** delete, archive or restore your topics; archive
  speaker requests and events.
- **Change access:** invite people to your organizer team.
- **Read state:** mark your chats or messages as read or unread.

Marking read or unread runs right away. Every other change is a proposal:
Claude prepares it, you approve it in SpeakUp on the web at
https://app.speak-up.pro or in the mobile app, and only then does it run.
Nothing is sent, published, deleted, booked or shared without your approval.
No tool pays or moves money.

Examples:

- "Find three sustainability speakers for our Berlin summit."
- "Show my open speaker requests and who replied to each."
- "Summarize my unread speaker chats."
- "Invite Jane Doe to our keynote request and draft a short note to her."

## Setup

1. Install the plugin. In Claude Code:

   ```
   /plugin install speakup --marketplace TheSpeakUp/speakup-claude-plugin
   ```

   On claude.ai and in Cowork, add it from the plugin directory.
2. The first time Claude uses SpeakUp, sign in with your SpeakUp account in the
   browser window that opens and choose what Claude may do. You can allow read
   access only, or also allow Claude to propose changes.
3. You can revoke Claude's access to SpeakUp at any time.

You need an existing SpeakUp account on a Business or Scale plan, which
includes AI assistant access.

## What is in the plugin

- `.mcp.json`: the SpeakUp server at `https://mcp.speak-up.pro/mcp`
  (OAuth sign-in).
- `skills/speakup-get-started`: how Claude should use the SpeakUp tools and the
  approval flow.

## Privacy and support

- Privacy policy: https://speak-up.pro/en/privacy
- Terms: https://speak-up.pro/en/terms
- Website: https://speak-up.pro/en
