---
title: "Running an industry project"
date: 2026-12-08
categories: [mentoring]
tags: [engineering, process, communication]
excerpt: "The industry counterpart to my research project guide: what I got wrong on my first large projects, and the process I am now following to choose, build, ship and follow up on work that has to hold up in the field."
---
In an [earlier post]({% post_url mentoring/2026-07-16-starting-a-research-project %}) I described the process I converged to for running a research project during my PhD. That process took years of trial and error to settle. The industry version is still settling, and this post is my attempt to write down where it stands today.

Industry projects share the same bones as research: a sharp problem, an organized workspace and disciplined writing. The goal, however, is different. In research, the deliverable is new knowledge, judged by peers. In industry, the deliverable is a change in a product or a system, judged by three things:

- whether it works in the field,
- whether it arrives on time,
- whether it serves the people who depend on it.

I did not fully understand that difference when I started. As I wrote in [git diff \-\-two\-years]({% post_url learning/2026-06-24-git-diff-two-years %}), I arrived in industry with a head full of algorithms and an eagerness to use all of them. On my first large project, I locked myself in my cubicle for two months and built an algorithm I was proud of (and I am even prouder of it now, knowing that I wrote the entire thing without Claude). Then it took ten months for the model to catch the attention of a vice president, fourteen months to reach production, and fifteen months before finance confirmed it was making a measurable impact. A year later, I inherited a project that had two years of solid science behind it and zero adoption. In both cases, the science was the easy part.

So this post is less a guide from someone who has figured it out and more the process I wish I had followed on that first project. I am using it now, both to run my current work and to decide what I take on next. Some of these habits are already second nature. Others I am still practicing, and I expect to revise this post as I learn which ones actually hold up.

## What changes from research to industry

These are the five shifts I had to make in my own thinking. None of them came naturally to me.

1. **Impact beats novelty:** A simple method that ships next month beats an elegant one that ships next year. This was the hardest one for me. Anything that offered a chance to build a cool algorithm from scratch, I used to chase. I now try to use the simplest thing that meets the requirement, and save sophistication for the places where it pays for itself. Nobody in a design review has ever asked me whether an approach was publishable; they ask whether it is maintainable.
2. **Deadlines are real:** In research, a deadline slips and you submit to the next conference. In industry, other teams plan their quarter around your dates. A missed date costs trust, not just time, and trust is much slower to rebuild.
3. **My code outlives my attention:** Someone else will debug it at 2 am, possibly while a customer is waiting. The project I inherited had its core algorithm in a single file of about five thousand lines, barely commented, with no classes and no modules. It worked, but only its author could change it safely. I now try to write for the person who will open my code without me in the room.
4. **Communication is half the job:** A result nobody understands is a result nobody uses. In research, the paper is the communication. In industry, I have to keep communicating for the entire life of the project, and I have had to unlearn the academic habit of hedging every sentence, which made my work sound either more ready or less ready than it actually was.
5. **Reversibility matters:** For every decision, I now ask how expensive it would be to undo. Choosing a variable name is cheap to reverse; choosing a message format that three other teams will consume is not. I try to move fast on cheap decisions and slowly on expensive ones.

## Choosing a problem

In research, I would not commit to a problem before answering the Heilmeier Catechism. I now do the same thing before writing any code at work, with an industry version of the questions. I answer them in writing, because the act of writing is what exposes the vague parts.

