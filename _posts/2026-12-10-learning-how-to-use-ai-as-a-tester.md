---
title: Learning how to use AI as a tester
layout: post
permalink: /learning-how-to-use-ai-as-a-tester/
categories:
  - Training
tags:
  - AI
  - Claude
  - mentoring
---
Over the past couple of months, I have been working with a small group of testers at a company here in the Netherlands, to help them adopt AI as part of their way of working ([I wrote about this before here](/not-everybody-is-an-ai-expert-and-thats-fine/)). So far, it has been a wonderful journey, and in this post, I would like to share some details on what we covered, what we learned along the way, and what's next for them.

I had worked with this group of testers before, getting them started on their test automation journey a few years ago, which meant I already knew a little about their personalities and the things they worked on, which definitely helped. I also knew - since they told me when we caught up at the beginning of this project - that they were quite (and in some cases, really) skeptical about AI. That's not a new thing for me, I myself have been skeptical about AI, too, and to a large extent I still am.

However, these testers now found themselves in a position where the company that recently acquired their company demanded everybody working for them to start working 'AI first'. Interesting motto, yes. I've been working with them for a few months now, as I said, and I still don't know what 'AI first' means. Neither do they. We're not letting that keep up from [doing valuable work](/mentoring/) and learning how to use AI to support their testing activities, though.

Some of the testers I was going to work with actively worked on the automation suite, while others focused on exploratory testing, so we quickly decided that I would work with all of them, but not all at the same time. Parts of the days I was in the office with them, we would spend on general testing support, while in other parts we would focus on using Claude to support their automation efforts.

Since they all started their AI journey pretty much from scratch, we started simple: installing Claude CLI and Claude Desktop, setting up their accounts and asking Claude a few questions, such as _"Can you review these test cases for me?"_ and _"Have a look at this code base and tell me what you would improve and why"_. We then scrutinized the results, which was a good opportunity to talk about how 'chatty' Claude is (as in: it generates a _lot_ of output), building and managing context, and setting some initial guardrails and boundaries on what Claude should and shouldn't do.

The biggest win here wasn't necessarily the output itself. Before these initials prompts, the testers were quite hesitant to even ask Claude something, trying to form the 'perfect' prompt or question, or, in many cases, not even considering asking Claude for help in the first place. After a few weeks, they started losing some of that inhibition and were sending prompts to Claude more and more often.

We then started creating some basic skills to help them create more repeatable actions, including a skill to review the acceptance criteria for the user stories they were working on, as well as one that designed, wrote and then reviewed test cases for those user stories. This taught them more about putting guardrails in place, how to ask Claude to review its own output from different perspectives, as well as setting up connections to their applications (Jira and Confluence, mostly) using an MCP server.

By this time, a significant shift started to take shape: where I previously had to motivate them to use Claude for their tasks, I now had to step on the brake pedal a few times and show them that Claude can't do everything, and that doing things 'by hand' is sometimes the better option (if also the slower). This led to discussions about quality over quantity and the importance of staying at a critical distance of the work at times. We also discussed the risks that relying too much on Claude might have, and what effect using Claude too often has on your brain and your understanding of the work.

Right now, we're building more elaborate skills and agents, for example ones that perform exploratory testing around certain areas of the applications they're working on, and a skill that will help them design more effective test automation by checking the code base and deciding what layers and components are (not) in scope for the behaviour they need to verify.

This should (will) also lead to them working more closely together with the developers, something that they didn't always do before this project. If only because their Claude now has (read-only) access to the application source code, something the testers never really looked into before. Finally, we're also working on defining where Claude fits into their testing and test automation processes.

The project hasn't finished yet (it will likely end January 31st), but I'm already very happy with what I'm seeing, and with the progress that they're making in adopting AI into their work. There's still a few things that I do want to cover in the remaining weeks, but mostly my input has shifted from showing them the way to reviewing their work and suggesting improvements. I for one consider this a big success, and it looks like my client is really happy with the results, too.

We still don't know what 'AI first' means, though...