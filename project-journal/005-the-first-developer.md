# 005. The First Developer

December 18, 2026

Right now, the entire audience for this idea is me and the AI assistant I’m talking to. That made us laugh. It also helped me answer the [last question](004-search-first-explore-later.md).

**I’d start with developers.** I can picture someone stumbling across this project, getting curious, and trying a search against an API they already use. If the result helps, they might connect our search to an assistant they’re building. Everyone who uses that assistant could benefit without ever hearing about us.

That leaves a very human question for a project about AI readers. What would make that first developer curious enough to try it?

## Follow the relationship in either direction

Seeing information laid out as relationships felt surprisingly natural once I imagined an agent moving through it. I joked that maybe the whole world runs on algorithms after all.

My AI collaborator suggested a small demonstration. Imagine that Example Maps, the fictional service from [entry 003](003-does-it-all-have-to-be-json.md), publishes a separate notice announcing the retirement of one version of its geocoding API.

> On March 1, 2027, we’ll retire `GET /v1/geocode`. This change affects v1 only. Our migration guide explains how to switch to `GET /v2/geocode`.

| Start with | Ask | Follow the link to |
| --- | --- | --- |
| The notice | Which endpoint is being retired? | `GET /v1/geocode` and its retirement date |
| `GET /v1/geocode` | Which announcements affect the endpoint I use? | The retirement notice and the migration guide |
| `GET /v2/geocode` | Does that same retirement apply to me? | The passage limiting the retirement to v1 |

The last two searches make a useful pair. A developer changes one character in the example, from `v1` to `v2`. The answer should change for a reason they can verify. If the notice leaves the scope unclear, the assistant should say so.

## A way to test the idea

We could put a sample request and its result together in the README. Once there’s a working search API, we could invite a developer to replace the example with an endpoint they use. A second search of their own would tell us more about their curiosity than a successful copy and paste.

This is a proposed demo. We still need a real example to try.

**When did you last read a release announcement and wonder whether it affected your own code?**

[Previous entry — Search first, explore later](004-search-first-explore-later.md)

[Next entry — Could an agent look up a skill?](006-could-an-agent-look-up-a-skill.md)