1. **What problem are we solving, and for whom?** Name the user, the team or the metric. "Improve the planner" is not an answer. "Reduce the number of times operators have to take over manually during narrow aisle navigation" is.
2. **How is it handled today, and what does that cost us?** Use numbers: incidents per week, engineering hours lost, dollars, failure rate. One of the most useful things a manager taught me is that dollar logic comes before code. If I cannot put a defensible number on the pain, I treat that as a sign the problem is not ready, not as a sign that I need to sell harder.
3. **What does success look like, and how will we measure it?** Pick one primary metric and a few guardrail metrics that must not get worse. For example, the primary metric might be manual takeovers per hundred hours, and the guardrails might be average task time and minimum clearance to obstacles.
4. **What is the simplest thing that could work?** If it would not work, why not? Often the answer is a configuration change, a threshold, or a better default, and the project shrinks from a quarter to a week. I skipped this question for a long time because the simple answer was less fun.
5. **Why now?** What changes if we wait a quarter? If the honest answer is "nothing," the project probably belongs further down the list.
6. **Which assumption, if wrong, kills the project?** Every project has one. It might be that the data I need is actually logged, that the hardware can run the model in time, or that another team will accept an interface change.
7. **Who needs to say yes, and who will be affected?** List the approvers and the downstream teams by name. My first project sat untouched for nine months largely because I had not answered this question. People who learn about a change after it ships tend to become blockers on the next one.
8. **How long will it take, and what is the smallest version we could ship in two weeks?** The two week version forces me to find the core of the idea and gives me something real to show early.

My rule for myself: if I cannot answer questions 1, 3 and 8 clearly, the problem is not ready. I go back to the people who feel the pain and talk to them until I can. Sitting with operators, reading incident tickets and watching the system fail has taught me more than any amount of thinking at my desk.

### Checking alignment

**The best problems sit where three things meet:** what the company needs this quarter, what my manager cares about, and what I am unusually good at. Miss the first and the work will not matter. Miss the second and I spend my energy defending the project instead of building it. Miss the third and someone else would have done it better and faster.

I learnt this the slow way. Of the four experiments I ran in my first six months, only one took off, and it was the one that eventually lined up with what senior leadership needed. A brilliant solution to a problem leadership does not care about moves neither my career nor the company. When I believe a neglected problem matters, I now treat the first deliverable as the written argument, with numbers, for why it should be on the roadmap.

## Setting up a project

As with research, I keep everything in one place from day one. A single project page that links to each of the items below saves everyone, including me, from hunting through chat history.

- **Design doc:** The single source of truth for what I am building and why. More on this below.
- **Decision log:** A dated list of every significant decision, the options considered and the reason for the choice. When I inherited a project mid stream, the thing I missed most was any record of why it looked the way it did. A decision log saves hours of archaeology and stops the same debate from happening three times.
- **Engineering notebook:** Time stamped notes on experiments, debugging sessions and observations. This is the same habit as my research notebook, and it is just as valuable when I have to explain how I arrived at a number.
- **Repository:** A clear README, a one command setup and descriptive commits. `fix` is not a commit message; `planner: clamp lateral accel to vehicle limit` is.
- **Tracker:** A board with milestones and tickets. Every deferred idea becomes a ticket so it leaves my head and stops competing for attention.
- **Evaluation harness:** I build this before the method now. It needs a fixed benchmark of scenarios, logs or test cases, a script that produces all the metrics with one command, and a stored baseline. Without it, I am guessing, and every discussion about whether a change helped turns into opinion.
- **Dashboard:** One page showing the primary and guardrail metrics over time, linked everywhere: in the design doc, in the README, in every weekly update. The best lesson from my first project was that nobody wants to read, but everyone is happy to play with a tool. A live dashboard did more to sell that work than any presentation I gave.

A decision log entry does not need to be long. Something like this is enough:

```
2026-03-14  Planner output format
Options:   (a) extend the existing trajectory message
           (b) new message with velocity profile attached
Decision:  (a)
Why:       Two downstream consumers already parse it; (b) would need
           changes in controls and logging with no clear benefit yet.
Revisit if: we need per point acceleration limits.
```

## The design doc

I write the design doc before I write serious code. As in research, the writing is where the thinking happens. Half the value of a design doc, for me, is the problems I discover while trying to explain my plan to someone else.

I aim for four to six pages for most projects, and ask for review from at least one senior engineer and one person from each affected team. I give reviewers a deadline, and treat silence after the deadline as consent only if I said so up front.

