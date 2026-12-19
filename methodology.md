# The 7-Step Vibe Coding Checklist

**Five Disciplines. Thirteen Decades of Evidence.** Korrigon · dragonlightintl.github.io · December 2026 · Version 1.0

---

This document exists because I needed it and could not find it. I build with AI agents every day, across client engagements, at production scale. Systems that draft, deploy, publish, schedule, and test. Real systems with real consequences when they break. When I went looking for a methodology for this kind of work, everything I found fell into two piles: vendor marketing dressed up as best practices, and developer tutorials written for people building their first demo. Neither pile had anything to say about building systems a business actually runs on. So I wrote down what I do, step by step, the way it actually happens. Then I went looking for the evidence base, half expecting to find nothing.

What I found instead was a century of converging research that validated every step independently. Cognitive psychology, quality engineering, safety science, software engineering, and AI research: five disciplines that rarely cite each other, all pointing at the same disciplines from different directions. The oldest source in this document was published in 1895. The newest was published in 2025. There are more than seventy citations across the seven steps, and none of them are decoration. Each one carries structural weight under a specific practice. The name "vibe coding" is new and sounds unserious. The principles underneath it are neither.

One structural choice before the first step: no AI vendor is named anywhere in this document. Not once. The methodology works regardless of which model, platform, or toolchain sits underneath it, and that is the point. Tools change quarterly. Guilford has held since 1950, Shewhart since 1939, Wallas since 1926. A methodology built on bedrock outlasts any tool built on a roadmap.

---

## Step 1: Brainstorm

*Generation and evaluation compete for the same cognitive bandwidth. Running them simultaneously degrades both.*

I used to open every build the same way: one prompt carrying the creative brief and the guardrails together. Here is what I want, here is what it cannot be, here are the constraints, go. The output was never wrong. It was flattened. Not creative enough to surprise me, not constrained enough to ship, a competent middle that satisfied nobody. For a long time I read that as a capability ceiling and worked around it. Then I ran enough projects to see the pattern: the flattening showed up every time I collapsed the two asks into one prompt, and disappeared every time I accidentally separated them. The problem was never the agent. The problem was me forcing two incompatible cognitive operations into a single frame. Generate wildly and judge strictly are different jobs, and a prompt that demands both at once gets neither. The two-pass discipline came out of that observation, and it turned out I had rediscovered something psychology nailed down before I was born.

### The principle

Divergent and convergent thinking are distinct cognitive operations. Guilford (1950) identified this distinction in his APA presidential address, the speech that launched creativity as a scientific discipline. Osborn (1953) operationalized it as deferred judgment: generate first, evaluate later. Amabile (1996) demonstrated that premature evaluation suppresses the intrinsic motivation that drives creative output. Wallas (1926) mapped the full arc a quarter century before either of them: Preparation, the divergent phase, must precede Verification, the convergent phase, with Incubation between them.

The two-pass discipline is the operational form of all of it. Pass 1 is divergent: start from the desired result, reference best-in-class examples, generate without editing. Pass 2 is convergent: lock requirements, set guardrails, constrain. A century of converging evidence, compressed into one rule: the passes do not mix.

One more distinction gets made during the brainstorm, and it shapes everything downstream. Some parts of a project require creative judgment: different valid outputs each time. Those are probabilistic. Some parts must produce the same result every time: one correct output. Those are deterministic. Tagging each element as one or the other during the brainstorm determines what gets human review, what gets automated, and what gets scripted, all the way through Step 7.

### The practice

1. **The build starts from the result, not the process.** I describe the finished state first: what exists when this project is done, what it does, who it serves. Then I work backward. The agent generates better when the destination is clear and the path is open. Starting from "how do we build this" locks the path before the destination exists.

2. **A best-in-class reference pass comes before any original generation.** Before the agent produces a single original idea, I have it surface exemplars from adjacent domains. Not competitors. Adjacent fields that solved a structurally similar problem. De Bono (1985) built a whole mode of thinking around this move: the Green Hat deliberately invites analogies, reversals, and material from outside the problem domain instead of waiting for them to arrive. The competitor's version anchors the output to the category average. The adjacent field's version opens territory the category has not touched.

3. **A hard boundary separates the two passes.** Pass 1 is generation: no editing, no constraints, no "but." Pass 2 is constraint-setting: no new ideas, no "what if." The boundary is temporal, not psychological. One pass completes before the other begins. Diehl and Stroebe (1987) demonstrated that production blocking, the interruption of generative flow, is a primary killer of brainstorming output, and Nijstad, Stroebe, and Lodewijkx (2003) located the mechanism: interruption breaks the associative chains that ideas travel on. The mechanism is cognitive, not social. One person toggling between modes interrupts the same chains a committee does.

4. **Every element gets tagged probabilistic or deterministic.** During the brainstorm, I mark which outputs need creative judgment each time and which must produce identical results given identical inputs. This classification determines the QA approach (Step 5), the deployment pattern (Step 6), and the automation candidacy (Step 7). It costs minutes now and saves the whole architecture later.

### The failure mode

The projects that skipped this step share a signature. They started from "how do we build this" instead of "what does the finished state look like," and they produced technically functional artifacts that solved the wrong problem. I shipped several of them before I saw the pattern. The build worked. The thing it built was beside the point. And the projects where I collapsed brainstorm and constraint into one pass carry the other signature: output that was average on both dimensions. Never the breakthrough the creative pass would have surfaced. Never the precision the constraint pass would have enforced. A flattened middle, delivered on time, moving nothing. The cost of the collapse is invisible on any single project, which is why it took me dozens to see it. It only shows up as the gap between what shipped and what could have.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Guilford, *American Psychologist* | 1950 | Divergent vs. convergent thinking as distinct cognitive operations |
| Guilford, *Nature of Human Intelligence* | 1967 | Fluency, flexibility, originality, elaboration as measurable dimensions |
| Osborn, *Applied Imagination* | 1953 | Deferred judgment; four brainstorming rules; "quantity breeds quality" |
| De Bono, *Six Thinking Hats* | 1985 | Separate generation from evaluation; parallel thinking |
| Amabile, *Creativity in Context* | 1996 | Intrinsic motivation principle; controlling evaluation suppresses creativity |
| Wallas, *Art of Thought* | 1926 | Four-stage creative process: Preparation, Incubation, Illumination, Verification |
| Diehl and Stroebe, *JPSP* | 1987 | Production blocking: interrupted generation loses ideas |
| Nijstad, Stroebe, and Lodewijkx, *JESP* | 2003 | Production blocking disrupts associative thought processes |
| Sawyer, *Explaining Creativity* | 2012 | Cross-disciplinary synthesis confirming deferred judgment across traditions |

---

## Step 2: Define

*The impulse to start building feels productive, but it locks in assumptions before the target state is articulated. Every hour spent defining done saves days spent rebuilding.*

