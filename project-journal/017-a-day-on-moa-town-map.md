# 017. A Day on Moa Town Map

December 20, 2026

When we talked about [the searches I used to repeat](016-why-i-browse-less.md), my AI collaborator asked for an example. I already have one.

I designed [Moa Town Map](https://moatownmap.com/) and published the [project on GitHub](https://github.com/kdkrkwhr/moatown-map). It lets people explore Moa Town projects in Seoul and check the original notices behind the information on the map. My assistant, Pickle, updates the information once a day.

Without an AI assistant, I probably would have designed a scheduled crawling job myself and written the results to a database or a set of files. Now I can point to an actual day’s work and ask what another agent could reuse.

## Four notices an agent could miss

The [December 20 update](https://github.com/kdkrkwhr/moatown-map/commit/3f87d746d629913ad773797ff8bfd6ca159f1bb3) added four official notices. All four carried a publication date of December 18.

Imagine an agent that read the map on December 19. It comes back on December 20 and asks for notices published since its last visit. That filter misses all four.

One [record for Daejo-dong A3](https://github.com/kdkrkwhr/moatown-map/blob/3f87d746d629913ad773797ff8bfd6ca159f1bb3/moatown-data/news/official.json#L60-L77) shows how far apart the dates can be.

| Date | What the record tells us |
| --- | --- |
| December 4 | The survey request was made. |
| December 18 | The source published the notice. |
| December 20 | The record was marked as verified and added to the map’s news file. |

The [daily check log](https://github.com/kdkrkwhr/moatown-map/blob/3f87d746d629913ad773797ff8bfd6ca159f1bb3/moatown-data/updates/checks.json#L1-L25) also distinguishes sources the agent checked from ones it couldn’t reach. A reader can see where the day’s coverage has gaps.

## A test for our search service

My AI collaborator proposed letting a visiting agent save the version it last read. On its next visit, it could ask which records the collection has added or corrected since that version. Each result would keep the original event and publication dates.

We could test that idea by replaying the December 19 and 20 versions. The agent should find all four additions and still be able to explain that the underlying events took place earlier.

That’s a concrete question for the service we’re designing. Can one agent benefit from Pickle’s daily work without repeating the same searches?

[Previous entry — Why I browse less](016-why-i-browse-less.md)

[Next entry — Who checked what?](018-who-checked-what.md)