These are the sections I use. The order matters: a reader who stops after the first three sections should still know what I am doing, why, and how I will know it worked.

### Context

Two or three paragraphs on the problem and why it matters now, using the numbers from the problem questions. A reader from another team should understand the stakes in one minute.

### Goals and non goals

What the project will do and, just as important, what it will not do. Non goals prevent scope creep and settle arguments before they start. "This project will not change the behavior of the robot in open spaces" is the kind of sentence that saves a week of review comments.

### Success metrics

The primary metric, the guardrails and their target values, with how each one is measured and on what data. "Takeovers per hundred hours, measured on the weekly fleet logs from the three pilot sites" is a metric. "Better navigation" is a hope. Where I can, I also get finance or the business owner to agree up front that if this metric moves, it shows up in their numbers. That agreement is what I was missing when it took fifteen months to confirm impact on my first project.

### Proposed approach

Enough detail that a peer could implement it, with a diagram of how data flows through the system and where my component sits. I call out interfaces and contracts with other teams explicitly: message formats, latency budgets, failure behavior. These are the parts that are expensive to change later, so they deserve the most scrutiny now.

### Alternatives considered

Two or three other approaches, including doing nothing and the simplest possible fix, with honest reasons for rejecting each. This is the section where reviewers decide whether to trust my judgment. If the alternatives look like straw men, reviewers will assume I did not seriously consider anything else.

### Risks and mitigations

The assumptions that could break the project, how I will test them early, and what I will do if they fail. A short table works well: risk, likelihood, impact, how I will find out, and what I will do.

### Milestones and rollout

Dated milestones, each with a demoable outcome. "Integration complete" is not demoable; "robot completes the narrow aisle benchmark in simulation using the new planner" is. The rollout section describes how the change reaches production: behind a flag, in simulation first, then on one robot, then at one site, then across the fleet. It also describes how to roll back, and who is allowed to make that call.

### Open questions

What I do not know yet. Good reviewers value this section because it shows I know where the gaps are. It is also the best place to ask reviewers for specific help instead of general feedback.

## Executing

- **Build a thin slice first:** I try to get the crudest version working from input to output, through the real pipeline, within the first two weeks. Ugly but integrated beats beautiful but isolated. My old instinct was the opposite: perfect the algorithm, then integrate. But integration is where projects die: message formats disagree, timing assumptions break, a dependency behaves differently on real hardware. I would rather find those problems while they are still cheap to fix.
- **Beat the baseline, then iterate:** I measure the existing system on the harness before changing anything, and compare every change against it. I keep a results table in my notebook with the commit, the config and the numbers for every run. When someone asks whether a change helped, the answer should take one minute to find.
- **Kill the biggest risk first:** I order work by uncertainty, not by what is fun. If the whole project depends on one assumption, I test it in week one. A project that fails in week one is a cheap lesson; a project that fails in week ten is a missed quarter.
- **Time box exploration:** Each idea gets a fixed budget, say two days. When the budget runs out, I decide to continue, pivot or drop, and write the decision in the log. Without a time box, promising ideas quietly consume weeks. I know because I once derived a full set of complementarity constraints by hand for a model that never had a path to scale.
- **Protect deep work:** I block three or four hour chunks for hard problems and batch meetings and messages. Most of my best output has come from a few uninterrupted hours, not from long days.
- **Unblock others before myself:** If someone is waiting on my review, my answer or my interface, that usually costs the team more than my own task does. I try to clear it first.

## Engineering practices

Most of these I learnt from inheriting code that did not follow them.