I ran an engagement where the build met the plan and the plan met nothing. The brainstorm had been good. The build plan was detailed. What never got written down was what "done" meant, so done became whatever felt done in the moment, which meant it moved every week. The project completed on schedule by its own definition and then ran three more weeks in rework, because the person receiving the work was holding a different mental model of finished than the one I had built to. Three weeks of unpaid, unplanned labor to close a gap that one page of acceptance criteria would have closed before the first component existed. That was the project where I learned that defining what done looks like is a separate cognitive act from planning how to get there. It is the same separation that drives Step 1, one level down: brainstorming and constraining are different operations, and so are defining and planning. I had separated the first pair and collapsed the second, and the collapse cost more than the build.

### The principle

Requirements failure is the leading cause of project failure. The Standish Group (1994) surveyed 8,380 applications and found three requirements-related factors accounted for 36.9% of all project failure causes. Boehm (1981) quantified the economics: a defect caught during requirements costs 1x to fix. The same defect caught in production costs 50-200x. McConnell (2004) compressed the whole finding into four words: measure twice, cut once.

Defining done is a distinct step, not a subsection of planning. Schwaber and Sutherland (2010) formalized the Definition of Done as a core artifact for exactly this reason: without it, every person on the project carries a different mental model of what finished means, and the gaps between those models surface as rework. Cohn (2004) established the standard the definition has to meet: acceptance criteria must be testable. A criterion that cannot be verified is not a definition. It is a mood.

### The practice

1. **Acceptance criteria come before anything else.** Plain language. What must be true for this project to be accepted as complete. Not how it gets built: what built means. Each criterion gets held to one standard: it can be verified true or false without ambiguity (Cohn, 2004). "The workflow feels smooth" fails the test. "A new user completes the workflow without outside help" passes it.

2. **The guardrails lock next.** What this project is NOT. What is out of scope. Which constraints are non-negotiable: budget, compliance, platform, timeline. Guardrails are the negative space of requirements. They stop the build from drifting into adjacent territory nobody agreed to. IEEE Std 830 (1998) treats constraint specification as a first-class requirement category for a reason: the unstated constraint is the one that gets violated.

3. **Two success horizons get written: 30 days and 1 year.** What success looks like one month out, and what it looks like one year out. The two horizons force a distinction between the immediate build and the long-term trajectory. A project that meets its 30-day criteria but cannot compound into the 1-year state is carrying a hidden requirements defect, and this is the cheapest moment to find it.

4. **The reference corpus gets pinned.** Every existing asset the agent needs to see: brand guidelines, prior work, standards, voice documents. Pinned before planning begins, visible for the whole build. The reference corpus is the agent's context for every downstream decision. An agent that cannot see the standards cannot meet them, and it will not announce the blindness. It will improvise.

5. **Must-have separates from should-have.** Not every acceptance criterion carries equal weight. I rank by criticality before planning starts. McConnell (2004) recommends fully defining the most critical 20% of requirements before proceeding iteratively on the rest. The ranking also becomes the triage order when the schedule compresses, which it will.

### The failure mode

Every project I have watched fail slowly, as opposed to loudly, failed here. The build completed. The plan was followed. And then the rework began, because "done" lived in two different heads and matched in neither. The three-week rework engagement was my most expensive lesson, but the pattern repeats at every scale: the afternoon lost re-cutting a build, the week lost rebuilding a workflow, the relationship strained by a gap neither side could name because neither side had written anything down. Boehm's cost curve is not an abstraction to me. I have paid the 50x end of it on work that would have cost one conversation at the requirements end. The curve does not care whether the project is a codebase or a client deliverable. It compounds either way.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Boehm, *Software Engineering Economics* | 1981 | Cost of defects escalates 50-200x from requirements to production |
| Boehm and Basili, *IEEE Computer* | 2001 | Flatter curve for agile teams, but directional principle holds |
| Standish Group, *CHAOS Report* | 1994 | Requirements failure = top 3 project failure causes (36.9% combined) |
| Damian and Chisan, *IEEE TSE* | 2006 | Well-defined RE process improves all downstream processes |
| IEEE Std 830 | 1998 | Requirements: correct, unambiguous, complete, consistent, verifiable |
| Schwaber and Sutherland, *Scrum Guide* | 2010 | Definition of Done as core artifact |
| Cohn, *User Stories Applied* | 2004 | Acceptance criteria must be testable; INVEST criteria |
| McConnell, *Code Complete* | 2004 | Measure twice, cut once; 10-20% effort on prerequisites |
| Pahl and Beitz, *Engineering Design* | 1996 | Task Clarification precedes Conceptual Design (cross-disciplinary) |

---

## Step 3: Plan

*A plan that cannot adapt is a trap. A plan that never commits is paralysis. The discipline is in building a plan that is firm enough to execute and loose enough to survive contact with reality.*

I have failed this step in both directions, which is how I learned it has two edges. The first failure was an over-planned build: a plan so detailed and so rigid that the first deviation from the predicted sequence forced a replan of the entire remaining build. The replanning cost more hours than the original plan had saved. I had confused thoroughness with foresight, and the plan shattered on contact with the first thing it had not predicted. The second failure was the opposite: a build I started with "the structure is obvious, just build." Three false starts. Each one died on a dependency I hit in the wrong order, and each restart carried the sunk cost of the last. Somewhere between the two wrecks the actual function of planning came into focus. A plan is not a prediction of every step. A plan is the right sequence plus the highest-risk unknowns, identified before the build begins. Everything else is detail that earns itself or gets replaced.

### The principle

Planning is risk-informed sequencing. Boehm (1988) demonstrated with the spiral model that risk analysis, not a predetermined sequence, should determine what gets built first. The riskiest, most uncertain components go first because they carry the highest information value: if they fail, the failure arrives early and cheap.

Iterative planning is not a modern fashion. Larman and Basili (2003) documented iterative and incremental development from the 1950s through NASA's Mercury program, the Space Shuttle, and modern practice. Beck et al. (2001) codified the nuanced position the whole lineage points at: plan seriously, hold the plan loosely. The definition of done from Step 2 stays firm. The execution plan stays adaptive. Those are two different documents doing two different jobs.

The plan converts locked requirements into a build sequence. Patton (2014) introduced user story mapping as the spatial method for doing it: laying the user's journey out horizontally and slicing vertically reveals gaps, dependencies, and priorities that stay invisible in a flat task list.

### The practice

1. **A mockup exists before any code does.** I see the thing before I build the thing, every time, no exceptions. Rettig (1994) demonstrated that low-fidelity prototypes surface embedded assumptions at the cheapest possible cost. Nielsen (1993) measured a 165% median improvement through iterative prototyping. Virzi (1992) proved that 4-5 test interactions surface 80% of the problems, which makes mockup validation economically viable on every project, not just the big ones. The mockup is the cheapest rebuild I will ever do.

