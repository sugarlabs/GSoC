# Google Summer of Code 2027 Project Ideas

* [Sugar Labs and the Life Sciences](#sugar-labs-and-the-life-sciences)
* [Music Blocks for Small Devices](#music-blocks-for-small-devices)
* [Music Blocks for the Visually Impaired](#music-blocks-for-the-visually-imparied)
* [Music Blocks Visualizer](#music-blocks-visualizer)
* [Music Blocks Advanced Examples](#music-blocks-advanced-examples)
* [Music Blocks Maintenance](#music-blocks-maintenance)
* [Add real-time collaboration to Music Blocks](#add-real-time-collaboration-to-music-blocks)
* [Music Blocks Ensemble Studio](#music-blocks-ensemble-studio)
* [Music Blocks Time Worlds](#music-blocks-time-worlds)
* [Music Blocks Performance Observatory](#music-blocks-performance-observatory)

------------

## Sugar Labs and the Life Sciences

**Prerequisites**
 - Proficiency in **JavaScript** and/or **Python**
 - Proficiency with Music Blocks and/or Sugar Activity development
 - Familiarity with Constructionism and Papert's Microworlds

**Description**<br>

There is little overlap between Sugar activities and the life
sciences, and yet the life sciences could definitely be a rich venue
for "things to think with". "You cannot think about thinking without
thinking about thinking about something", so why not think about
something as fundamental and import as health and well being?

We have few underdeveloped candidate ideas, such as the nutrition
plugin that runs in the Sugar Turtle Blocks activity and in Music
Blocks. But we are open to your project ideas.

**Project Length**: **350** hours<br>

**Difficulty**: **Hard**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)

------------

## Music Blocks for Small Devices

**Prerequisites**
 - Proficiency in **JavaScript**
 - Proficiency with Music Blocks

**Description**<br>

The Music Blocks UX was designed for desktop environments. Although it
works pretty well on tablet devices, the experience on a phone or
other small touch device is an embarassment. In the past, we've
disable editing on small devices to maintain some dignity. But the
phone has become the primary vehicle through which many of our users
(or potential users) have access to computing.

This project is to design a new UX for Music Blocks for small
devices. It is TBD whether or not this entails a separate application
or modifications to the existing UX.

**Project Length**: **350** hours<br>

**Difficulty**: **Hard**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)

**Design Mentors**: [Devin Ulibarri](https://github.com/pikurasa/)

------------

## Music Blocks for the Visually Impaired

**Prerequisites**
 - Proficiency in **JavaScript**
 - Proficiency with Music Blocks

**Description**<br>

The Music Blocks UX was designed for desktop environments. In 2026 we
made some headway in making it Aria-compliance (using the W3C WAI-ARIA
[Accessible Rich Internet Applications] specification to help meet web
accessibility standards like WCAG 2.2 and Section 508.) However,
compliance is a far cry from having an UX that is approachable for a
blind child.

This project is to design a new UX for Music Blocks for the visually
impaired. It is TBD whether or not this entails a separate application
or modifications to the existing UX.

**Project Length**: **350** hours<br>

**Difficulty**: **Hard**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)

**Design Mentors**: [Devin Ulibarri](https://github.com/pikurasa/)

------------

## Music Blocks Visualizer

**Prerequisites**
 - Proficiency in **JavaScript**
 - Proficiency with Music Blocks

**Description**<br>

One of the long standing issues with the Music Blocks UX has been
"seeing the forest for the trees." One can get lost in a long chain of
blocks and lose sight of your overall composition. It is especially
problematic when dealing with multiple voices (mice) that need to
operate in sync with each other.

The idea behind this project is to build a new visualizer widget to
allow our users to see what is happening with their project as it
performs. Several ideas have been kicked around, such as displaying a
real-time score of the performance, with indicators of Music Blocks
features such as graphics, and a way to go back and forth between the
score and the blocks themselves. But we are open to other approaches
as well (and whereas reading sheet music is not a skill every user has
developed, it would make sense to include alternative representations
as well. Looking forward to hearing your ideas.

**Project Length**: **150** hours<br>

**Difficulty**: **Medium**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)

**Design Mentors**: [Devin Ulibarri](https://github.com/pikurasa/)

------------

## Music Blocks Advanced Examples

**Prerequisites**
 - Proficiency in **Music Blocks** programming
 - Knowledge of Music Pedogogy

**Description**<br>

While we have a large number of example projects (just shy of 150), we a light in three areas: (1) example projects that touch on advanced features, such as temperament and mode; (2) example projects that highlight aspects of music education; and (3) fun projects that highlight the power and playfulness of Music Blocks.

**Project Length**: **150** hours<br>

**Difficulty**: **Medium**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)

**Design Mentors**: [Devin Ulibarri](https://github.com/pikurasa/)

------------

## Music Blocks Maintenance

**Prerequisites**
 - Experience with GitHub Actions or CI/CD platforms
 - Experience with Docker and containerization
 - Experience with JavaScript/Node.js testing frameworks
 - Understanding of DevOps principles and automated deployment
 - Familiarity with Git workflows and versioning tools
 - Familiarity with Music Blocks

**Description**<br>

With the advent of AI-assisted coding, we are drowning in a flood of
pull requests, over 350 at the time I am writing this, there is a
improve the tooling we have in place to assist our review team.

There are two extremes, neither of which is suitable for Music Blocks:
have AI unilaterally approve or reject PRs or have a human reviewer
unilaterally approve or reject PRs. The former fails less on technical
merits, than on the more nuanced understanding the project: what
features actually matter to our users is not yet an area that the AI
tooling has demonstrated understanding. The latter fails in large part
due to sheer volume. But also, the codebase is massive and complex and
it is hard to anticipate the impact of even small changes.

We've implemented Code Rabbit, which has been very useful in surfacing
useful/actionable suggestions (roughly 75% are spot on). And we've
been beefing up the CI/CD pipelines to better ensure that any code
changes don't introduce regressions. But the burden is still too great
on the reviwers.

We need some new ideas and cleaner implementations of our PR
processes.

We also need to replace some tired or abandoned libraries, especially
`createjs`, which is unmaintained upstream.

Release management is also impacted and should be addressed in your
proposal.

**Project Length**: **150** hours<br>

**Difficulty**: **Medium**<br>

**Coding Mentors**: [Walter Bender](https://github.com/walterbender/)
  [Om Santosh Suneri](https://github.com/omsuneri)<br>

-------------

# Add real-time collaboration to Music Blocks

**Prerequisites**<br>
 - Experience with JavaScript
 
**Description**<br>

The Python version of Turtle Blocks has a collaboration mode, where
the learner can share stacks of code and, in real time, share
graphical output. This project is to add similar functionality to
Music Blocks. Following the pattern of Turtle Blocks collaboration is
pretty straight-forward. What makes this project difficult is that
Music Blocks will require a higher degree of synchronization.

Specifically, we would be working toward accomplishing the following:

* Server-side data storage and proxying
* API to syncrhonize Music Blocks projects across browsers
* Features to perform projects in sync, in real time, with low latency

**Project Length**<br>

**350** hours

**Difficulty**<br>

**High**

**Coding Mentors**<br>
[Walter Bender](https://github.com/walterbender/)
[Devin Ulibarri](https://github.com/pikurasa/)

-------------

## Music Blocks Ensemble Studio

A studio for building a band whose players listen, answer and coordinate.

**Prerequisites**: JavaScript, Music Blocks, and an interest in how programs run side by side

**Description**<br>

In Music Blocks, each mouse plays its own part. A mouse can signal another, but the signal is only a name and cannot say what was played.

Ensemble Studio is a new workspace for musical conversations. A student sets up the players, decides who answers whom and how, then watches the band perform. The studio writes ordinary Music Blocks code, so students can open it, learn from it and change it.

The goals are:

 - Band setup: add players and give each an instrument and a part
 - Conversation rules: repeat, reverse, invert or transpose what another player sent
 - Coordination: take turns, wait for several players and start together on the beat
 - Live view: see who is playing, who is waiting and what was passed on
 - Safety: stop endless reply loops and explain why a player is stuck
 - Example pieces, tests and documentation

**The hard part**: passing played music between programs running side by side, while keeping every reply in time.

**Project Length**: **350** hours<br>

**Difficulty**: **Hard**<br>

**Coding Mentors**:

-------------

## Music Blocks Time Worlds

Let students design musical time itself: cycles, layers and changing speed.

**Prerequisites**: JavaScript, Music Blocks and basic rhythm

**Description**<br>

Music Blocks already lets students set a meter and a tempo. It is harder to design a repeating rhythm cycle of their own, or to change speed smoothly.

The idea is to let students build their own musical time. They could define a cycle, such as 16 beats with chosen accents, and place music inside it. They could also let one voice slowly speed up and then meet the others again.

The goals are:

 - Blocks to create and name a rhythm cycle
 - Blocks to speed up or slow down smoothly
 - A way to tell when two cycles meet
 - A small panel to set a cycle's length and accents
 - Example projects and documentation

**The hard part**: changing speed during playback without voices drifting apart, and keeping exports correct.

**Project Length**: **350** hours<br>

**Difficulty**: **Hard**<br>

**Coding Mentors**:

-------------

## Music Blocks Performance Observatory

An early warning system that catches slowdowns before they reach students.

**Prerequisites**: JavaScript, Music Blocks, testing and GitHub Actions

**Description**<br>

Many small changes make Music Blocks faster, but a later change can quietly undo them. My GSoC 2026 project measured and fixed several slow parts. This idea is the next step: keep it fast.

The idea is to check speed automatically on every proposed change and say clearly what became slower. It would build on the 2026 benchmarks and on [PerfSense](https://github.com/ssz2605/PerfSense-AI), a tool that compares repeated runs to tell real slowdowns from random noise. No AI is needed.

The goals are:

 - A light performance report that is off by default and costs nothing when off
 - Measures for project loading, smooth playback, long pauses and memory
 - A set of 6 to 8 sample projects, small and large
 - Checks that stay reliable on noisy shared test machines
 - A simple report on each pull request (proposed change)
 - Three real slow spots fixed, with before and after results

**The hard part**: telling a real slowdown from random noise on shared test machines, and tracing it to its cause.

**Project Length**: **175** hours<br>

**Difficulty**: **Medium**<br>

**Coding Mentors**:

-------------

## IDEA TITLE

**Prerequisites**<br>
 - Experience with ...
 - Experience with ...
 - Experience with ...

**Description**<br>

**Project Length**<br>

**???** hours

**Difficulty**<br>

**???**<br>

**Coding Mentors**<br>

**Assisting Mentors**<br>

-----------

# Administrative Notes

Above are a list of ideas we've planned for GSoC 2027 projects.
If you have any ideas which can be useful to us, but are not in the
list, we'd love to hear from you.  You need not be a potential
student or a mentor to suggest ideas.

   * [Criteria for Ideas](#criteria-for-ideas)
   * [Coding Mentors](#coding-mentors)
   * [Assisting Mentors](#assisting-mentors)
   * [Everyone Else](#everyone-else)
   * [Suggested Issues](#suggested-issues)

## Criteria for Ideas

1. Does it fill an empty pedagogy niche in the activity set for Sugar
   or Sugarizer,
2. Does it increase quality of our software products (Sugar, activities,
   Music Blocks, or Sugarizer),
3. Does it _not_ involve any project infrastructure, e.g. not another
   app store, web site, or developer landing page,
4. Do we have a developer _now_ who would be willing and able to do it
   if a student was not available, and who can _promise_ to do it if a
   student is not selected; these are shown as a _coding mentor_,

## Coding Mentors

For each idea, we must have offers from one or more _coding mentors_
willing and able to assist students with coding questions.

Requirements for a _coding mentor_ are a demonstrated coding ability
in the form of contributions of code to Sugar Labs.

Mentors for a project will be assigned after proposals are received.

## Assisting Mentors

For each idea, we may have offers from mentors _who do not code_ but
are willing to assist students in various other ways, such as
gathering requirements, visual design, testing, and deployment; these
are shown as an _assisting mentor_.

The only requirement for an _assisting mentor_ is _knowledge of
the project_.

Mentors for a project will be assigned after proposals are received.

## Everyone Else

Everyone else in Sugar Labs may also be involved with these
projects, through mailing lists, Wiki, and GitHub.

The difference between a _mentor_ and _everyone else_, is that a
_mentor_ is obliged to respond when a student has a question, even if
the answer is "I don't know."  When a _mentor_ receives a question for
which the best forum is _everyone else_, then they are to respectively
redirect the student to ask _everyone else_.  See ["Be
flexible"](https://github.com/sugarlabs/docs/blob/master/src/CODE_OF_CONDUCT.md#be-flexible)
and ["When you are unsure, ask for
help"](https://github.com/sugarlabs/docs/blob/master/src/CODE_OF_CONDUCT.md#when-you-are-unsure-ask-for-help)
in our Code of Conduct.

## Suggested Issues

For some ideas, there is a list of 'Suggested issues to work on'.
These may help you to get familiar with the project.  The more
you work on these issues, the more experienced you will be for
the project.  However, this is not a strict list.  You _should_
try and explore other issues as well.