- **Small pull requests:** Under 400 lines where possible. Small changes get reviewed faster, break less and roll back cleanly. I split refactors from behavior changes so reviewers can tell which is which.
- **Tests that matter:** Unit tests for logic and regression tests on recorded scenarios for behavior. Every bug I fix becomes a regression test, so the same bug cannot quietly return.
- **Simulation before hardware:** Nothing reaches a robot without passing the simulation suite. Hardware time is scarce, and a failure on a real robot costs far more than a failed test.
- **Reproducibility:** Pin versions, log configs and seeds, and make every result reproducible from a commit hash. If I cannot reproduce last month's number, I cannot claim this month's improvement.
- **Observability:** Log the inputs and decisions that would let someone else diagnose a failure without me. I wrote more about this in my post on [logging and exception handling]({% post_url mentoring/2026-08-05-on-logging-and-exception-handling %}).
- **Feature flags and gradual rollout:** Every risky change ships behind a switch that can be turned off in minutes, without a new release.
- **Automate the second time:** If I have done something by hand twice, I script it before the third.

## Communicating

This is the area where I have changed the most, and where I still have the most to learn.

I send a weekly update to my manager and stakeholders, kept to five lines:

- **Status:** on track, at risk, or blocked
- **Progress:** what shipped or was learned this week, with numbers
- **Next:** the plan for next week
- **Risks:** anything that could move the date
- **Asks:** decisions or help I need, and from whom

For example:

```
Status:   At risk (one week)
Progress: New planner cuts takeovers on the narrow aisle benchmark
          from 4.1 to 1.6 per 100 h in sim. Guardrails flat.
Next:     First run on hardware at the pilot site.
Risks:    Pilot robot is down for maintenance until Wednesday.
Asks:     Priya, can we borrow a second robot for two days?
```

It takes ten minutes to write and saves hours of status meetings. It also builds a written record that I am always glad to have at review time.

**Escalate early.** Bad news shared in week two is a planning input. Bad news shared in week ten is a crisis. Leaders forgive slips; they do not forgive surprises. When I escalate, I try to bring options: what we can cut, what extra help would buy, and what the new date would be for each.

**Demo often.** A two minute video of the robot doing the new thing is worth more than a ten page report. I try to show progress at every milestone, including the ugly early ones. Demos create momentum and catch misunderstandings about what I am building before they become expensive.

**Write for the busiest reader.** I lead every message with the conclusion and the ask, and put details below for those who want them. This was a direct correction from a manager who pointed out that my careful academic qualifiers were burying the message. More on this in my post on [making presentations]({% post_url mentoring/2026-07-16-on-making-presentations %}).

## Shipping and after

In research, the paper is accepted and the project is mostly done. In industry, shipping is closer to the start. I have watched a working model sit unused because nobody planned for what came after launch, so I now plan for the weeks after release with the same care as the weeks before it.

- **Monitor:** I watch the dashboard and field logs closely for the first two weeks, and decide in advance which metric movement triggers a rollback, so the decision is mechanical instead of emotional at the moment it matters.
- **Treat feedback as data:** When users reject or override the system, I want that captured on the same input, so every complaint becomes a labeled example I can backtest against. One bad example does not disprove a model; the question is whether the distribution of outcomes is shifting.
- **Hand off cleanly:** I update the README, write a short runbook for common failures, and walk the on call team through it. If they would need to call me to fix it, the hand off is not finished.
- **Run a retrospective:** What went well, what did not, and what I would do differently. Blameless and written, with each lesson turned into a concrete change to how I or the team work.
- **Write the impact summary:** One page covering the problem, what I built, the before and after numbers, and what it unlocks next. This becomes my evidence at review time, so I write it while the details are fresh.

## What 10x actually means

When I started, I thought the best engineers were the ones who could build the most sophisticated thing. The engineers I now look up to are rarely ten times faster at typing code. They are ten times better at choosing what to work on, at killing bad ideas early, at removing blockers for others and at making their work easy to trust. They pick problems that matter, define success before starting, integrate early, measure everything and communicate without being chased.

None of that requires genius. It requires the same discipline that got me through a PhD, pointed at a different goal. I am not there yet, but this is the process I am using to get closer, and I will come back and update it as it changes.