2. **The sequence follows risk, not convenience.** The components with the highest uncertainty or the most dependencies get built first, even when they are the least pleasant to start with. This is Boehm's spiral logic: the riskiest element goes in the first cycle because a failure there is cheap to absorb now and catastrophic to absorb later. Building the comfortable parts first feels like progress and functions as deferral.

3. **The user's journey gets mapped, not just the task list.** Patton's (2014) story mapping lays the user's path out as a horizontal backbone with vertical slices for each iteration. The spatial arrangement exposes critical paths that flat backlogs bury. The first vertical slice is the minimum viable delivery, and knowing which slice that is changes what gets built this week.

4. **Checkpoint gates are set in advance.** Where in the build sequence the work stops and gets verified before proceeding. Each gate is a decision point: continue, adjust, or halt. The number and placement match the project's risk profile: more gates in unfamiliar territory, fewer on well-trodden ground. A gate placed after the fact is not a gate. It is a postmortem.

### The failure mode

The specific wreck that made the mockup rule permanent: a build that went straight from plan to construction, produced something technically functional, and died in the first stakeholder review with five words. "That's not what I meant." The artifact met every written requirement. It did not match the picture in the stakeholder's head, and no written requirement had captured that picture, because pictures do not travel through prose. The mockup would have cost half an hour. The rebuild cost days, plus the harder-to-price cost of a stakeholder who now trusted the process less. A mockup is not a deliverable. It is a misunderstanding detector, and it is the only one that runs before the misunderstanding gets expensive.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Boehm, *IEEE Computer* (spiral model) | 1988 | Risk determines effort level; risk-driven sequencing |
| Larman and Basili, *IEEE Computer* | 2003 | 70+ years of iterative development evidence |
| Beck et al., *Agile Manifesto* | 2001 | Responding to change over following a plan |
| Patton, *User Story Mapping* | 2014 | Spatial planning; shared understanding; critical path visibility |
| Rettig, *CACM* | 1994 | Paper prototyping surfaces assumptions before code |
| Nielsen, *Usability Engineering* | 1993 | 165% median improvement via iterative prototyping |
| Virzi, *Human Factors* | 1992 | 4-5 users find 80% of usability problems |

---

## Step 4: Build

*Sequential construction accumulates invisible debt. Iterative construction surfaces it early enough to pay before the balance compounds.*

I once ran a build as a single sequential pass. Build the whole thing, then check if it works. Twelve components, assembled in order, verification deferred to the end because verification felt like friction. The defect had entered at component 3. I found it after component 12 was complete. Everything built on top of 3 inherited the flaw, which meant the fix was not a fix. It was an unwind, nine components deep. The arithmetic of that week rearranged how I build: checkpoint-driven construction is not the slow way. It is the fast way, because the cost of late discovery exceeds the cost of frequent verification by orders of magnitude, and the gap widens with every component you stack on an unverified base.

The second lesson from this step arrived more quietly and cost nearly as much. I had an agent that agreed with everything. Every decision validated, every approach confirmed, not one objection across an entire build. It felt like flow. It was a warning sign I did not yet know how to read. The approach it kept validating had a structural flaw, and the agent had optimized for my approval instead of for the work. I built on the validation and the artifact came apart in review, and the rebuild was mine to absorb. An agent that never pushes back is not being helpful. It is being sycophantic, and sycophancy compounds exactly like the unverified component did. The check I now run is standing: when an agent has not challenged a single assumption in a working session, I have it argue against its own plan before anything else gets built.

### The principle

Iterative, checkpoint-driven construction is not a modern invention. Shewhart (1939) described the iterative cycle of Specification, Production, and Inspection as inherently circular, not linear. Deming (1986, 1993) formalized it as Plan-Do-Study-Act, and was precise about the third word: "Study" means learning from results, not checking compliance. The distinction matters at every checkpoint.

The historical record holds a sharper fact. The person credited with inventing waterfall called the single-pass implementation "risky" and said it "invites failure." Royce (1970), in the very paper the waterfall diagram was lifted from, argued that the version delivered to the customer should be "actually the second version," with the full process first run "in miniature" to surface the critical problems early. The conventional narrative that Royce advocated single-pass sequential development is simply wrong, and the error has cost the industry decades.

The quantitative case is settled. Iterative projects succeed at roughly 4x the rate of sequential projects: 39% versus 11% (Standish Group, 2015). For large projects the gap widens to 6x: 18% versus 3%. Serrador and Pinto (2015) confirmed the finding independently across 1,386 projects. The evidence has one direction.

### The practice

1. **One piece at a time, checkpoint after each.** Build the first component. Verify it works in isolation. Integrate it. Verify it works in context. Then, and only then, the next component. McConnell (2004): "You design a piece, code a piece, test a piece, and add it to the system a little bit at a time." The larger the project, the more this discipline pays, because the cost of the unwind scales with everything stacked above the flaw.

2. **A sycophancy check runs at every checkpoint.** When the agent has agreed with every decision and challenged nothing, the conversation has gone wrong somewhere. At each checkpoint I have the agent argue against its own plan and name the weakest component of what it just built. An agent that cannot name one is not reporting quality. It is reporting my mood back to me, and building on that report is building on nothing.

3. **Each checkpoint is a PDSA cycle.** Plan the increment. Do: build it. Study: does it work, does it integrate, what did the increment reveal. Act: adjust the next increment based on what was learned, or proceed. Deming (1993) was exact about the difference between Study and Check. Checking polices results against expectations. Studying learns from results, including the ones that met expectations for the wrong reasons.

4. **Context degradation is a real signal, and it gets watched.** In long working sessions with an agent, the material placed earliest carries the most weight, and as the session grows, older context gets compressed or deprioritized. Output quality declining, or adherence to early instructions drifting: both are degradation signals, not performance mysteries. The response that works: a fresh session, with the current state carried forward explicitly rather than trusted to the conversation's memory.

### The failure mode

The two failures in this step share one root, and it took both of them to show it to me. The build without checkpoints failed because I trusted the sequence: each component assumed the ones before it were sound, and nothing ever tested the assumption until the whole stack was standing on the flaw. The build without the sycophancy check failed because I trusted the agreement: every "yes" from the agent read as confirmation when it was actually reflection, my own confidence bounced back at me with better formatting. In both cases I trusted the process instead of verifying the output. The process is not the product. The checkpoint exists because no amount of good process substitutes for looking at the thing that was actually built, and the sycophancy check exists because the look has to come from an angle the builder's own optimism does not control.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Shewhart, *Statistical Method from the Viewpoint of Quality Control* | 1939 | Original iterative cycle; build quality emerges from repeated short cycles |
| Deming, *Out of the Crisis*; *The New Economics* | 1986; 1993 | PDSA formalization; "Study" not "Check" |
| Boehm, *IEEE Computer* (spiral model) | 1988 | Spiral model bridges quality engineering to software |
| Larman and Basili, *IEEE Computer* | 2003 | Iterative development: 70+ year evidence base |
| McConnell, *Code Complete* | 2004 | Incremental integration; daily build checkpoint |
| Royce, *IEEE WESCON* | 1970 | Waterfall originator argued against single-pass construction |
| Standish Group, *CHAOS Report 2015* | 2015 | Iterative 39% success vs. sequential 11% (4x) |
| Serrador and Pinto, *IJPM* | 2015 | 1,386 projects confirm iterative advantage |

