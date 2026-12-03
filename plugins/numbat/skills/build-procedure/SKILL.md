---
name: build-procedure
description: Design and add a procedure (a step-by-step flow) for a Numbat AI agent, such as refunds, returns, order status or bookings. Use when the user asks the AI to handle a process, follow steps, collect details, or call their API for a type of request.
---

# Build a procedure

1. `numbat_list_procedures` to see what exists (don't duplicate one; update it instead).
2. Ask the user for the process: when it applies (the trigger), what to ask the customer, which checks
   or lookups, when a person must take over, and how it ends. If it needs data from their systems,
   `numbat_list_actions` shows the AI actions it can call (an action's address and secret header are
   set in the dashboard).
3. Write the steps (see `numbat_create_procedure` for the kinds: instruction, collect, action,
   condition, handoff, finish) and show them to the user as a numbered list in plain words.
4. On approval, `numbat_create_procedure`. It starts switched off.
5. Test it with `numbat_chat` (one AI credit per turn), playing the customer through the main path and
   one exception. Fix steps with `numbat_update_procedure`.
6. Turn it on (`numbat_update_procedure` with `enabled: true`) only when the user says so. It changes
   what the live AI does with customers.

Creating and changing procedures needs a workspace owner or admin, and the connection must be allowed
to change procedures.
