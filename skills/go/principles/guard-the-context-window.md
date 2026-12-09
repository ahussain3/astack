# Guard the context window

Context overflow degrades reasoning, creates compression artifacts, and can halt
progress.

Size work into bounded phases and cap the scope of each phase. Limit files and
output per pass, set appropriate turn budgets, and account for the context cost of
the mechanism being used. Route bulk reading and large raw outputs to subagents;
keep bounded findings in the main thread rather than copying raw payloads into it.