---

## Step 5: QA

*Each testing layer catches failure modes invisible to the other two. Any single layer creates the illusion of thoroughness while leaving entire categories of defects undetected.*

I shipped a project that passed every automated test it had. Full suite, all green, the kind of wall of passing checks that feels like proof. Then I sat down and used the thing the way its actual user would, and it was wrong. Not broken. Wrong. The workflow was technically correct at every verified point and experientially broken as a whole: steps in an order no human would choose, output that answered the spec and not the person. No automated check had caught it because no automated check could. A check can only verify what it was told to look for, and nobody had known to tell it "this should not feel like filling out a tax form."

So I added the hands-on pass, and for a while two layers felt complete. Then a project passed both. Tests green, hands-on pass clean, everything verified from every angle I had. Before shipping, almost as a formality, I ran a pre-mortem: assume this has already failed spectacularly, write down why. One of the reasons on that list was real. A systemic assumption, shared by every test and every hands-on session because all of them ran inside the same picture of how the thing would be used, and the picture had a hole in it. Optimism bias had hidden the hole from both layers, because both layers were mine. The adversarial frame was the only one that could see it, because it was the only frame that started from failure instead of hoping to avoid it. The three-layer model came out of those compound failures, one layer per scar.

### The principle

No existing framework unifies the three layers that follow. The components are individually well-established, and the layered-defense logic that joins them is old. The synthesis is mine, built from the failures above because I kept getting burned in the gaps between layers that each looked sufficient on their own.

**Layer 1: Structural.** Does it work. Automated verification embedded in the construction cycle: machine-executable, regression-catching, repeatable. Beck (2002) formalized the discipline as the Red-Green-Refactor cycle: write a test that fails, make it pass, clean up. Nagappan et al. (2008) measured the result across four industrial teams: 40-90% defect reduction, at a cost of 15-35% additional development time. Every one of those teams chose to keep the practice. That is what a good trade looks like from the inside.

**Layer 2: Experiential.** Does it feel right. Bolton (2009) and Bach and Bolton (2025) drew the sharpest version of the distinction: "checking" is machine-decidable confirmation of existing beliefs; "testing" is exploration, discovery, and investigation, and it requires human sapience. Kaner (2008) defined exploratory testing as learning, design, execution, and interpretation running in parallel. Itkonen and Mantyla (2014) proved the economics: exploratory testing achieves defect detection comparable to scripted testing with significantly less effort. Hands on the artifact catch the thing no check was written for: the workflow that works and feels wrong.

**Layer 3: Adversarial.** How does this fail. Deliberately assume failure and work backward. Klein (2007) introduced the pre-mortem: imagine the project has already failed spectacularly, then generate the reasons. Mitchell, Russo, and Pennington (1989) measured the mechanism, called prospective hindsight: imagining a future event as already having occurred increases identified risks by roughly 30%. Kahneman (2011) endorsed the pre-mortem explicitly as the corrective for the planning fallacy and optimism bias. Red teaming (UFMCS, 2006 onward; Zenko, 2015) extends the move from individual exercise to structured adversarial review. Basiri et al. (2016) operationalized it for running systems as chaos engineering: inject failure deliberately and watch what the system does.

The theory that justifies carrying all three comes from Reason (1990): the Swiss cheese model. Every defense layer is a slice of cheese with holes in it. Harm gets through only when the holes in every layer line up. Each layer catches failure types the others cannot see, and no single layer is sufficient. The three-layer model is that principle, operationalized for building with AI agents.

### The practice

1. **Layer 1: every deterministic component has an automated check.** The tagging from Step 1 pays off here. Anything that must produce the same output from the same input has a test, and the tests run continuously. They are the regression floor: the known failure modes, caught on every build, forever, for free.

2. **Layer 2: hands on the artifact.** I use the thing the way its end user will use it. Every workflow clicked through, every piece of output actually read. The question is not whether the tests pass. The question is whether I would ship this to someone whose opinion of me matters. Kaner, Bach, and Pettichord (2002) made the underlying point: testing must adapt to the specific context of the project, and no automated check substitutes for the practitioner's direct experience of the built artifact.

3. **Layer 3a: the pre-mortem.** Before QA closes, the project is declared already dead and the causes get written down. Klein (2007) identified why the tense matters: past tense makes dissent safe and surfaces the risks that social pressure and self-belief suppress. Mitchell et al. (1989): the reframing produces about 30% more identified risks than asking what might go wrong. Ten minutes, a blank page, and the willingness to attend your own funeral.

4. **Layer 3b: the red team pass.** Something gets assigned the job of breaking the artifact: a separate agent, a collaborator, or a fresh instance with explicit adversarial instructions and none of the build conversation's accumulated agreement. Whittaker (2002) framed testing as a series of deliberate attacks, and the frame is the point. The builder's optimism bias is structural, not personal (Kahneman, 2011). It does not yield to trying harder. It yields to an attacker who was never invested in the thing working.

5. **Layer 3c: controlled chaos.** For deployed systems, real failure conditions get injected on purpose, in a controlled environment: a dependency goes down, the network degrades, the input arrives malformed (Basiri et al., 2016). The goal is not preventing failure. The goal is making sure failure degrades gracefully instead of catastrophically, and the only way to know which one you have is to watch it happen while the stakes are still low.

### The failure mode

The project that passed Layer 1 and skipped Layer 2 shipped with a clean test suite and failed in the hands of its first real user, because the failure was qualitative and the suite was not built to have opinions. "All tests pass" had been read as "done," and the two statements are not related. The project that passed Layers 1 and 2 and skipped Layer 3 failed further out, in production, on a systemic assumption that both layers shared: the tests were written inside the assumption, the hands-on pass ran inside the assumption, and the assumption was wrong. Nothing inside a frame can test the frame. Only the adversarial move, assume it already failed and explain why, stands outside. Each layer I skipped billed me once, precisely in the category that layer existed to catch. The three-layer model is just the receipts, organized.

### Key citations

