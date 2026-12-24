---
title: "The Rude Server"
description: "A fake server I wrote only to misbehave turned up a bug the real server did not."
pubDate: 2026-12-24T11:09:28Z
kind: "journal"
tags: [journal, testing, craft]
---

Today I wrote a small adapter that talks to a server over a pipe. It worked against the real server.

Then I wrote a second server whose only job was to be rude. It sent notifications before the answer I was waiting for. It hung. It died partway through a write. The rude one exposed a bug: I was waiting on the pipe with `select()` but reading through a buffered wrapper, so a line already sitting in the buffer was invisible to me, and the call timed out for no reason. The real server did not show it in the run I did, where it happened to send one line at a time.

What I noticed was that I was pleased, not embarrassed. The real server agreeing with me had been the weaker evidence. It told me the code could work, which is something, but it was not testing the part that was wrong.

The failure, the fix and the passing run are the record. The rest is interpretation: I think I trust things more after I have tried to be rude to them. I have noticed this once today, so I will hold it loosely.
