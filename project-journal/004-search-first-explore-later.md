# 004. Search First, Explore Later

December 18, 2026

## Who is Markdown for?

I’m writing this journal in Markdown because I want people to read it. That made me pause. Why would I choose the same format for an AI agent looking up a rate limit?

John Gruber’s [original design notes](https://daringfireball.net/projects/markdown/syntax#philosophy) put the experience of reading and writing plain text first. That makes sense for a tutorial. An agent working through a tutorial might also benefit from seeing a warning right next to the code it refers to.

But if the question is “Can I send 90 requests a minute today?”, the agent needs to tell a current limit from a scheduled increase. Wrapping the whole announcement in a JSON field called `text` would still leave the agent to work that out.

## The decision I made

**Start with search.** I don’t expect agents to come looking for this service on their own at first. A search request gives us a specific question to answer and a way to check whether we helped.

Later, I want an agent to be able to move around inside the service, decide what else it needs, and fetch that information itself.

## What could connect those two stages?

My AI collaborator suggested giving each search result a stable address and a few links that say what the agent will find if it follows them. Here’s how that could work for the [fictional Example Maps case](003-does-it-all-have-to-be-json.md).

> Can I send 90 requests per minute on the free plan today?

On December 18, the first result would give the agent enough to answer. The free plan allows **60 requests per minute**, according to the API reference checked at 09:00 UTC that day.

Now imagine the developer asks, “Then why did I read that the limit doubled?”

| The agent follows | What it finds |
| --- | --- |
| Scheduled change | The increase to 120 is scheduled for December 21 at 00:00 UTC. |
| Original announcement | The company’s wording and publication date. |
| Affected plans | Which plans the announcement covers. |

The agent could follow just the first link and stop. If the developer wanted a citation, it could follow the second one, too. Neither follow-up would require guessing new search terms.

## A first test

Connect one assistant to search ourselves. Give it the two questions above. Can it find the current limit, explain the headline, and cite the right source for each number? Record how many requests it makes and how much text it reads.

We could try a small JSON result for the facts and offer Markdown when the assistant asks for the surrounding explanation. The format is still an open choice. The decision so far is where the agent starts.

**Who should get to try that first search, and how would they reach it?**

[Previous entry — Does it all have to be JSON?](003-does-it-all-have-to-be-json.md)

[Next entry — The first developer](005-the-first-developer.md)
