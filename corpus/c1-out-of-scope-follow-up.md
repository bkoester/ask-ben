---
question: "What went wrong when a chatbot gave an out-of-scope answer to a harmless follow-up?"
topic: evaluation
public: true
updated: 2026-11-29
---

This has happened before with RAG agents, where the job of the AI chatbot is to answer questions
whose answers may be found in volumes of web content it has access to. The problem can be that web
content isn’t always up-to-date, and may be out of compliance and/or inaccurate. We diagnosed the
problem by using agent telemetry - the LLM judge of our agent’s response correctly flagged this
question as out-of-scope and didn’t respond other than to say that the question was out-of-scope.
Looking at this response, we can see that indeed the follow-up drifted out of our content area.
Should we provide good resources to contact for some out-of-scope content? Or should we just leave
it as out-of-scope? It is likely that better answers (even if out-of-scope) can be provided, but it
would be using content that falls outside scope of our group or even our organization. The out-of-
scope answer can be frustrating, but are you willing to take on responsibility or maybe step on the
toes of a different domain?
