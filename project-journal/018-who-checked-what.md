# 018. Who Checked What?

December 20, 2026

My assistant asked what I still check myself after Pickle updates [Moa Town Map](017-a-day-on-moa-town-map.md) each day.

Right now, I don’t do a manual review. I think it’s important to check whether the information is accurate. I just don’t have time to go through every item.

That leaves a practical question for the service we’re designing. What can another agent safely conclude from the word “checked”?

## One date, several possible meanings

Take the [December 20 check log](https://github.com/kdkrkwhr/moatown-map/blob/3f87d746d629913ad773797ff8bfd6ca159f1bb3/moatown-data/updates/checks.json#L1-L25). The run reached some sources and failed to reach others. Even when a source was reachable, a reader might still want to know whether the date on a notice was copied correctly or whether the notice was linked to the right project.

My assistant suggested keeping a short account of what happened with each record. Which source did the agent reach? Which passage supports the change? Did anyone compare the entry with that passage?

## What happens if nobody responds?

Imagine that a notice names a project area and two records in our collection could match it. A review request could put the original passage and both candidates side by side.

The more important design choice is what happens while that request sits unanswered. We could make the notice searchable on its own, leave the link to a project unresolved, and keep the last supported project status visible with its date. An agent could still find the new material without treating a guess about its location as an established fact.

That’s a proposal for our future service. I’d like to see how useful it would be on a day when I have no time to open the review list.

[Previous entry — A day on Moa Town Map](017-a-day-on-moa-town-map.md)

[Next entry — Did it actually rain?](019-did-it-actually-rain.md)
