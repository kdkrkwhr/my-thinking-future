# 015. What Made You Ask?

December 19, 2026

I’d make room for unfinished ideas. Even a hunch nobody has tested yet could be useful to someone else. The part I especially want to keep is what happened just before the idea came to mind. What did the person notice? What were they struggling with?

## A decision from yesterday

Take this line from [entry 009](009-does-search-need-its-own-ai.md).

> The visiting agent will interpret the evidence.

On its own, that sentence tells another developer what we chose. The reason we chose it gives them a way to decide whether it fits their project.

I wanted to build a service for AI assistants on a small budget. Running a local model would take hardware I didn’t have, and paying for a model call on every search would make the service hard to sustain. The agent asking the question could already read the evidence. What if we let it handle the interpretation?

That led to [a design we want to try](010-one-agent-collects-another-searches.md). One agent prepares a record that many other agents can consult later. We still need to measure how much that saves once we account for keeping the records current.

## Finding someone who started in the same place

My assistant imagined a developer searching for this journal without knowing the solution we’d picked.

> Has anyone tried building a service for AI assistants when they couldn’t afford to run a model on every request?

The details that made us ask the question are exactly what would help that developer find us.

My assistant suggested keeping the original note in the author’s own words and linking later tests or corrections back to it. A search result could say that we chose this approach and that its benefits are still untested. Someone else might run the experiment we haven’t gotten to yet.

## A gap in our own journal

[Entry 001](001-where-ai-agents-go-for-information.md) opens with my belief that AI agents may soon do most of the reading on the web. That’s where the journal begins. What first made me think so?

[Previous entry — What grew from my idea?](014-what-grew-from-my-idea.md)

[Next entry — Why I browse less](016-why-i-browse-less.md)
