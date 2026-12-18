# 006. Could an Agent Look Up a Skill?

December 18, 2026

When my assistant asked what I’d actually search for as a developer, I thought about the topics I keep coming back to lately. What’s changing in AI, agents, and personal assistants? Which of those changes would help an agent I use?

I’d be curious about either a dataset or an API if it helped me find a useful skill or improve the way my agent runs. Then another question occurred to me. **What if we offered skills or even an agent harness through an API?**

## We already have a job for an agent

In the same conversation, I asked my assistant to give each journal entry its own Git commit. I want to be able to scroll through the history and see the moment our thinking changed.

My assistant pointed out that the way we keep this journal makes a useful test case. Imagine a developer asking an agent to do exactly what we do here.

> Turn this conversation into the next numbered entry in English. Update the index, check the links, and make one local commit. Wait for my request before publishing.

What would another agent need to do that job?

The [Agent Skills specification](https://agentskills.io/specification) describes a skill as a directory with a `SKILL.md` file and optional resources such as scripts. Our journal skill could explain how to separate my decisions from my assistant’s suggestions and how to number the next entry.

The [agent harness](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) coordinates the model’s work and tool calls. In this example, it could let the agent edit the journal and use local Git while keeping publication under my control.

## Three things an API could offer

| A developer asks | The service could return |
| --- | --- |
| What fits my agent? | A matching skill, its source and version, the tools it needs, and any missing requirements. |
| How can my agent do this? | A specific version of the skill for the developer to review and run in their own environment. |
| Can you run it for me? | A job ID, progress, and a result from a harness we operate. We’d need to agree on what the job can read and change. |

## A small search experiment

My assistant suggested trying the first option. Give the same request to two agents. Both can edit files. Only one can make a local Git commit. Neither can push.

| What the agent can do | What a useful search result would say |
| --- | --- |
| Edit files and commit locally | The full workflow fits. Publishing is a separate step. |
| Edit files only | You can prepare the entry and index. Creating the commit requires local Git access. |

This gives the relationship between a skill and its required tools a practical use. It also gives me a reason to follow releases. If a new version of my harness adds local Git access, I’d like to know which workflows just became possible.

For this experiment, the service would only need the task description and a list of available tools. The conversation and repository could stay on the developer’s machine.

**Would I want my agent to bring back a skill it can use, or would I send the task to a service that runs it for me?**

[Previous entry — The first developer](005-the-first-developer.md)

[Next entry — Read the harness, skip the install](007-read-the-harness-skip-the-install.md)
