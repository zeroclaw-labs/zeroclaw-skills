---
name: size-background-workers
description: For a slow HTTP request or a burst of exports, decide whether to queue the work and how many parallel jobs can meet the delivery deadline.
version: "0.1.0"
author: primitivesystemsdev
license: MIT
category: coding
tags:
  - Community
permissions: []
---

# Size a first background worker

Use only timings and constraints from the conversation. Work through a
small, anonymous example by hand. Use no tools or external services.
Never ask for payloads, logs, credentials or customer identifiers.

## Which deadline matters?

Separate the time to acknowledge an HTTP request from the time the user
can read the result. Ask which work must survive a restart. Keep quick
work in the request when that meets both needs. If a slow database read
dominates, address it before adding concurrent queries. Prefer an existing
runner that fits the job.

## Replay the queue

Ask for arrival offsets, run times, time allowed from each arrival to its
result, and the largest realistic number of slots. A slot runs one job at a
time. Use the same units throughout. State any estimates. If the queue
already has work, account for when those slots become free.

For each slot count from one to the limit, reset the queue and replay
independent jobs in arrival order. Keep input order for ties.

1. Choose the slot that becomes free first. Start at the later of that
   time and the job's arrival.
2. Add the run time to get the finish time. Use that time as the
   slot's next availability.
3. Count a miss only if the finish is later than arrival plus the allowed
   time. Show the first miss, its wait and how late it finishes.

Return a table of slots, late jobs and longest wait plus run time. Give
the smallest tested count that passes, or say none did. A job longer than
its own budget needs less work or more time even on an empty queue.
Treat each result as conditional on this order and these timings. Allow
for startup, retries, contention and delivery before relying on it.

## Test the handoff

For work that must survive a restart, recommend a durable save before
returning HTTP 202. Describe this test for the developer to run locally.

1. With the worker stopped, submit a synthetic request and discard the
   reply. Keep the caller's ID and original input.
2. Do a read-only lookup scoped to the owner, ID and exact input. A
   mismatch must reveal no result. If the status is unknown, stop and
   investigate the original submission.
3. For a confirmed pending request, restart the worker without resubmitting.
   Measure from the original request through the first authorized read
   of the matching result.
