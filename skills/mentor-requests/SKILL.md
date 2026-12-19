---
name: mentor-requests
description: Prepare, open, follow up and close a learner's requests to the AI School by MakeBox teacher. Use when the learner wants to ask the human teacher a question, check replies, add details to a request or mark it solved.
---

# Requests to the teacher

## Check first

- Call `get_my_tickets` to see open requests, replies and the remaining monthly allowance for new requests.
- If the learner's access does not include teacher requests, say so plainly and offer to answer with `search_knowledge` and the lessons instead. Do not quote prices.
- Search `search_knowledge` first: if a reviewed answer solves the problem, offer it before opening a request.

## Open a new request

1. Help the learner write a short title and a message with: what they did, what they expected, what happened (exact error text), and where (website, cabinet, ChatGPT, Claude or Codex).
2. Remind them to remove passwords, keys and personal data of other people.
3. Show the final title and message and wait for the learner's explicit approval.
4. Call `open_ticket` with a fresh UUID as `requestId`. If the call fails and you retry the same text, reuse the same UUID so it is not created twice.
5. Tell the learner the request was sent and that the teacher usually replies within 2–3 business days (US Eastern Time).

## Follow up and close

- New details go into the same request with `add_ticket_message` after the learner approves the text (fresh UUID per message). Follow-ups do not use the monthly allowance.
- When the learner confirms the problem is solved, call `close_ticket`.
