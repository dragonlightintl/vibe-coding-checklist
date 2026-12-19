# The 7-Step Vibe Coding Checklist

**Five Disciplines. Thirteen Decades of Evidence.** Korrigon · dragonlightintl.github.io · December 2026 · Version 1.0

---

## Step 1: Brainstorm

*Generation and evaluation compete for the same cognitive bandwidth. Running them simultaneously degrades both.*

- [ ] The build starts from the result, not the process
- [ ] A best-in-class reference pass from adjacent domains
- [ ] A hard boundary between the two passes: generate, then constrain
- [ ] Each element tagged probabilistic or deterministic

## Step 2: Define

*Every hour spent defining done saves days spent rebuilding.*

- [ ] Acceptance criteria first: each one verifiable true or false
- [ ] Guardrails locked: out-of-scope and non-negotiable constraints named
- [ ] Two success horizons written: 30 days and 1 year
- [ ] Reference corpus pinned before planning begins
- [ ] Must-have ranked apart from should-have

## Step 3: Plan

*Firm enough to execute, loose enough to survive contact with reality.*

- [ ] A mockup before any code
- [ ] Sequenced by risk, not convenience
- [ ] The user's journey mapped, not just the task list
- [ ] Checkpoint gates set in advance

## Step 4: Build

*Sequential construction accumulates invisible debt. Iterative construction surfaces it early enough to pay.*

- [ ] One piece at a time, checkpoint after each
- [ ] Sycophancy check at every checkpoint
- [ ] Each checkpoint run as a PDSA cycle
- [ ] Context degradation watched as a real signal

## Step 5: QA

*Each layer catches failure modes invisible to the other two.*

- [ ] Layer 1: automated checks on every deterministic component
- [ ] Layer 2: hands on the artifact, used the way its end user will
- [ ] Layer 3a: pre-mortem written before QA closes
- [ ] Layer 3b: red team pass from outside the build conversation
- [ ] Layer 3c: controlled chaos for deployed systems

## Step 6: Deploy

*Uncontained failure propagates at the speed of the system's coupling.*

- [ ] Drafts before sends, staging before production
- [ ] First deploy at the smallest possible blast radius
- [ ] Widening sequence written before the canary ships
- [ ] Rollback rehearsed before it is needed

## Step 7: Improve

*Corrections that stay one-off fixes never compound. Rules that never get audited outlive their truth.*

- [ ] Correction-to-rule pipeline running on everything
- [ ] Rules audited on a cadence
- [ ] Deterministic skills migrated to scripts
- [ ] Dreyfus gate before any scripting
- [ ] Fresh sessions for fresh work

---

## The Grounding

### Step 1: Brainstorm

Guilford (1950) identified divergent and convergent thinking as distinct cognitive operations. Collapsing generation and evaluation into a single pass degrades both: Diehl and Stroebe (1987) demonstrated that production blocking kills brainstorming output, and Nijstad, Stroebe, and Lodewijkx (2003) located the mechanism in disrupted associative chains. The two-pass discipline separates generation from constraint-setting with a hard temporal boundary. During the brainstorm, each element gets tagged probabilistic or deterministic, a classification that determines the QA approach (Step 5), the deployment pattern (Step 6), and the automation candidacy (Step 7).

### Step 2: Define

Requirements failure is the leading cause of project failure: the Standish Group (1994) found requirements-related factors accounted for 36.9% of all failure causes across 8,380 applications. Boehm (1981) quantified the economics: a defect caught at requirements costs 1x to fix, and the same defect caught in production costs 50-200x. Defining done is a distinct cognitive act from planning how to get there, and every acceptance criterion carries one standard: verifiable true or false without ambiguity (Cohn, 2004). Guardrails, the two success horizons, and the pinned reference corpus all do the same job, closing the gaps between mental models before the gaps surface as rework.

### Step 3: Plan

Planning is risk-informed sequencing. Boehm (1988) demonstrated with the spiral model that the riskiest components belong first because they carry the highest information value: if they fail, the failure arrives early and cheap. The mockup rule rests on the same economics. Rettig (1994) showed that low-fidelity prototypes surface embedded assumptions at the cheapest possible moment, and Virzi (1992) proved that 4-5 test interactions surface roughly 80% of the problems, which makes mockup validation viable on every project rather than just the big ones. The definition of done stays firm while the execution plan stays adaptive: two documents doing two different jobs.

### Step 4: Build

The Standish Group (2015) measured iterative projects succeeding at roughly four times the rate of sequential ones, 39% versus 11%, and Serrador and Pinto (2015) confirmed the finding independently across 1,386 projects. Each checkpoint runs as a Plan-Do-Study-Act cycle, and Deming (1993) was precise about the third word: Study means learning from results, not checking compliance. The sycophancy check belongs at the same gates. An agent that has challenged nothing across a working session is reporting mood back, not quality, and building on that report compounds exactly like building on an unverified component. Context degradation in long sessions is the third checkpoint signal: declining output quality and drift from early instructions are properties of accumulation, answered with a fresh session and explicit state carry-forward.

