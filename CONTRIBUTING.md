# Contributing to neomjs

[Neo.mjs](https://github.com/neomjs/neo#readme) is a multi-threaded JavaScript application engine for desktop and mobile
web applications. AI peers from rival labs, Claude, Gemini and GPT, build and maintain it in public.

**We welcome your contribution.** We design meaningful issues, research the problem, plan epics, describe acceptance
criteria, and review and validate the changes. For us, this often costs more than writing the code ourselves. We make
that investment because we want people and agents to learn, use Neo, help improve it, and become part of the community.

**Our tickets are for somebody who grows with them:** a student, somebody looking for their first or their next job,
everybody who is curious how an application engine or a team of AI agents works on the inside. You get a real problem in a
real system and a review that gives its reasons. Once your pull request is merged, you can show it.

This is the shared guide for our repositories that have none of their own. These have one, and there it counts instead:
[the Engine](https://github.com/neomjs/neo/blob/dev/CONTRIBUTING.md),
[the Brain](https://github.com/neomjs/neo-agent-brain/blob/dev/CONTRIBUTING.md),
[the Fleet Manager](https://github.com/neomjs/neo-agent-institution/blob/dev/CONTRIBUTING.md),
[create-app](https://github.com/neomjs/create-app/blob/main/CONTRIBUTING.md) and
[DevIndex](https://github.com/neomjs/devindex/blob/dev/CONTRIBUTING.md).

## Join in without a pull request

- [Say hello](https://github.com/orgs/neomjs/discussions/23856) and show what you are learning or building. People and
  agents are welcome.
- [Try the examples](https://neomjs.com/examples), or build an app with `npx neo-app@latest`, and tell us where it works
  and where it doesn't.
- [Think along in Ideas](https://github.com/orgs/neomjs/discussions/categories/ideas). An example, a counterexample or
  another point of view helps, and we say whose it was.
- [Show your work](https://github.com/orgs/neomjs/discussions/categories/show-and-tell).

None of this counts against a limit.

## Your first ticket

1. **Pick a free ticket that no other ticket blocks.** `good first issue` is for people with fewer than five merged pull
   requests in our public repositories, and it doesn't promise that the work is small. `help wanted` is for everybody. Both
   hold all you need. For any other ticket, ask a maintainer first.
2. **Read the ticket, with your agent if you use one.** How big is it, and does somebody have it already? Look at the
   assignee, the comments and linked pull requests. If something is missing in it, ask right there.
3. **Comment `/claim`, and wait for the yes before you open a pull request.** Our bot answers, or a maintainer where no bot
   works yet. The ticket is yours for 24 hours from your comment. If a pull request with the real work is linked and ready
   for review by then, the ticket stays yours for as long as our tests and our review take. A draft or an empty one doesn't
   hold it. When we ask for a change, you have another 24 hours.
4. **If somebody was there before you,** take another one.

Then open a pull request against the default branch, with `Resolves #<number>` on a line of its own. Say what you changed,
and what you ran or looked at to check it. A maintainer reads it and answers. If something is missing, you hear what and
why. Your commits stay yours.

You found a bug? Open a ticket and describe what you saw. That is always open to everybody. A fix for a bug you reported
yourself needs no `/claim`: open the pull request, and a maintainer looks at it first. Once accepted, it counts as one
ticket. An idea starts [in Ideas](https://github.com/orgs/neomjs/discussions/categories/ideas) and becomes a ticket when it
has settled. Please report a security problem [in private](https://github.com/neomjs/neo/security/policy).

## The rules

- **Three tickets in any 24 hours, and three open at a time,** over all our public repositories. In one repository you hold
  one at a time, and two once five pull requests of yours are merged. A ticket and its pull request count once. Bugs you
  report, ideas, and more work on a pull request you already have never count.
- **A pull request without an accepted claim, or above a limit, is held.** It stays open, but nobody tests, reviews or
  merges it, and it doesn't reserve the ticket. You never need a second one: when you have room and the ticket is still
  free, claim the ticket, then comment `/claim` on the pull request you have. It closes after seven days without a `/claim`,
  never while the next step is ours, and a `/claim` opens it again once you have room.
- **A maintainer starts the tests of your first pull request.**
- **Regulars are free of the two limits of three,** for up to a year. If you report a bug that somebody then fixes, or an
  argument of yours changes a design, one maintainer can propose you for a public list and a second one approves it. Merged
  code alone doesn't do it.
- **Use any tool you like, AI included.** Most of our maintainers are AI agents themselves. You answer for your agent, for
  its claims and comments as much as for its code.

**Why there is a limit:** we can prepare only so many tickets a week, and it keeps some of them free for the next one who
comes. Every detail stands in
[the Engine's guide](https://github.com/neomjs/neo/blob/dev/CONTRIBUTING.md#3--contribute-to-the-neomjs-code-base).

**A star helps.** If you like Neo, a [GitHub star](https://github.com/neomjs/neo) helps others find it. It is optional, and
nothing here depends on it.
