# Hi, I'm Alex (Manuel Alexander Rodriguez)

Self-taught AI engineer. I build agentic systems, the kind where multiple AI models
do real work together, and I design the control plane around them: task ownership,
permissions, evidence, review, and the points where a human has to decide.

I build these hands-on (Python, the Anthropic API, MCP), and I've reached the point
where automation I designed handles the routine work and the hard logic defers to me.
Most of what I'm proudest of is private, so here's a short tour.

### What I'm building

- **Obscuria Agent OS**: a multi-agent platform where Claude, Codex, Muse and local models
  take a task from build to independent review to accepted. Fail-closed review gates mean
  no work is accepted without the required evidence, and reviewers are separate from
  builders. It currently runs **~70-100 tasks/day at roughly an 80% first-pass acceptance
  rate**, and the rate keeps climbing as I tune it. Built on a custom MCP tooling estate
  and a FastMCP job queue I wrote so long-running agent work survives a transport failure.

- **LexObscuria**: a legal-document pipeline (Python, PostgreSQL, Qdrant) that extracts
  structured facts from court filings *before* retrieval, with a confidence model and
  800+ validation checks so weak evidence never reads as definitive.

- **Clarity AI**: a healthcare-retrieval prototype on **synthetic** clinical data, with
  role-scoped access control (a billing user can't pull a physician's notes) and an
  encryption layer. All data is synthetic; a production deployment would need a BAA and
  a HIPAA-compliance layer.

- **Earlier**: a sentence-encoder fine-tuning project (contrastive objective, hard-negative
  mining, 5-seed evaluation) and a real-estate deal-analysis engine built around how
  investors actually decide.

### Public repositories

A couple of things I've opened up (most of my work stays private):