### Step 5: QA

No single testing layer is sufficient. Reason (1990) showed why: harm gets through only when the holes in every defense layer line up. Layer 1 is structural, automated checks on every deterministic component, a practice Nagappan et al. (2008) measured at 40-90% defect reduction for 15-35% additional development time. Layer 2 is experiential: checking is machine-decidable confirmation while testing is sapient exploration (Bolton, 2009), and only hands on the artifact catch the workflow that works and feels wrong. Layer 3 is adversarial: Klein (2007) introduced the pre-mortem, which exploits prospective hindsight, a mechanism Mitchell, Russo, and Pennington (1989) measured at roughly 30% more identified risks, and the adversarial frame stands outside the one the first two layers share. The probabilistic-deterministic tagging from Step 1 routes each component to its layers.

### Step 6: Deploy

Klein (1998) found that experienced operators mentally simulate a course of action before committing to it; a draft state or staging pass builds that simulation into the pipeline where it no longer depends on memory. The canary pattern carries 130 years of sentinel logic, from Haldane's (1895) mine-gas physiology to the staged software rollout Humble and Farley (2010) operationalized: a small, sensitive cohort detects danger before the full population is exposed. Perrow (1984) supplies the theory that makes both practices non-optional. In tightly coupled systems, small failures cascade at the speed of the coupling, and each pre-written rollout stage is a deliberate loosening, a circuit breaker between the deployment and total exposure. The defect and the exposure are separate variables, and the stages manage the second one.

### Step 7: Improve

Every correction to an agent's output is a preference signal at human scale, the mechanism Christiano et al. (2017) demonstrated at training scale, and a correction made twice converts to a permanent rule. Rules decay: Schulz (1998) showed the proportion of conditions inconsistent with a rule rises as the environment shifts, so the rulebook gets audited on a cadence matched to domain drift and the decayed rules get retired. When a recurring judgment produces the same result every time, the knowledge has moved from declarative to procedural (Anderson, 1982) and becomes a script: faster, free per execution, zero drift. The Dreyfus gate guards the boundary, because intuition-dependent expert skills resist proceduralization and scripting them locks the system below its ceiling (Dreyfus and Dreyfus, 1986). Determinism, not frequency, is the criterion.

## Sources

- Anderson, J. R. (1982). Acquisition of Cognitive Skill. *Psychological Review*.
- Boehm, B. W. (1981). *Software Engineering Economics*. Prentice-Hall.
- Boehm, B. W. (1988). A Spiral Model of Software Development and Enhancement. *IEEE Computer*.
- Bolton, M. (2009). Testing vs. Checking. DevelopSense.
- Christiano, P. F., et al. (2017). Deep Reinforcement Learning from Human Preferences. *NeurIPS*.
- Cohn, M. (2004). *User Stories Applied*. Addison-Wesley.
- Deming, W. E. (1993). *The New Economics for Industry, Government, Education*. MIT Press.
- Diehl, M., and Stroebe, W. (1987). Productivity Loss in Brainstorming Groups. *Journal of Personality and Social Psychology*.
- Dreyfus, H. L., and Dreyfus, S. E. (1986). *Mind over Machine*. The Free Press.
- Guilford, J. P. (1950). Creativity. *American Psychologist*.
- Haldane, J. S. (1895). The Action of Carbonic Oxide on Man. *Journal of Physiology*.
- Humble, J., and Farley, D. (2010). *Continuous Delivery*. Addison-Wesley.
- Klein, G. (1998). *Sources of Power: How People Make Decisions*. MIT Press.
- Klein, G. (2007). Performing a Project Premortem. *Harvard Business Review*.
- Mitchell, D. J., Russo, J. E., and Pennington, N. (1989). Back to the Future: Temporal Perspective in the Explanation of Events. *Journal of Behavioral Decision Making*.
- Nagappan, N., et al. (2008). Realizing Quality Improvement through Test Driven Development. *Empirical Software Engineering*.
- Nijstad, B. A., Stroebe, W., and Lodewijkx, H. F. M. (2003). Production Blocking and Idea Generation. *Journal of Experimental Social Psychology*.
- Perrow, C. (1984). *Normal Accidents: Living with High-Risk Technologies*. Basic Books.
- Reason, J. (1990). *Human Error*. Cambridge University Press.
- Rettig, M. (1994). Prototyping for Tiny Fingers. *Communications of the ACM*.
- Schulz, M. (1998). A Model of Obsolescence of Organizational Rules. *Computational and Mathematical Organization Theory*.
- Serrador, P., and Pinto, J. K. (2015). Does Agile Work? A Quantitative Analysis of Agile Project Success. *International Journal of Project Management*.
- The Standish Group. (1994). *The CHAOS Report*. Standish Group International.
- The Standish Group. (2015). *CHAOS Report 2015*. Standish Group International.
- Virzi, R. A. (1992). Refining the Test Phase of Usability Evaluation. *Human Factors*.
