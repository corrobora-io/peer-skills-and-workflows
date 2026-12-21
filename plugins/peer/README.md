# Peer skills and workflows

I seldom ask a coding agent to work alone. I've come to believe that
anything worth asking an agent to do is better done with a peer.

Peer is a collection of skills for making decisions, reviewing work and
writing code in pairs. It uses Orca to bring agents together. You can mix
Claude Code, Codex, Antigravity and GitHub Copilot CLI on the same task.

I designed these skills to be used à la carte, but I get better results
when I use them together. They also work well with skills from other
collections, like Superpowers.

## Start with a proposal

I like to get a pair involved while I'm still figuring out what to build.

> Work with a peer decision maker to create a proposal for exposing and
> accessing live metrics within our running endpoints and services.

Each agent works out what it would recommend before seeing the other's
answer. Then they compare approaches and check each other's assumptions.
I get a proposal that explains what I'd gain and what I'd give up. If they
can't agree, I get both positions and the reason they differ.

## Pairing with Superpowers

I also use Superpowers, a separate set of skills that I like for
test-driven development. It breaks a plan into commit-sized tasks and
spells out the tests to write first. If you already use Superpowers,
this is where I'd start with Peer.

> Work with a peer to review the plan.

Take the live metrics example. A test in the plan might check that an
endpoint returns a number. It could pass even if the number never changes.
A reviewer could suggest sending a request to the service and checking
that the request count goes up by one. Now the plan tells the pair how to
show that the metric is live.

Once I'm happy with the plan, I ask the pair to implement it.

> Work with a peer to implement the plan. At the completion of each task,
> leave the changes staged for review.

One agent writes a test and shows that it fails. The other makes it pass
and writes the next failing test. They keep trading places. Peer works
this way whether or not you use Superpowers.

I ask them to stage each task because I don't always follow along as they
work. I can sit down with one commit's worth of changes, see exactly what
the pair did and decide whether it's ready to commit.

The first time I had a pair work this way, I was blown away by the quality
of the code.

## Review a staged change

I can ask for a particular peer to review any staged change.

> Have a peer (Antigravity Neon 4 High) review the staged change.

Here I've named the engine, model and effort I want. The agent I'm working
with and a fresh Antigravity session review the same diff independently.
Then each checks the other's findings against the code.

## Why I built Peer

Over the past year I've developed a habit of giving the same problem to
different coding agents. Each engine and model has its own tendencies.
Like two experienced engineers, they can come up with quite different
solutions to the same problem, both of them good.

I found that when they worked together, they kept each other honest about
what I'd asked for and how far the work should go.

For a long time I copied context and code back and forth by hand. The
tricky part was deciding what to share and when. I wanted each agent to
see the same problem without seeing the other's answer too soon. I also
wanted both to get a fair hearing, whichever one happened to be leading
the work.

Before I committed to writing my own skills, I had several agents study
two widely used collections, Matt Pocock's skills and Superpowers. I wanted
to know whether people were already using a good set of pair-programming
skills I could put to work. I also wanted to learn from the changes both
projects had made over time as they discovered where agents got stuck or
skipped a step.

I built Peer to automate the back-and-forth. The agent I start with organizes
the exchange. Either agent can challenge a conclusion, and both have to
explain their reasoning.

## Preparing a repository

When I bring a second agent into a project, I want it to be able to
challenge the first agent's work without having to ask the first agent
what counts as a good solution. That's one reason I keep the decisions,
examples and checks they both need in the repository.

In [How I prepare a repository for agentic development](https://github.com/corrobora-io/peer-skills-and-workflows/blob/main/docs/agentic-development.md),
I walk through a change to Peer itself to show how I put that into practice.

## Beyond the pair

Peer also includes skills for writing issues and pull requests, recording
decisions and preparing instructions for the next agent. For longer tasks,
a fresh session can take over with the decisions and unfinished work
intact. For a larger project, a coordinator can organize implementation
and review across a repository plan.

## Installation

Peer work, session handoffs and supervised plans use Orca. The writing
skills work on their own. The installation guide in `docs/installation.md`
covers setup for each engine, including Copilot CLI's plugin and linked routes
and their current limits.

## License

Released under the [MIT License](LICENSE).