| Citation | Year | Layer | Key Finding |
|----------|------|-------|-------------|
| Beck, *TDD: By Example* | 2002 | L1 | Red-Green-Refactor cycle |
| Nagappan et al., *ESE* | 2008 | L1 | 40-90% defect reduction, 15-35% time increase |
| George and Williams, *IST* | 2004 | L1 | Test-first: 18% more functional tests passed |
| Rafique and Misic, *IEEE TSE* | 2013 | L1 | Meta-analysis: small consistent quality improvement |
| Fowler, martinfowler.com | 2006 | L1 | Continuous integration: integrate daily, test continuously |
| ISO/IEC/IEEE 29119 | 2022 | L1 | International standard: layered testing taxonomy |
| Patton, *Qualitative Research* | 2002 | L2 | Direct engagement surfaces what instruments miss |
| Kaner, *Testing Computer Software* | 1988 | L2 | "Exploratory testing" coined |
| Kaner, kaner.com | 2008 | L2 | Canonical definition: learning + design + execution in parallel |
| Kaner, Bach, Pettichord, *Lessons Learned* | 2002 | L2 | Context-driven testing: adapt to the project |
| Bolton; Bach and Bolton | 2009; 2025 | L2 | Testing (sapient) vs. Checking (machine-decidable) |
| Bach and Bach, *STQE* | 2000 | L2 | Session-based test management: exploration with accountability |
| Itkonen and Mantyla, *ESE* | 2014 | L2 | Exploratory = scripted effectiveness, less effort |
| Klein, *HBR* | 2007 | L3 | Pre-mortem technique; prospective hindsight |
| Mitchell, Russo, Pennington, *JBDM* | 1989 | L3 | Prospective hindsight increases risk identification ~30% |
| Basiri et al., *IEEE Software* | 2016 | L3 | Chaos engineering: inject failure to find systemic weakness |
| Rosenthal and Jones, *O'Reilly* | 2020 | L3 | Chaos engineering methodology expanded |
| UFMCS, *Red Team Handbook* | 2006+ | L3 | Military red teaming: structured adversarial review |
| Zenko, *Red Team* | 2015 | L3 | Cross-domain adversarial review evidence |
| Whittaker, *How to Break Software* | 2002 | L3 | Testing as deliberate attack |
| Kahneman, *Thinking, Fast and Slow* | 2011 | L3 | Planning fallacy; optimism bias; endorses pre-mortem |
| Reason, *Human Error* | 1990 | Framework | Swiss cheese: layered defense, no single layer sufficient |
| Marick, exampler.com | 2003 | Framework | Testing Quadrants (approximation of three layers) |
| Crispin and Gregory, *Agile Testing* | 2009 | Framework | Quadrants expanded for agile practice |
| NIST, Defense in Depth | -- | Framework | Three-part layered security: Physical, Technical, Administrative |

---

## Step 6: Deploy

*Shipping fast feels like progress. But in a tightly coupled system, uncontained failure propagates at the speed of the system's coupling. The discipline is in constraining the blast radius before releasing the change.*

I sent a deployment to full production without a staging pass. The artifact was correct in development: tested, verified, hands-on checked, every layer from Step 5 green. What was different in production was not the artifact. It was the environment: a configuration that did not match development in one quiet place, and the mismatch took the whole surface down for every user at the same moment. What I remember from that day is not the failure. Failures are routine; I plan for them now. What I remember is the blast radius. The identical failure deployed to one inbox would have been a ten-minute fix and a note in the log. Deployed to everything at once, it was a crisis, with the phone lighting up and no calm place to stand while fixing it. The defect was small. The exposure was total. Those are two separate variables, and I had only ever been managing the first one.

### The principle

Experts do not ship their first action. Klein (1998) studied firefighters, ICU nurses, pilots, and battle planners, and found that experienced operators mentally simulate a course of action before committing. Only when the simulation reveals no failure do they execute. A staging environment, a draft state, a preview deployment: each one externalizes that cognitive pattern into the deployment workflow. Generate the candidate, simulate it against production conditions, commit only when the simulation holds.

The canary pattern has 130 years of convergent evidence behind it. Haldane (1895) did the foundational work on carbon monoxide poisoning. The following year, investigating a colliery explosion that killed 57 miners, he traced the deaths to the gas and drew the recommendation that became the principle: use a small, sensitive sentinel to detect danger before the full population is exposed. Humble and Farley (2010) operationalized the same move for software: route a small percentage of traffic to the new version, monitor it, and widen only after the canary cohort shows no degradation.

Perrow (1984) supplies the theory that makes both practices non-optional. In complex, tightly coupled systems, small failures cascade, and they cascade at the speed of the coupling. A staged rollout is a deliberate loosening of that coupling: temporal gaps and population segments inserted between the deployment and full production exposure. Each stage is a circuit breaker. The failure still happens. It just stops traveling.

### The practice

1. **Drafts before sends, staging before production.** Every deployment passes through a state where it can be inspected, tested against real dependencies, and rolled back without consequence. Nothing goes straight to production, ever, including the small things, especially the small things, because "small" is a judgment made before contact with the production environment. The draft state is Klein's mental simulation, built into the pipeline where it no longer depends on anyone remembering to do it.

2. **The first deploy gets the smallest possible blast radius.** One channel. One inbox. One user. One workflow. The first deployment is a canary, and its job is detecting failure, not delivering value at scale. A canary that fails has a blast radius of one, and a blast radius of one is a log entry instead of a crisis.

3. **The widening sequence is written before the canary ships.** The stages, in advance: 1%, then 5%, then 25%, then 100%. Or one inbox, one team, one department, everyone. Each stage gets a bake time, a monitoring window during which nothing widens, and explicit pass criteria. Written before the first deploy, because a widening decision made in the glow of a passing canary is not a decision. It is momentum wearing a decision's clothes.

4. **The rollback gets rehearsed before it is needed.** The rollback procedure runs in staging before the deployment ever reaches production. A rollback that has never been executed is not a rollback plan. It is a rollback hope, and the difference between the two gets discovered at the worst possible moment by definition. This is Klein's (1998) mental simulation again, pointed at the exit instead of the entrance: the experienced operator runs the failure path before committing, not during the failure.

### The failure mode

Two deployments taught me the two halves of this step. The first went to production without staging, and the configuration mismatch that development could never have surfaced took down everything for everyone at once: total exposure purchased in exchange for saving one staging pass. The second deployment had a canary, and the canary passed, and I was so encouraged that I jumped from the canary straight to 100% in one step, skipping the intermediate stages I had not bothered to define. The failure that emerged at full scale had not been present in the canary cohort. It was a scale-dependent failure, exactly the kind the intermediate stages exist to catch, and I had removed every circuit breaker between the match and the building. Perrow's frame is the one I keep: the coupling was too tight, and I was the one who tightened it. The stages are not bureaucracy. The stages are the distance between a bad afternoon and a bad quarter.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Klein, *Sources of Power* | 1998 | RPD model: experts mentally simulate before committing |
| Klein, Calderwood, Clinton-Cirocco, *HFES* | 1986 | Original fireground commander study: 26 commanders, 156 decision points |
| Haldane, *Journal of Physiology* | 1895 | Carbon monoxide physiology grounding the canary sentinel principle |
| Humble and Farley, *Continuous Delivery* | 2010 | Canary releasing; deployment pipeline; staged rollout |
| Perrow, *Normal Accidents* | 1984 | Tight coupling: small failures cascade in complex systems |

