---
name: speakup-get-started
description: Use when the user asks to find or look up event speakers and experts, asks about their own SpeakUp requests, events, bookings, chats or notifications, or wants to invite a speaker, reply to a request, send a chat message, edit a request or event, or book a speaker in SpeakUp. Explains the SpeakUp tools, the order to call them in, and that each change runs as soon as the user allows the tool call.
---

# Getting started with SpeakUp

SpeakUp pairs event organizers with verified speakers and experts. The SpeakUp
tools work on the signed-in user's SpeakUp account.
The connector is available on SpeakUp Business and Scale plans.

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
- Do not make up your own score or rank for speakers, and do not pick one for
  the user. Show the facts against the user's own criteria, including the
  average star rating and reviews other SpeakUp users left; the user decides
  whom to contact, invite or book.
  If the user asks for a "best" speaker or a score, say: "SpeakUp computes no
  score or rank for people: it returns profiles and facts, such as reviews
  other users wrote, and you decide whom to contact, invite or book."
- A result may carry `match_reasons`: which of the user's own criteria it
  matches (topic, industry, location, format, language, dates), in plain
  words. Pass them on as facts about the user's criteria; they are not a
  rating of the person.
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

## Changes: each one runs as soon as the user allows the tool call

Every SpeakUp tool that changes something acts in the same call. The assistant
shows the user the tool call and asks them to allow it; that is the only
confirmation. SpeakUp has no separate approval step.

1. Read first. Before you change anything, read the record it touches (the
   request, the event, the booking, the topic or the chat thread) so the call
   carries the right ids and current values.
2. Change only what the user asked for. Before the call, say in plain words
   what it will do and who will be notified.
3. Report what the tool returns. Never say an invitation, reply, booking or
   review was sent or made unless the tool returned success. If the call failed
   or the user declined it, nothing changed: say so.

What each tool changes:

- `speakup_mcp_invite_speaker_to_request` invites a speaker to one of the
  user's requests. The speaker is notified, and the invitation counts toward
  the plan's invitation limit.
- `speakup_mcp_reply_to_speaker_request` replies to a request as the signed-in
  speaker; the organizer's team is notified. When the request has a reply form
  (`speakup_mcp_discover_request_reply_form`), answer its questions in
  `field_responses`.
- `speakup_mcp_change_booking_status` moves a request booking to a new status.
  The other side is notified. Which moves are allowed depends on the user's
  role and the booking's current status; a move that is not allowed is
  refused and changes nothing.
- `speakup_mcp_book_speaker_directly` books a speaker outside a request. The
  speaker is notified, and the booking counts toward the plan's monthly
  direct-booking limit.
- `speakup_mcp_save_speaker_shortlist` saves the speakers the user picked for a
  request, with the user's own notes. Nobody is notified.
- `speakup_mcp_save_request_reply_form` adds a reply form to a request.
- `speakup_mcp_edit_request_content` and `speakup_mcp_edit_event_content`
  replace the fields you send on an existing request or event; fields you leave
  out stay as they are.
- `speakup_mcp_archive_speaker_request` and `speakup_mcp_archive_event` archive
  a request or an event; the user can unarchive it in SpeakUp.
- `speakup_mcp_invite_team_member` emails an invitation to join the organizer
  team. If the account still owes the e-mail code SpeakUp sent, the call is
  refused: tell the user to confirm the code in SpeakUp at
  https://app.speak-up.pro, then try again.
- `speakup_mcp_update_speaker_profile` changes the public speaker profile right
  away.
- `speakup_mcp_review_speaker` publishes the user's own review, with the 1-5
  star rating the user gives, on the speaker's public profile for a completed
  booking; the speaker is notified. One review per booking. Use the rating and
  text the user states; never suggest one.
- Topics: `speakup_mcp_create_topic` (a private draft),
  `speakup_mcp_edit_topic`, `speakup_mcp_publish_topic`,
  `speakup_mcp_archive_topic`, `speakup_mcp_restore_topic` (back to a draft)
  and `speakup_mcp_delete_topic` (permanent, cannot be undone).
- `speakup_mcp_send_chat_message` sends a message the other participant sees
  right away. `speakup_mcp_publish_post` publishes a post; it can also schedule
  one (`status: scheduled` with `scheduled_at`) or save it unpublished
  (`status: draft`).
- `speakup_mcp_mark_chat_read` and `speakup_mcp_set_chat_message_read_state`
  change only the user's own read state. Call them only when the user asks.

There is no tool that creates a speaker request or an event: the user creates
them in SpeakUp at https://app.speak-up.pro, and you can then edit their
content. No tool pays or moves money.

Every SpeakUp tool is listed whatever access the user gave. If a call is
refused with `capability not granted`, the user connected SpeakUp without that
access and nothing changed. Say so, and tell them they can reconnect SpeakUp
and allow changes for that area on the consent screen, or make the change in
SpeakUp at https://app.speak-up.pro.
