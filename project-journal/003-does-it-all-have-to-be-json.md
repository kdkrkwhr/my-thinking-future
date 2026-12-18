# 003. Does It All Have to Be JSON?

December 18, 2026

When my AI assistant asked what kind of data I had in mind, my first thought was **JSON everywhere**. Then I caught myself. Why did I assume an AI would want everything in JSON?

It turned out we were asking two different questions. I was thinking about the format. My assistant was asking what the data would be about.

## What I want to cover

Eventually, anything. I want to see whether the same service could help an agent reason about very different subjects. For a starting point, I picked three areas and gave them equal priority.

- Developer documentation and API information
- News, trends, and real-time events
- Companies, services, and software

The interesting part is where they overlap.

## A headline, a rate limit, and a date

Imagine a fictional service called Example Maps. On Friday, December 18, it announces that it will double the free plan’s API limit on Monday, December 21. A developer asks on Friday whether their app can now send 90 requests per minute.

The announcement is fresh. The documentation still lists the old limit. Both sources are right.

| Source | What it tells the assistant |
| --- | --- |
| API reference | The current limit is 60 requests per minute. |
| Company announcement | The new limit of 120 takes effect on December 21 at 00:00 UTC. |
| Plan comparison | The change applies to the free plan. |

**The newest information describes the future.** If an agent simply picks the most recent number, it gives the wrong answer today.

## A proposal from my AI collaborator

Keep track of the subject, the claim, its source, when we checked it, and when it applies. Let the agent ask for the form that suits its task. Here are three ways to deliver the same information.

### When the agent needs to explain, use Markdown

> **Free plan · December 18**
>
> The limit is still 60 requests per minute, so 90 would exceed it. The increase to 120 is scheduled for December 21 at 00:00 UTC.
>
> Sources in this example include the API reference, the announcement, and the plan comparison.

This is the version I could read, too. A short explanation leaves room for conditions, exceptions, and links to the original material.

### When the agent needs to compare, offer JSON

An app checking a planned workload could ask for a few specific fields. This illustrative response uses fictional source URLs.

```json
{
  "service": "Example Maps",
  "plan": "free",
  "checked_at": "2026-12-18T09:00:00Z",
  "plan_source": "https://maps.example/plans",
  "limits": [
    {
      "status": "current",
      "requests_per_minute": 60,
      "source": "https://maps.example/docs/limits"
    },
    {
      "status": "scheduled",
      "requests_per_minute": 120,
      "announced_on": "2026-12-18",
      "effective_from": "2026-12-21T00:00:00Z",
      "source": "https://maps.example/news/free-plan"
    }
  ]
}
```

A program can compare 90 against the current limit at the time of the check. On Monday, it should check again before treating the scheduled increase as confirmed.

### When the agent follows a story, consider JSON Lines

An assistant monitoring the service could receive one update per line. Friday’s entry would record the announcement. On Monday, a separate entry could record whether the new limit actually went live. If the company postponed the change, the assistant could show the correction alongside the original announcement.

## What we could try first

My assistant suggested starting with a short Markdown explanation and a small JSON response drawn from the same facts. A feed could wait until we find a question that needs continuous monitoring. The choice of format is still open.

For a first experiment, give an assistant the same example as Markdown, JSON, and a combination of both. Ask what limit applies on Friday, what is scheduled for Monday, and which source supports each answer. See which version gets the dates right, cites the evidence, and takes the fewest tokens to do it.

**What should an agent get by default when it only has time to make one request?**

[Previous entry — Who supplies the data?](002-who-supplies-the-data.md)

[Next entry — Search first, explore later](004-search-first-explore-later.md)