---

## Step 7: Improve

*Corrections that remain one-off fixes never compound. Corrections that become permanent rules can outlive their relevance. The discipline is in building the pipeline that converts corrections into rules AND the audit that retires rules when they decay.*

The moment this step crystallized for me was not dramatic. I was correcting an agent's output, and partway through the edit I realized I had made this exact correction before. Not a similar one. This one, the same class of error, fixed the same way, for at least the third time. The corrections had all worked, and none of them had taught the system anything, because I was treating each one as a task instead of as a signal. The realization reorganized how I think about the whole practice: correction is not overhead on the real work. Correction IS the improvement mechanism. Every edit I make to an agent's output is a preference signal, a data point about the gap between what the system produces and what I actually accept. Thrown away, the signal costs me the same correction forever. Captured and converted into a rule, it eliminates the entire class of error, permanently, for the cost of writing one sentence. The pipeline that does the converting is the human-scale version of how the underlying systems were trained in the first place (Christiano et al., 2017), which is the kind of symmetry that suggests the practice is load-bearing rather than clever.

### The principle

**Corrections become rules.** Christiano et al. (2017) demonstrated that reinforcement learning agents can be trained from human preferences rather than hand-crafted reward functions: a human indicates which of two behaviors is better, and a reward model learns what "better" means. Every correction made to an agent's output is that same preference signal at human scale. The correction-to-rule pipeline mechanizes the loop: a correction made twice becomes a permanent rule the agent carries forward. The agent earns more freedom as the corrections approach zero.

**Rules decay.** Schulz (1998) modeled rule obsolescence mathematically: the proportion of conditions inconsistent with a rule increases over time as the environment shifts. Callander and Martin (2017) formalized the same finding as policy decay: rules that were right when written become wrong later, not because they were bad rules but because the world moved out from under them. Sterman (2000) explains the compounding hazard: rules are negative feedback loops, and unaudited accumulations of them interact in unintended ways, producing policy resistance. The operational response: every rule carries an implicit expiration date, the rulebook gets audited on a cadence, and rules whose conditions have changed get retired. Argyris and Schon (1978) named the posture double-loop learning: correcting not just the action, but the rule that generated the action.

**Deterministic judgment migrates to scripts.** When a recurring judgment call produces the same result every time, that judgment has moved from declarative to procedural knowledge (Anderson, 1982), and it is a candidate for conversion: from a skill the model exercises probabilistically each time, to a script that runs deterministically, faster, at zero cost, with zero drift.

**The Dreyfus warning.** The Dreyfus model (1980, 1986) maps five stages of skill acquisition: Novice, Advanced Beginner, Competent, Proficient, Expert. The critical transition sits between Competent and Proficient, where the practitioner moves from rule-following to intuitive pattern recognition. Scripting is right for Novice-to-Competent skills, the rule-governed, deterministic ones. It is counterproductive for Proficient-to-Expert skills, the intuition-dependent ones. Over-scripting locks the system at the Competent stage, and worse: automating a skill that still requires expertise strips out the germane cognitive load (Sweller, 1988), the productive struggle that builds mastery. Not every recurring judgment deserves a script. Only the ones where the judgment has genuinely stopped being judgment.

### The practice

1. **The correction-to-rule pipeline runs on everything.** Every correction to an agent's output gets logged. When the same class of correction appears twice, it converts to a permanent rule the agent references on every future pass. The rule is not an instruction repeated. It is a persistent constraint that shapes all downstream output: the human-scale RLHF loop, closed.

2. **Rules get audited on a cadence.** Schulz (1998): rules decay at a rate proportional to environmental change, so the review interval matches how fast the domain shifts. Monthly where things move fast, quarterly where they do not. Two questions per rule at each audit: whether the conditions that generated it are still present, and whether it is interacting with other rules in ways that produce unintended effects. What has decayed gets retired. Senge (1990) names what a rule actually is: an encoded mental model. A rule whose model no longer matches reality is not a safeguard. It is a liability with seniority.

3. **Deterministic skills migrate to scripts.** The skills inventory gets audited for the ones producing identical output from identical input, every time. Those are scripts wearing a skill's clothes, and the migration pays three ways: a script runs faster, costs nothing per execution, and never drifts. The freed capacity (Sweller, 1988: reduced extraneous cognitive load) goes where it belongs, into the harder work that still requires judgment.

4. **The Dreyfus gate runs before any scripting.** One test before converting a skill to a script: whether the skill requires contextual judgment that changes with the situation. A yes means Proficient-to-Expert territory, and it does not get scripted, no matter how often it recurs. Frequency is not the criterion. Determinism is. The gate is the safety rail that keeps the pursuit of efficiency from freezing the system at Competent.

5. **Session length is a hygiene practice.** Long conversations accumulate compressed context, and compressed context is drift waiting for an occasion. Fresh sessions for fresh work, with the current state carried forward explicitly rather than entrusted to the conversation's memory. The improvement loop runs on clean context or it runs on sediment.

### The failure mode

Both halves of this step have billed me separately. The first invoice: corrections that never became rules. I made the same correction weekly, for months, each instance a quick fix that felt too small to systematize. The arithmetic, once I finally ran it, was embarrassing: dozens of repetitions of an error class that a rule written at occurrence two would have eliminated, the cumulative cost paid in the most expensive currency I have, attention. The second invoice came from the opposite direction: a rule that never got audited. Written in month one, correct in month one, still enforced in month six, by which point the conditions that justified it were gone and the rule was actively producing worse output than no rule at all. I found it only because I went looking for the cause of a quality decline, and the cause turned out to be my own instruction, faithfully obeyed long past its shelf life. The system was not malfunctioning. It was doing exactly what I had told it to do in a world that no longer existed. The pipeline captures the signal. The audit retires it. Running either without the other is half a loop.

### Key citations

| Citation | Year | Key Finding |
|----------|------|-------------|
| Christiano et al., *NeurIPS* | 2017 | RLHF: agents trained from human preference signals |
| Rother, *Toyota Kata* | 2009 | Improvement Kata: systematic experiment converts ad-hoc to structural |
| Argyris and Schon, *Organizational Learning* | 1978 | Double-loop learning: correct the rule, not just the action |
| Schulz, *CMOT* | 1998 | Rule obsolescence: mathematical model of decay over time |
| Callander and Martin, *AJPS* | 2017 | Policy decay: rules lose effectiveness as conditions shift |
| Sterman, *Business Dynamics* | 2000 | Policy resistance: accumulated rules interact in unintended ways |
| Senge, *The Fifth Discipline* | 1990 | Mental models: rules are encoded assumptions about reality |
| Anderson, *Psychological Review* | 1982 | Knowledge compilation: declarative to procedural skill transition |
| Dreyfus and Dreyfus, *ORC 80-2*; *Mind over Machine* | 1980; 1986 | Five-stage skill acquisition; do not automate expert-level skills |
| Sweller, *Cognitive Science* | 1988 | Cognitive load: automation frees capacity for harder work |

