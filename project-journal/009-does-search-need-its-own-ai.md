# 009. Does the Search Service Need Its Own AI?

December 18, 2026

For a moment I pictured two AIs talking to each other. One asks a question on my behalf. The other goes through the collection and decides what to send back. We’d be designing a way for them to communicate.

Then I realized I could keep the part I liked about that conversation and still build something I can afford to run.

**For the first version, we’ll collect and clean the documents. The visiting agent will interpret the evidence.** I want to avoid depending on a GPU or paying for a model call with every search.

My next question was whether we could help the visiting agent by taking its harness into account.

## How much can the agent ask for?

My assistant suggested that developers tell us two things about a search. How much text can the agent read this time? Can it come back for more?

Take the [signup question](008-what-should-an-agent-get-back.md) again. A company announced a rollout in Korea, but its signup page still showed a waitlist. Two assistants search the same collection for the same user.

| What the harness allows | What the service could send |
| --- | --- |
| One request, up to 2,000 characters | Matching passages from the announcement and signup page, with source URLs and dates. |
| Follow-up requests, 500 characters to start | A short excerpt and section ID for each match. The agent can fetch the surrounding text for just the signup page. |

The second agent might notice that the waitlist appears under a heading for individual accounts. It could then look for a separate section on enterprise access. If the search turns up nothing, the agent can tell the user what remains unknown.

## A little guidance without a model call

The service could offer a short, reusable checklist for checking availability. A developer could choose to make it available to the agent alongside the results.

> Which region and account type does the source cover? When was the signup page last checked? Does the announcement give a rollout date or say that people can sign up today?

We could write that once. The harness would decide whether to use it. The checklist would stay separate from the text collected from the web.

## A first experiment

My assistant proposed starting with a handful of official announcements and help pages. We could preserve headings, record publication and retrieval dates separately, and use [SQLite full-text search](https://www.sqlite.org/fts5.html#the_snippet_function) to retrieve passages around matching words. Collection, storage, and traffic would still have costs.

Give the same assistant the same question twice, once with full documents and once with excerpts and optional follow-ups. Does it catch the waitlist and the account restriction in both cases? How much text does it read, and how many requests does it need?

If the shorter version hides a condition that changes the answer, we’ve learned which context to keep with every excerpt.

[Previous entry — What should an agent get back?](008-what-should-an-agent-get-back.md)

[Next entry — One agent collects, another searches](010-one-agent-collects-another-searches.md)
