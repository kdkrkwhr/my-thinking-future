# 007. Read the Harness, Skip the Install

December 18, 2026

We got so caught up in [the idea of a skills API](006-could-an-agent-look-up-a-skill.md) that I wanted to put it back in perspective. It was a side idea that came up while we were talking. I liked it enough to keep exploring.

The bigger project is still a place where AI assistants can find information on someone’s behalf. That could include information about how other agents work.

## What I meant by “bring it back”

I want an agent to be able to look up a skill whenever it needs one. I’d go further and let it inspect the harness itself. It could read the implementation, borrow an idea for the task at hand, and carry on with its own tools. The agent installs nothing. The work stays in its own environment.

My assistant compared it to a developer opening another project’s source code to see how it handles a tricky case. Sometimes reading one function is enough.

## Ten headlines, one source

My assistant suggested a thought experiment. Ten articles report that a new AI assistant is available in Korea. A user asks whether they can sign up today.

A research skill might suggest tracing each article back to its source. By reading the harness that uses that skill, the agent could see **when the search stops**. Suppose the harness counts independent sources. If all ten articles repeat the same press release, it keeps looking for evidence that signups are open.

The visiting agent can take that one idea and use its own search tool to check the regional signup page. If the page only offers a waitlist, the distinction matters to the person asking.

## Back to the search service

Even if we never offer a single harness, this example gives us a useful design question. If ten articles all trace back to one announcement, how should an agent see that relationship?

One possibility is to give the announcement its own address, link the ten reports to it, and keep evidence of actual availability separate. Then an agent can follow the story as it changes.

[Previous entry — Could an agent look up a skill?](006-could-an-agent-look-up-a-skill.md)

[Next entry — What should an agent get back?](008-what-should-an-agent-get-back.md)
