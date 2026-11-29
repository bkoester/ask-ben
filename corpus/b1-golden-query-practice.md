---
question: "How does Ben measure whether a genAI system delivers?"
topic: evaluation
public: true
updated: 2026-11-29
---

First, and especially in my professional work, I take some of my cues from Product Management (e.g.
The Product Management Book) which frames the thing I’m building (a product) as a means to solve a
problem for some audience. As a former scientist, the framing was similar: what is the question that
we’re answering?

This sets a goal to compare against. In the data world, and especially in higher ed, are we actually
helping to answer questions with data or just giving someone some data and sending them on a fishing
expedition? People are often told they should consult with or gather data to do their job better,
but then are given little guidance about what this looks like in practice. Casting the data solution
as a “product” engages better with the problem: does the person asking have a question data can
answer? If not, what *can* it answer, and does it align with that person’s needs at all?
Conversation and direct engagement with stakeholders gives the best direction. The “market” of
solutions within a single higher ed institution is not wide open. AI agents or genAI are one of many
potential means to solutions evaluated against the needs of some audience.

Second, if something AI-driven is in the solution space, you design the actual measurement wherein
you build an internal evaluation tool and then monitor the AI system performance in real time. This
process has parallels to machine learning where the situation is more ideal: training, testing, and
validation are done on well-chosen subsets of data, and prediction is measured and the system
optimized against the truth by model selection and hyperparameter tuning. Performance *in vivo* is
then monitored for things like data drift.

So back to the genAI case, the design begins with “what problem are we solving, and for whom?”. We
begin by designing a solution to address this. Then, in production, in the same way as with machine
learning, the aim is to understand how the inherently stochastic LLM and its harness interact to
deliver accurate (or inaccurate) “predictions”. For an AI chatbot answering open-ended questions,
the training begins with a set of validated “golden queries”. The chatbot can be tuned (but not
over-tuned or over-fitted!) to produce the best responses. Changes in the system design can be
validated against these queries. Then in production, we can monitor: did the questions/prompts from
customers receive accurate responses? What fraction were satisfactory? Did the customer like them?
Did they provide feedback? If these are KPIs, what outcomes are satisfying?