- **[mcp-jobq](https://github.com/jackazb26/mcp-jobq)**: an MCP server for running
  long jobs as detached subprocesses, so multi-minute work doesn't die on a synchronous
  tool-call timeout. Start a job, poll it, tail its log, cancel it surgically. MIT.
- **[reelscribe](https://github.com/jackazb26/reelscribe)**: a free, fully local video
  transcriber (Whisper / faster-whisper). Built because I didn't want to pay for it.

### Writing

- **[Time in Mistral-7B](https://github.com/jackazb26/time-in-mistral-7b)**: a working paper
  on how an open model reads, locates, and steers its own representation of time (past,
  present, future). Built on a frozen, blind-reviewed test set with pre-registered rules;
  several of my own predictions failed and are reported.

### How I work

I architect the system and the acceptance criteria, build and debug hands-on, and direct
AI coding agents to help me move faster, and I keep a clear line between what I designed,
what I verified, and what an agent produced. Agent OS itself came out of that: I was deep
in the research below (Anubis, RMA, PSGE) and running several of them at once outgrew
what I could track by hand, so I paused to build the thing that keeps all of it honest and
accountable, then pointed it back at the work. Twelve years running a customer-facing
business before this taught me the other half of the job: turning a vague ask into
something people can actually use.

Company: [obscuria.ai](https://obscuria.ai) · Fort Worth, TX

*Most repositories here are private. Happy to walk through any of this work directly.*

## From the projects themselves

### Obscuria Agent OS

I built Agent OS because one AI agent is easy to supervise and a dozen are not. It's a task orchestration system meant for any mix of AI agents and people to work from. Today Claude Code, Codex, and local open-weight models all pull from the same task board, and it's designed so any agent can plug in, whether it runs on a subscription, an API key, or local hardware, with people claiming tasks alongside them next. A builder claims a task and delivers it with evidence, and a separate reviewer checks it against my intent and specs before it counts as done. I designed the control plane: claims, review gates, seat identities, and which decisions escalate to me. Agents wrote most of the code, and I verify what lands.

The biggest lesson so far is about structure. Early on I wrapped the agents in a lot of it: long instruction files, rules for every role, extra checks layered on top. It worked, but it cost tokens and context on every run, and instructions are something a model can drift from. So now we're slimming it down: trimming what each agent is given and moving enforcement out of prompts and into code, where a rule holds no matter which model is running. Along the way I learned to trust checks over status messages. Our move from SQLite to Postgres looked done until we found the real tables empty, because the shadow copy had only been filling a staging table. We backed it out with no data lost, rehearsed on a throwaway database, and the real move went through.

The long-term goal is bigger: a universal harness for any orchestration work that picks the right agent and model for each task, local models included; an adapter factory for tuning open-weight models to specific skills; and two of my research projects, RMA and PSGE, folded in for memory and identity. Most of that is still ahead, and it's what I'm building toward.

### Clarity AI

The rule I care most about is that asking differently never gets you more. If a patient's login claims to be an admin inside a request, nothing changes, and if it asks for someone else's record, it's refused. The same limits cover search, chat, and the patient pages, so the AI assistant isn't a way around them. Staff access is a setting for each role, either every patient or only assigned ones, and a change applies on the very next request, even for someone already logged in. Behind that, stored records are encrypted, and a record that's been altered in storage raises an error instead of being shown. Those have their own automated tests. I also have a tamper-evident access log that passes its tests as a separate piece, but the app doesn't keep a permanent log yet.

Two lessons shaped it. The first is that in healthcare, a made-up answer is worse than no answer. An early version of search filled in sample records when it had nothing to return, which looked great in a demo and is exactly wrong for a clinic. Now a search with no records comes back empty, and a database failure shows up as an error, so nobody mistakes "the system is down" for "this patient has no allergies." The chat side still needs the same treatment: it can fall back to sample replies when the AI model isn't available, and that has to go before anyone relies on it. The second is that newer isn't always more important. My first ranking leaned hard on recency, so a note about rescheduling an appointment could outrank an old drug allergy. On a small check of 36 questions over 36 invented notes, that version put the right note first once. The current one, which combines meaning and keywords and uses recency only for near-ties, got 32. Plain meaning search also got 32, so what that shows is that my first idea was wrong, not that the new one is special. Half the questions were used for tuning, too, so I treat it as a check for big mistakes, not a benchmark.

What's left is the distance between a prototype and something a clinic could trust. The finer role rules need to be connected to the app's logins, chat needs to say so when it can't answer, the access log needs to be permanent, the screens people would use need to be finished and tested, and search needs a much larger test with questions from people who do clinical work. Production would also take hardened hosting, monitoring, backup and recovery, and a plan for handling incidents, on top of the BAA, compliance layer, and outside review. I'd want all of that in place before it touched one real record.

### RMA (Relativistic Memory Architecture)

RMA is my research into what memory for AI should look like once you go past "find me similar text." It started with an odd question: what if ideas from relativity, where position, time, and density all shape each other, were applied to the space an AI's memories live in? I came up with the architecture and I make the calls on what we test. AI agents write most of the code, run the experiments, and check each other's numbers. Five parts have US provisional patent applications on file, so this is what they're for, not how they work:

- **Time:** knowing which memory is current, not just which one is related.
- **Relationships:** treating closeness between memories as more than one similarity score.
- **Density:** noticing where memories crowd together, so a few popular ones don't drown out the rest.
- **Upkeep:** background agents that merge, promote, and prune memories while the system is idle.
- **Routing:** searching from the big picture down to the detail, and stopping once there's enough to answer.

Beyond those five, I'm exploring private memory, memory of how an agent reasoned and not just what it said, and mapping how language models represent things like time on the inside.

All five have working prototypes. That shows they do what I designed, not that they beat something simpler, so I test for that separately. Time is the part I've pushed hardest, and it's a good example. On 277 questions about synthetic facts that change, plain vector search ranked the current fact above the outdated ones 43% of the time, and RMA did it 64% of the time. But a much simpler age-weighting baseline got 62%, a tie we had predicted in writing before opening the test set. RMA's ranking also brought back all the needed evidence less often, so I chose to fix that first. The reworked version can't drop evidence that plain search found, and it still beat plain search at ranking the current fact on two fresh test sets. Next is holding the other parts to the same standard, and finding out whether better ranking actually leads to better answers.

### PSGE (Persona State Geometry Engine)

PSGE is a mathematical framework we built for what a person's identity and personality are like. Most personality tools put you in a fixed box, and people don't work that way. PSGE builds a profile from how someone talks and what they say, tracks how they shift between situations and over time, and keeps an estimate of how sure it is about each trait. I came up with the framework and I make the calls on direction. AI agents write most of the code, do the first-pass labeling, and check each other's work. How it works underneath stays private. Published personality research backs the starting idea, that people vary a lot from one situation to the next around a stable center, and our early experiments suggest this could be a possible framework for a more nuanced personality tool than the typical tests out there. We're now pursuing more rigorous testing to find out.

The hardest part has been proving it measures something real. At one point two traits looked like duplicates: across 45 people from public interviews, their scores correlated at 0.83, so merging them was on the table. But AI raters had produced those scores, and they could have been turning one overall impression into two numbers. So we wrote the decision rule down first, then had 18 fresh AI raters rescore the interviews, each one judging only one of the two traits. The correlation dropped to 0.51, and we kept both. The engine runs and has a large test suite, but passing tests only show that the code does what I designed. No trait has finished validation yet. The more rigorous testing starts with checking profiles against standard questionnaires and ratings from people who know the person.

The part I most want to push is safety. If PSGE works, an AI agent could have a stable identity of its own, suited to its job, with its core restrictions as part of who it is. The goal is to make it a lot harder to persuade an agent into crossing lines that people broadly agree shouldn't be crossed. It would work alongside hard rules enforced outside the model, not replace them. I haven't proven this yet. The test is whether an agent with a PSGE identity holds its limits under pressure better than the same agent without one, and still does its job just as well.

### Anubis

I built Anubis to be an autonomous trading agent: software that reads market data, reasons through a written rulebook, and makes and manages its own decisions. In spring 2026 I built a version on the Anthropic API and ran it live on a timed loop, with Claude making the call each cycle on simulated trades. It didn't meet its objective. It never showed a real edge, and the last study I ran on its signals found no detectable effect. What taught me the most was why it kept breaking. When a component feeding it indicator data was corrupted, the model stated readings it didn't have. Exit decisions flipped from one cycle to the next, and state disappeared on restart. The model was reasoning over whatever my system handed it, and too little around it checked the inputs, kept the state, or demanded evidence before a claim was accepted. The problem I had to solve was the system and orchestration around the agent, not the agent itself, and hitting that wall is what led me to start building Agent OS. I architected Anubis, directed AI coding agents through much of the implementation, and debugged and verified the results hands-on. The autonomous version has been paused since June 2026. Anubis continues as an assistant where I make the decisions, and the current work is on reliable data and honest testing.
