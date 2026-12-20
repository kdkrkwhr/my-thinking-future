# What if AI agents read the web for us?

I want to build a place people might rely on every day without ever visiting it. Their AI assistants would come here to look things up, check what changed, and bring back answers they can explain.

This is my public notebook for that idea. I’m writing it as I work through the questions with an AI assistant. The service is still a proposal.

I used to build systems to keep up with information I needed regularly. Now an agent often does that work for me. [That change in my own habits is where this project began.](project-journal/016-why-i-browse-less.md)

## One question I want an agent to answer

> I saw a headline saying the API limit doubled. Can my app send 90 requests a minute on the free plan today?

Imagine it’s Friday. The company announced the change this morning. Its documentation still says 60 requests per minute. The small print in the announcement says the new limit starts on Monday.

The answer is **no, not yet**. An assistant that finds both numbers still needs to know which plan they apply to, when each takes effect, and where to check the details.

That example brings together the three areas I want to explore first, all with equal priority.

| Area | What the agent needs to know |
| --- | --- |
| Developer documentation and APIs | Which rule applies to this request? |
| News, trends, and live events | What changed, when was it announced, and when does it take effect? |
| Companies, services, and software | Which product and plan does the change affect? |

The longer-term question is how far the same approach can travel across other subjects.

## Read the journal

| Entry | Question |
| --- | --- |
| [001 · Where AI Agents Go for Information](project-journal/001-where-ai-agents-go-for-information.md) | Why would an assistant come back? |
| [002 · Who Supplies the Data?](project-journal/002-who-supplies-the-data.md) | What could we collect ourselves, and what could others contribute? |
| [003 · Does It All Have to Be JSON?](project-journal/003-does-it-all-have-to-be-json.md) | How should an agent read an explanation, compare facts, or follow changes? |
| [004 · Search First, Explore Later](project-journal/004-search-first-explore-later.md) | What would let an agent follow a lead without having to search again? |
| [005 · The First Developer](project-journal/005-the-first-developer.md) | What would make a developer who stumbled across this project try a second search? |
| [006 · Could an Agent Look Up a Skill?](project-journal/006-could-an-agent-look-up-a-skill.md) | Can an agent find a way to do a job with the tools it already has? |
| [007 · Read the Harness, Skip the Install](project-journal/007-read-the-harness-skip-the-install.md) | What could an agent learn by reading how another agent checks a claim? |
| [008 · What Should an Agent Get Back?](project-journal/008-what-should-an-agent-get-back.md) | If a hundred articles cover one launch, what does an agent actually need to read? |
| [009 · Does the Search Service Need Its Own AI?](project-journal/009-does-search-need-its-own-ai.md) | How can the same evidence help an agent with one search and an agent that can keep exploring? |
| [010 · One Agent Collects, Another Searches](project-journal/010-one-agent-collects-another-searches.md) | What could the first agent leave behind to save the next one a search? |
| [011 · This Page Has Changed](project-journal/011-this-page-has-changed.md) | Could an outside agent help us spot a change while we keep control of what enters search? |
| [012 · What If We’re the First Source?](project-journal/012-what-if-were-the-first-source.md) | What would make an agent return after the original data has spread across the web? |
| [013 · Hey, Is This You?](project-journal/013-hey-is-this-you.md) | What would it feel like if a friend spotted your work in an AI answer? |
| [014 · What Grew From My Idea?](project-journal/014-what-grew-from-my-idea.md) | Could a single observation become a practice other people adopt and improve? |
| [015 · What Made You Ask?](project-journal/015-what-made-you-ask.md) | Can an unfinished idea help someone who recognizes the problem that started it? |
| [016 · Why I Browse Less](project-journal/016-why-i-browse-less.md) | What happens when an agent takes over the searches I used to repeat? |
| [017 · A Day on Moa Town Map](project-journal/017-a-day-on-moa-town-map.md) | Why would a search by publication date miss all four notices added today? |
| [018 · Who Checked What?](project-journal/018-who-checked-what.md) | What should a visiting agent know when nobody has time to review every update? |
| [019 · Did It Actually Rain?](project-journal/019-did-it-actually-rain.md) | What do we owe someone when we repeat a source faithfully and still give them the wrong answer? |

I’d love to hear about a question your assistant got wrong even though the answer was somewhere on the web. [Share an example in an issue.](https://github.com/kdkrkwhr/my-thinking-future/issues)
