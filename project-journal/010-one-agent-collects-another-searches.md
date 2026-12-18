# 010. One Agent Collects, Another Searches

December 18, 2026

When I said “we’ll collect and clean the documents” in [entry 009](009-does-search-need-its-own-ai.md), I had an AI assistant like the one I’m talking to in mind. My assistant had drawn a dedicated crawler into the design. I’d like to leave that out of the first version.

The two agents I imagined talking to each other could work days apart. One finds a useful source and prepares a record. Another arrives later with a question. The service can search the records it already has without calling a model for every visitor.

Collection and updates still take time and may cost money. The interesting question is how much work the first agent can save the next one.

## Why make three trips?

I wanted the service to adapt to the visiting agent’s harness and help it interpret the data. My assistant also suggested showing a first-time visitor what it could look up. I liked all three ideas. Why would they need separate calls?

My assistant proposed a single search tool. Its description tells a developer or agent what it can search and which options it accepts. The caller can set a length limit and say whether it can make follow-up requests. A result can include a short note about the evidence and a way to explore further.

## A heading worth keeping

Imagine an agent collecting the [fictional Korean signup page](008-what-should-an-agent-get-back.md). It finds a button labeled “Join the waitlist.” The most valuable thing it could save might be the heading two lines above it.

A visiting agent asks about signup in Korea. It has room for 500 characters and can make another request if necessary. Here’s one possible response.

```json
{
  "source": "https://assistant.example/kr/signup",
  "checked_at": "2026-12-18T09:00:00Z",
  "heading": "New individual accounts",
  "excerpt": "Join the waitlist",
  "scope_note": "This section does not cover enterprise accounts.",
  "next": { "section": "kr-signup-enterprise" }
}
```

The heading and excerpt come from the page. The collecting agent wrote the scope note. The service offers the next section because it has that section on file. A visiting agent asking about individual accounts can stop here. One asking about enterprise access knows exactly where to look next.

If the caller only gets one request, the service could include both short sections when they fit. If something important is missing, the response should say what was left out.

## What we could measure

Give two agents the same source material and the same question. One gets plain excerpts. The other gets excerpts with headings, scope notes, and section references. Count requests and total text read, including the guidance. Check whether each agent correctly distinguishes the two account types.

If the heading alone does the job, we can leave out the note.

[Previous entry — Does the search service need its own AI?](009-does-search-need-its-own-ai.md)

[Next entry — This page has changed](011-this-page-has-changed.md)