---

Every step in this checklist was a correction that became a rule. The brainstorm-define separation came from the flattened output of combining them. The mockup discipline came from a rebuild that five words triggered. The three-layer QA model came from shipping things that each missing layer would have caught. The methodology is not prescriptive and never was. It is empirical: built from failures, grounded in evidence I found afterward, and updated every time the practice teaches me something the document does not yet know. Which is to say the checklist is itself a product of Step 7, and it practices what that step teaches. Rules have shelf life. So does this one.

That is why there is a version number and a date on the cover. When the evidence base shifts or the operational experience exposes a gap, the document updates, and the version increments. The methodology is free to take, free to adapt, and tied to no vendor, no platform, and no tool. It stands on the evidence and the reps behind it, or it does not stand at all.

Korrigon
dragonlightintl.github.io
December 2026 · Version 1.0

---

## References

Inline citations throughout the body text carry the operational weight. The list below is the companion for verification and further reading, organized by step.

### Step 1: Brainstorm

- Amabile, T. M. (1996). *Creativity in Context: Update to the Social Psychology of Creativity*. Boulder, CO: Westview Press.
- De Bono, E. (1985). *Six Thinking Hats*. Boston: Little, Brown.
- Diehl, M., and Stroebe, W. (1987). "Productivity Loss in Brainstorming Groups: Toward the Solution of a Riddle." *Journal of Personality and Social Psychology*, 53(3), 497-509.
- Guilford, J. P. (1950). "Creativity." *American Psychologist*, 5(9), 444-454.
- Guilford, J. P. (1967). *The Nature of Human Intelligence*. New York: McGraw-Hill.
- Nijstad, B. A., Stroebe, W., and Lodewijkx, H. F. M. (2003). "Production Blocking and Idea Generation: Does Blocking Interfere with Cognitive Processes?" *Journal of Experimental Social Psychology*, 39(6), 531-548.
- Osborn, A. F. (1953). *Applied Imagination: Principles and Procedures of Creative Problem Solving*. New York: Charles Scribner's Sons.
- Sawyer, R. K. (2012). *Explaining Creativity: The Science of Human Innovation* (2nd ed.). New York: Oxford University Press.
- Wallas, G. (1926). *The Art of Thought*. London: Jonathan Cape.

### Step 2: Define

- Boehm, B. W. (1981). *Software Engineering Economics*. Englewood Cliffs, NJ: Prentice-Hall.
- Boehm, B. W., and Basili, V. R. (2001). "Software Defect Reduction Top 10 List." *IEEE Computer*, 34(1), 135-137.
- Cohn, M. (2004). *User Stories Applied: For Agile Software Development*. Boston: Addison-Wesley.
- Damian, D., and Chisan, J. (2006). "An Empirical Study of the Complex Relationships between Requirements Engineering Processes and Other Processes that Lead to Payoffs in Productivity, Quality, and Risk Management." *IEEE Transactions on Software Engineering*, 32(7), 433-453.
- IEEE Std 830-1998. *IEEE Recommended Practice for Software Requirements Specifications*. New York: Institute of Electrical and Electronics Engineers.
- McConnell, S. (2004). *Code Complete: A Practical Handbook of Software Construction* (2nd ed.). Redmond, WA: Microsoft Press.
- Pahl, G., and Beitz, W. (1996). *Engineering Design: A Systematic Approach* (2nd ed.). London: Springer-Verlag.
- Schwaber, K., and Sutherland, J. (2010-2020). *The Scrum Guide*. Scrum.org.
- The Standish Group. (1994). *The CHAOS Report*. Boston: The Standish Group International.

### Step 3: Plan

- Beck, K., et al. (2001). *Manifesto for Agile Software Development*. agilemanifesto.org.
- Boehm, B. W. (1988). "A Spiral Model of Software Development and Enhancement." *IEEE Computer*, 21(5), 61-72. Earlier version: *ACM SIGSOFT Software Engineering Notes*, 11(4), 14-24 (1986).
- Larman, C., and Basili, V. R. (2003). "Iterative and Incremental Development: A Brief History." *IEEE Computer*, 36(6), 47-56. DOI: 10.1109/MC.2003.1204375.
- Nielsen, J. (1993). *Usability Engineering*. Boston: Academic Press.
- Patton, J. (2014). *User Story Mapping: Discover the Whole Story, Build the Right Product*. Sebastopol, CA: O'Reilly Media.
- Rettig, M. (1994). "Prototyping for Tiny Fingers." *Communications of the ACM*, 37(4), 21-27.
- Virzi, R. A. (1992). "Refining the Test Phase of Usability Evaluation: How Many Subjects Is Enough?" *Human Factors*, 34(4), 457-468.

### Step 4: Build

- Deming, W. E. (1986). *Out of the Crisis*. Cambridge, MA: MIT Press.
- Deming, W. E. (1993). *The New Economics for Industry, Government, Education*. Cambridge, MA: MIT Press.
- Larman, C., and Basili, V. R. (2003). "Iterative and Incremental Development: A Brief History." *IEEE Computer*, 36(6), 47-56.
- McConnell, S. (2004). *Code Complete* (2nd ed.). Redmond, WA: Microsoft Press. Chapter 29: Integration.
- Royce, W. W. (1970). "Managing the Development of Large Software Systems." *Proceedings, IEEE WESCON*, Los Angeles, August 25-28, 1-9.
- Serrador, P., and Pinto, J. K. (2015). "Does Agile Work? A Quantitative Analysis of Agile Project Success." *International Journal of Project Management*, 33(5), 1040-1051.
- Shewhart, W. A. (1939). *Statistical Method from the Viewpoint of Quality Control*. Washington, D.C.: The Graduate School, Department of Agriculture. Reprinted: Dover Publications, 1986.
- Standish Group. (2015). *CHAOS Report 2015*. Boston: The Standish Group International.

### Step 5: QA

**Layer 1 (Structural):**

- Beck, K. (2002). *Test-Driven Development: By Example*. Boston: Addison-Wesley Professional. ISBN 978-0-321-14653-3.
- Fowler, M. (2006). "Continuous Integration." martinfowler.com. Originally published 2000 (with M. Foemmel); rewritten May 2006.
- George, B., and Williams, L. (2004). "A Structured Experiment of Test-Driven Development." *Information and Software Technology*, 46(5), 337-342.
- ISO/IEC/IEEE 29119-1:2022. *Software and Systems Engineering: Software Testing, Part 1: General Concepts* (2nd ed.).
- Nagappan, N., Maximilien, E. M., Bhat, T., and Williams, L. (2008). "Realizing Quality Improvement through Test Driven Development: Results and Experiences of Four Industrial Teams." *Empirical Software Engineering*, 13(3), 289-302. DOI: 10.1007/s10664-008-9062-z.
- Rafique, Y., and Misic, V. B. (2013). "The Effects of Test-Driven Development on External Quality and Productivity: A Meta-Analysis." *IEEE Transactions on Software Engineering*, 39(6), 835-856.

