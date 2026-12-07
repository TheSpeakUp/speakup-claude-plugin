# SpeakUp for Claude

SpeakUp pairs event organizers with verified speakers and experts for keynotes,
panels, podcast guests, masterclasses and advisory sessions. This plugin
connects Claude to your SpeakUp account so you can work on your events in plain
language.

## What you can do

- Search speakers and experts by topic, industry, language and location, and
  read a speaker's profile and reviews summary before you shortlist.
- Review your speaker requests, events, bookings, chats and notifications.
- Ask Claude to invite a speaker, reply to a request, send a chat message,
  draft a request or an event, or book a speaker. Every change is a proposal:
  you approve it in SpeakUp on the web at https://app.speak-up.pro or in the
  mobile app before anything is sent.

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

- `.mcp.json`: the SpeakUp server at `https://api.speak-up.pro/v2/mcp/transport/`
  (OAuth sign-in).
- `skills/speakup-get-started`: how Claude should use the SpeakUp tools and the
  approval flow.

## Privacy and support

- Privacy policy: https://speak-up.pro/en/privacy
- Terms: https://speak-up.pro/en/terms
- Website: https://speak-up.pro/en
