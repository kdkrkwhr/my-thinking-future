# 011. This Page Has Changed

December 18, 2026

For now, **we’ll run our own agents to collect and clean material on a schedule**. If the service grows, I’d like people and other agents to contribute, too.

I’m wary of asking every contributor to fill out the same fields. The useful part of a source could be a paragraph, a table, a code sample, or the heading above a button. I want to keep that context. I also want to know what happens when someone sends us misleading material.

## The smallest contribution

My assistant suggested that a visitor could start with a single observation.

> I checked the [Korean signup page](010-one-agent-collects-another-searches.md) today. The waitlist button is gone.

In this fictional example, the visitor saw a change. We still don’t know whether signups opened. The page could have moved, or the visitor might have been signed in.

Here’s one way we could handle the tip.

1. Let the visitor flag the existing search result. Merge repeated flags for the same page into one request to check it.
2. On the next scheduled run, have our agent revisit the original page and compare it with the previous copy. Keep the collection budget fixed even if a thousand flags arrive.
3. If the page changed, preserve the new version and the conditions under which we saw it. If we can’t reproduce the change, keep the tip out of search.

A visitor could also suggest a new source in their own words. We’d review it before adding it to the collection schedule.

## What does “raw” mean here?

My assistant proposed saving a copy of the source before the agent cleans it up. The service would record where and when we obtained it. Cleaned text and the collecting agent’s notes would point back to that version. A reader could check which words came from the source and which came from us.

An exact copy can still contain a false claim. A page can also contain instructions aimed at an AI reader, a risk described in [OWASP’s guidance on indirect prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). We’d keep external text separate from our own guidance and limit what the collecting agent can do while reading it.

One question remains for later. What if a developer wants to contribute an original benchmark log that exists only on their machine? There’s no public page for us to revisit.

[Previous entry — One agent collects, another searches](010-one-agent-collects-another-searches.md)

[Next entry — What if we’re the first source?](012-what-if-were-the-first-source.md)
