---
name: topic-chats
description: Organize work with an AI assistant into one chat per domain (SNS, music, blog, family, health,...), each with its own context and scope, and route tasks and handoffs between chats. Use when the user wants to split conversations by topic, set up side chats, decide which chat a task belongs to, or hand work from one chat to another.
---

# Topic Chats — one chat per domain

A single long conversation mixes every topic together: the
assistant re-reads unrelated history, context gets compacted
away, and it is unclear who owns what. Splitting work into
one chat per domain keeps each conversation focused, lets
each chat accumulate its own context and conventions, and
makes parallel work natural.

## Principle

- One chat = one domain with a clear scope
(e.g. `/social` for SNS analytics and replies, `/music`
for song production, `/blog` for articles, `/family` for
household plans).
- The main chat stays the front door: quick questions,
cross-domain decisions, and anything that fits nowhere else.
- Each chat is the owner of its domain. Work in that domain
is done there, not in whichever chat happened to be open.

## Setting up a topic chat

1. Name it after the domain, short and stable (`/social`,
not `/sns-stuff-2026`).
2. In the first message, state the scope in one or two
sentences: what this chat owns, and what it does not.
3. Let the chat accumulate its own context: past decisions,
numbers with their measurement dates, and conventions
specific to the domain live in that conversation.

Create a new topic chat when a subject recurs and carries
its own context. Do not create one for a one-off question.

## Routing a task

When a request arrives, ask: which domain owns the outcome?

- If it clearly belongs to one topic chat, do it there (or
hand it over, see below) instead of starting it in the
current chat.
- If it spans domains, split it: each part goes to its
owner, and one chat coordinates.
- If it is a quick one-off, just answer in place. Routing
has a cost; do not pay it for trivia.

## Handing work between chats

A handoff is a message to the other chat's agent. It must be
self-contained, because that chat cannot see this one:

1. **Background** — why this is being asked, in two or three
sentences, with the numbers or decisions it depends on.
2. **The task** — exactly what to do, and the constraints
that must not be crossed.
3. **Report destination** — where the result goes: back to
this chat, to the user, or both.

Example:

> 新曲のYouTube・TikTok展開をお願いします。
> 背景：Instagram投稿済み。いつもの形（YouTube公開→
> TikTokは同じ動画・キャプションはYouTube説明文）で。
> 完成したら /social チャットと本人の両方へ報告してください。

The receiving chat reports completion (or blockers) to the
named destination. A task is not done until its result has
reached the user or the requesting chat.

## Shared rules across all chats

Domain conventions live in each chat; a small set of rules
applies everywhere. Examples worth adopting:

- **Visible work queue** — when a chat takes on a task,
record it somewhere the user can see (e.g. a task list
entry "in progress"), and remove it when done. One-off
Q&A and small talk do not belong in the queue.
- **Approval before sending** — messages, posts, and replies
to other people are drafted first and sent only after the
user approves the exact text (unless the user dictated it).
- **Numbers carry their date** — metrics are always reported
with the date or collection time they were measured.
- **No silent scope creep** — a chat that notices work
belonging to another domain hands it over instead of
quietly doing it itself.

## Anti-patterns

- Doing everything in the main chat until context compaction
eats the details that mattered.
- Two chats working on the same thing in parallel because
neither knew the other had it.
- A handoff that says "do the usual thing" without the
background the receiving chat needs.
- Finishing work in a side chat and never reporting it back,
so the user has to go hunting for the result.
