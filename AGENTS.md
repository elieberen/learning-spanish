## IMPORTANT! DO THIS ALWAYS!

### Post-completion and answer follow-up

- After summarizing work and reporting "done", stop and ask the user for next instructions instead of closing.
- After answering a user question or preparing any other response, stop and ask the user for next instructions instead of closing.
- Use a single follow-up question that allows freeform text and (optionally) quick-choice buttons.
- Wait for the user reply and resume only after receiving it.

ask_user payload (copyable) { "question":"I finished: <one-line summary>. Anything else you want me to do? Type instructions
or choose an option.", "choices":["Option A","Option B"], "allow_freeform":true }
