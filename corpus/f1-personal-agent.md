---
question: "How is the personal agent prevented from doing damage?"
topic: agents
public: true
updated: 2026-11-29
---

Most personal agents I “build” are really just things spun off of Claude and Gemini where the
permissions and access can be set to minimize blast radius. In early 2026, I tried out OpenClaw
where the successes of agentic AI were real, but so were the failures. I wasn’t ready to put
OpenClaw agents on my laptop to do work with me assuming all risk. Instead I tried it out on an
Amazon EC2 instance, essentially an isolated environment, where I had very few tools or apps for it
to use to create any kind of chaos.

Any personal agents I build, or agents in general have limited access to tools. Yes, agents are
supposed to take actions, but the scope of actions needs to be well-understood. So to begin with,
conservative access to tools needs to be given and tested in a sandbox, and thereafter, minimal
access given. I liken it to the ‘least-privilege’ principle of IAM management.