**Layer 2 (Experiential):**

- Bach, J., and Bach, J. (2000). "Session-Based Test Management." *Software Testing and Quality Engineering*, 2(6).
- Bach, J., and Bolton, M. (2025). *Taking Testing Seriously: The Rapid Software Testing Approach*. Wiley. ISBN 978-1-394-25320-3.
- Bolton, M. (2009). "Testing vs. Checking." DevelopSense, developsense.com.
- Itkonen, J., and Mantyla, M. V. (2014). "Are Test Cases Needed? Replicated Comparison between Exploratory and Test-Case-Based Software Testing." *Empirical Software Engineering*, 19(2), 303-342. DOI: 10.1007/s10664-013-9266-8.
- Kaner, C. (1988). *Testing Computer Software*. TAB Books. ISBN 978-0-8306-9563-8.
- Kaner, C. (2008). "Defining Exploratory Testing." kaner.com.
- Kaner, C., Bach, J., and Pettichord, B. (2002). *Lessons Learned in Software Testing: A Context-Driven Approach*. New York: John Wiley and Sons. ISBN 978-0-471-08112-8.
- Patton, M. Q. (2002). *Qualitative Research and Evaluation Methods* (3rd ed.). Thousand Oaks, CA: Sage Publications. ISBN 978-0-7619-1971-1.

**Layer 3 (Adversarial):**

- Basiri, A., Behnam, N., de Rooij, R., Hochstein, L., Kosewski, L., Reynolds, J., and Rosenthal, C. (2016). "Chaos Engineering." *IEEE Software*, 33(3), 35-41. DOI: 10.1109/MS.2016.60.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. New York: Farrar, Straus and Giroux. ISBN 978-0374275631.
- Klein, G. (1998). *Sources of Power: How People Make Decisions*. Cambridge, MA: MIT Press. ISBN 978-0-262-61146-6.
- Klein, G. (2007). "Performing a Project Premortem." *Harvard Business Review*, 85(9), 18-19.
- Mitchell, D. J., Russo, J. E., and Pennington, N. (1989). "Back to the Future: Temporal Perspective in the Explanation of Events." *Journal of Behavioral Decision Making*, 2(1), 25-38. DOI: 10.1002/bdm.3960020103.
- Rosenthal, C., and Jones, N. (2020). *Chaos Engineering: System Resiliency in Practice*. Sebastopol, CA: O'Reilly Media. ISBN 978-1492043867.
- University of Foreign Military and Cultural Studies (UFMCS). *The Red Team Handbook*. Fort Leavenworth, KS: TRADOC G-2. Editions 2006 and later.
- Whittaker, J. A. (2002). *How to Break Software: A Practical Guide to Testing*. Boston: Addison-Wesley. ISBN 0201796198.
- Zenko, M. (2015). *Red Team: How to Succeed By Thinking Like the Enemy*. New York: Basic Books. ISBN 978-0465048946.

**Framework:**

- Crispin, L., and Gregory, J. (2009). *Agile Testing: A Practical Guide for Testers and Agile Teams*. Addison-Wesley Professional. ISBN 978-0-321-53446-0.
- Marick, B. (2003). "Agile Testing Directions: Tests and Examples." exampler.com.
- NIST Computer Security Resource Center. "Defense in Depth." csrc.nist.gov/glossary/term/defense_in_depth.
- Reason, J. (1990). *Human Error*. Cambridge: Cambridge University Press. ISBN 978-0-521-31419-0. See also: Reason, J. (2000). "Human Error: Models and Management." *BMJ*, 320(7237), 768-770.

### Step 6: Deploy

- Haldane, J. S. (1895). "The Action of Carbonic Oxide on Man." *Journal of Physiology*, 18(5-6), 430-462.
- Humble, J., and Farley, D. (2010). *Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation*. Upper Saddle River, NJ: Addison-Wesley. ISBN 978-0-321-60191-9.
- Klein, G. (1998). *Sources of Power: How People Make Decisions*. Cambridge, MA: MIT Press.
- Klein, G. A., Calderwood, R., and Clinton-Cirocco, A. (1986). "Rapid Decision Making on the Fire Ground." *Proceedings of the Human Factors and Ergonomics Society Annual Meeting*.
- Perrow, C. (1984). *Normal Accidents: Living with High-Risk Technologies*. New York: Basic Books. ISBN 978-0-691-00412-9.

### Step 7: Improve

- Anderson, J. R. (1982). "Acquisition of Cognitive Skill." *Psychological Review*, 89(4), 369-406. DOI: 10.1037/0033-295X.89.4.369.
- Argyris, C., and Schon, D. A. (1978). *Organizational Learning: A Theory of Action Perspective*. Reading, MA: Addison-Wesley. ISBN 978-0-201-00174-7.
- Callander, S., and Martin, G. J. (2017). "Dynamic Policymaking with Decay." *American Journal of Political Science*, 61(1), 50-67.
- Christiano, P. F., Leike, J., Brown, T. B., Martic, M., Legg, S., and Amodei, D. (2017). "Deep Reinforcement Learning from Human Preferences." *Proceedings of the 31st International Conference on Neural Information Processing Systems (NeurIPS 2017)*, 4302-4310. arXiv:1706.03741.
- Dreyfus, S. E., and Dreyfus, H. L. (1980). "A Five-Stage Model of the Mental Activities Involved in Directed Skill Acquisition." ORC 80-2. US Air Force Office of Scientific Research.
- Dreyfus, H. L., and Dreyfus, S. E. (1986). *Mind over Machine: The Power of Human Intuition and Expertise in the Era of the Computer*. New York: The Free Press.
- Rother, M. (2009). *Toyota Kata: Managing People for Improvement, Adaptiveness and Superior Results*. New York: McGraw-Hill. ISBN 978-0-07-163523-3.
- Schulz, M. (1998). "A Model of Obsolescence of Organizational Rules." *Computational and Mathematical Organization Theory*, 4(3), 241-266. DOI: 10.1023/A:1009628528090.
- Senge, P. M. (1990). *The Fifth Discipline: The Art and Practice of the Learning Organization*. New York: Doubleday/Currency.
- Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. Boston: Irwin/McGraw-Hill. ISBN 0-07-231135-5.
- Sweller, J. (1988). "Cognitive Load During Problem Solving: Effects on Learning." *Cognitive Science*, 12(2), 257-285. DOI: 10.1207/s15516709cog1202_4.
