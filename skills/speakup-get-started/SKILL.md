---
name: speakup-get-started
description: Use when the user asks to find or look up event speakers and experts, asks about their own SpeakUp requests, events, bookings, chats or notifications, or wants to invite a speaker, reply to a request, send a chat message, draft a request or event, or book a speaker in SpeakUp. Explains the SpeakUp tools, the order to call them in, and the propose-then-approve flow for every change.
---

# Getting started with SpeakUp

SpeakUp pairs event organizers with verified speakers and experts. The SpeakUp
tools work on the signed-in user's SpeakUp account.

## Start every session with context

1. Call `speakup_mcp_context` first. It tells you who the user is (organizer,
   speaker or both), which organizer they act for, and what they can see.
2. If you are unsure which tool fits, call `speakup_mcp_tool_registry`.

## Finding speakers

- Search with `speakup_mcp_discover_speakers` (or the topic tools such as
  `speakup_mcp_discover_topics_by_expertise`) using the criteria the user
  gives: topic, industry, language, location, format, fee range.
- To show a speaker, pull `speakup_mcp_discover_speaker_profile_context`,
  `speakup_mcp_discover_topics_by_speaker` and
  `speakup_mcp_discover_speaker_reviews_summary`, and present what they return
  as facts. The profile context does not carry topics; the topics tool does.
- Do not score, rank, rate or label speakers, and do not pick one for the
  user. Show the facts against the user's own criteria; the user decides whom
  to contact, invite or book.
- Never invent speakers, ratings, fees, availability or reviews. If a speaker
  has no reviews yet, say so. If the tools return nothing that matches, say so
  and suggest a broader search.

## Requests, events, bookings and chats

- Organizer requests: `speakup_mcp_discover_organizer_requests` lists the
  organizer's speaker requests with dates, format and location. Pass
  `closed=false` for open requests only (`archived=false` hides archived ones,
  `open_to_reply` picks open-call or invite-only requests).
  `speakup_mcp_discover_event_context` reads the event behind one.
  `speakup_mcp_discover_request_speakers` returns catalog speakers with their
  invitation state for a request; it is a search, not the list of replies.
- Who replied to a request: `speakup_mcp_discover_request_bookings` with the
  request id. Each row has a `workflow_status`: `SPEAKER_REPLIED` means the
  speaker replied, `ORGANIZER_INVITED` means the organizer invited them,
  `CONFIRMED` means they are booked. Rows carry `speaker_id` only; get the name
  from `speakup_mcp_discover_speaker_profile_context`.
- Events: `speakup_mcp_discover_organizer_events` is ordered by creation date,
  not event date. For upcoming events pass `date_from` set to today; sort the
  result by `date_start` to find the next one, then read it with
  `speakup_mcp_discover_event_context`.
- Who is booked for an event: `speakup_mcp_discover_event_bookings` with the
  event id returns the bookings across the event's requests, with the same
  `workflow_status` values; `CONFIRMED` rows are the booked speakers.
- Direct bookings: `speakup_mcp_discover_organizer_direct_bookings` lists
  direct bookings only and is not filtered by event.
- Chats: `speakup_mcp_discover_chat_threads`,
  `speakup_mcp_discover_chat_read_state`, `speakup_mcp_discover_chat_messages`.
  Reading a chat does not mark it as read.
- Speakers: `speakup_mcp_discover_recommended_requests_for_speaker`,
  `speakup_mcp_discover_speaker_request_bookings`,
  `speakup_mcp_discover_speaker_direct_bookings`.

## Changes go through approval in SpeakUp

Nothing you do changes the user's account directly. Every change is a
proposal that the user approves in SpeakUp.

1. Read first. Before you propose a change, read the record it touches (the
   request, the event, the booking or the chat thread) so the proposal carries
   the right ids and current values.
2. Propose. Call the matching `speakup_mcp_propose_*` tool, for example
   `speakup_mcp_propose_request_speaker_invitation` to invite a speaker,
   `speakup_mcp_propose_request_speaker_reply` to reply to a request,
   `speakup_mcp_propose_chat_message` to send a chat message,
   `speakup_mcp_propose_request_content_draft` to draft a speaker request, or
   `speakup_mcp_propose_direct_booking` to book a speaker directly. Show the
   user what you proposed, in plain words.
3. The user approves it in SpeakUp, on the web at https://app.speak-up.pro or
   in the mobile app. Tell the user where to approve it.
4. Only after approval, run it with `speakup_mcp_execute_operation`, and tell
   the user the result that tool returns.

Never say an invitation, reply, message or booking was sent or made until the
execute step returned success. A proposal that was not approved changed
nothing. `speakup_mcp_mark_chat_read` is the one direct change: it marks a
chat as read, and only when the user asks for it.

If no `speakup_mcp_propose_*` tools are available, the user connected SpeakUp
with read access only. Say so, and tell them they can reconnect SpeakUp and
allow changes on the consent screen, or finish the change in SpeakUp at
https://app.speak-up.pro.
