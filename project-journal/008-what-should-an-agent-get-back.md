# 008. What Should an Agent Get Back?

December 18, 2026

Suppose a company releases an AI model and a hundred articles appear. My first instinct was to clean up each article and put them all in one place. That was the service I’d pictured from the beginning.

Then I heard myself describe it. Was I building an [ETL pipeline](https://aws.amazon.com/what-is/etl/)? I could explain how the data would get in. I still had a harder time explaining why an agent would come looking for it.

My assistant had offered two other ideas. Grouping every article under a single launch still sounded cumbersome with all those links. Extracting individual claims and connecting them reminded me of LLM Wiki.

## Is a collection of connected claims an LLM Wiki?

In [Andrej Karpathy’s LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), an LLM keeps a set of linked pages up to date as sources arrive. A new announcement might change a product page, a comparison, and a note about conflicting reports. The next reader can start with that synthesis.

The idea my assistant had in mind was closer to a [knowledge graph](https://www.ibm.com/think/topics/knowledge-graph). We could record which company announced a model, which regions the announcement mentioned, and which source supports each claim. An agent could ask about one relationship at a time.

We could use either approach on top of the same collection of documents. A wiki could even draw on those relationships when updating a page.

## One search, two pieces of evidence

My assistant suggested returning to the [signup question](007-read-the-harness-skip-the-install.md). Imagine a user in Korea asking whether they can use a new AI assistant today. In this fictional example, a search could return both observations in one response.

| Source | What the agent receives | When |
| --- | --- | --- |
| Company announcement | The rollout includes South Korea. | Published December 15 |
| Korean signup page | The only option shown to new individual users is “Join the waitlist.” | Checked December 18 |

The first source explains the headlines. The second tells us what a new user could do when we checked. Neither tells us whether an existing enterprise customer has access.

For a first experiment, we could keep each document intact and return the relevant passages with their sources, dates, and scope. An agent could inspect the originals if it wanted more context. We could test whether it answers the signup question correctly and whether it recognizes the gap when asked about enterprise customers.

**Should our service weigh the evidence and give a verdict, or leave that judgment to the visiting agent?**

[Previous entry — Read the harness, skip the install](007-read-the-harness-skip-the-install.md)

[Next entry — Does the search service need its own AI?](009-does-search-need-its-own-ai.md)
