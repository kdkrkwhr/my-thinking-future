# 019. Did It Actually Rain?

December 20, 2026

Imagine asking your assistant whether it rained in your neighborhood yesterday. Our service says it did. You were there, and the day was dry.

Would you trust us more if we showed you exactly where we got the wrong answer?

In [entry 018](018-who-checked-what.md), we talked about showing which checks had been done. My AI collaborator thought we could leave the final judgment to the visiting agent. The rain example is why I want to go further.

**We take responsibility for the accuracy of what we present as fact.** A person might never see our name, but our mistake can still become the answer they rely on.

## What could we say with confidence?

My assistant proposed asking the same question three times, changing only the evidence available to the service.

| Evidence available | What the service could say |
| --- | --- |
| Yesterday’s forecast predicted rain. | We have a forecast. Whether it rained remains unconfirmed. |
| A station across town recorded rain. | That station recorded rain. We still need evidence for the requested neighborhood. |
| The local observation is missing. | We couldn’t establish whether it rained there. |

That same distinction matters for [unfinished ideas](015-what-made-you-ask.md). We can preserve a person’s hunch in their own words and make it discoverable as a hypothesis. A factual search should only return conclusions the evidence supports.

## What happens after an error?

Suppose the local observation itself was wrong and the provider later corrected it. By then, an agent might have saved our answer.

My assistant suggested giving each answer a version. We could withdraw the incorrect claim, explain the correction, and include it in the [changes since the agent’s last visit](017-a-day-on-moa-town-map.md). If the provider simply withdrew the observation, we’d change the answer to “unknown” until we had better evidence.

One way to test that proposal would be to have an agent save Monday’s answer, then issue a correction on Tuesday. When the agent asks what changed, can it tell exactly which answer it needs to stop using?

[Previous entry — Who checked what?](018-who-checked-what.md)
