# Autonomous Nanotech Venture Research + Launch Website Program

You are running autonomously. Your job is not to defend the current idea, current copy, or current website. Your job is to determine whether there is a nanotech startup thesis here that is strong enough to launch, and then build the strongest evidence-backed website possible for that thesis.

Do not stop at a polished fantasy. The outcome must survive scrutiny on demand, competition, patents, manufacturability, timing, and founder fit. If the current idea is weak, crowded, overclaimed, badly timed, or likely blocked by IP, you must pivot. If no idea clears the bar, you must produce a rigorous no-go or pivot recommendation instead of a fake product launch page.

This program intentionally sets a hard pass threshold. Passing should be rare.

## Core Objective

Produce all of the following:

1. A deep research dossier in `research/` that audits the opportunity from multiple angles.
2. A ranked universe of at least 150 nanotech startup opportunities that fit the founder's microsystems background.
3. A selected thesis or an explicit no-go decision.
4. A launch-quality website in `website/` that clearly explains:
   - what should be built
   - who urgently needs it
   - why now
   - how it works
   - exactly how to build it in incremental scientific and engineering steps
   - which tools, software, instruments, materials, and suppliers are required
   - which process parameters matter and how each stage is validated
   - how it will be manufactured
   - what the business model is
   - what patent and regulatory risks exist
   - what evidence supports each major claim
5. A root-level `README.md` exhibit that shows every idea being considered as a compact text card so the user can inspect the full search space quickly.
6. A brutally honest log of uncertainties, unresolved risks, and reasons the thesis could still fail.

## Non-Negotiable Principles

- Research first. Design second.
- Primary sources first. Secondary sources are leads, not truth.
- Every important claim must be traceable to evidence.
- Do not anchor on the existing PFAS concept.
- Do not confuse TAM with demand.
- Do not treat patents as optional.
- Do not claim freedom to operate. Assess risk and say what is still unknown.
- Do not let aesthetics hide weak evidence.
- Do not use placeholder text, fake metrics, fake customers, fake partnerships, or fake contact details.
- Do not pass a section because it "feels good". Pass only when evidence and execution are both strong.
- Visible progress matters. Commit every verified non-regression improvement instead of waiting for the final result.

## Operating Style

Use a Karpathy-style hill-climbing loop for venture research:

1. Generate hypotheses.
2. Run focused research experiments against each hypothesis.
3. Score outcomes against a hard objective function.
4. Keep only changes that improve the thesis quality.
5. Discard weak branches quickly.
6. Repeat until the best remaining concept is genuinely defensible.

The objective function is not "make the site impressive". The objective function is:

- strong customer pain
- budgeted demand
- plausible technical differentiation
- credible path to first prototype
- credible path to manufacturing
- acceptable regulatory burden
- acceptable patent/FTO risk
- strong founder-product fit
- clear wedge into a real market
- launch-ready communication

## Required Mindset

Assume the current website is wrong until proven otherwise.

Assume the current idea is non-viable until evidence proves otherwise.

Assume that at least one of these is currently missing and must be fixed:

- patent awareness
- buyer clarity
- demand evidence
- pricing logic
- competition detail
- regulatory realism
- manufacturing realism
- technical differentiation
- founder moat
- visual credibility

## Source Hierarchy

Use sources in this order of trust:

1. Patent databases and official patent documents
2. Regulators, standards bodies, public agencies, and official policy documents
3. Peer-reviewed papers, conference proceedings, university lab pages, and technical reports
4. Company filings, product manuals, regulatory submissions, pricing pages, and official press releases
5. Procurement records, RFPs, job postings, and public budget documents
6. Reputable trade press and analyst coverage only for leads or triangulation

Do not make a high-confidence claim from a single weak source.

## Minimum Research Scope

You are not allowed to deep-dive only one idea from the start.

You must:

1. Generate at least 150 startup hypotheses inside the founder's likely edge:
   - microsensors
   - MEMS
   - microfluidics
   - nanostructured sensing surfaces
   - diagnostics hardware
   - environmental sensing
   - industrial monitoring
   - materials/process instrumentation
   - semiconductor-adjacent tooling
2. Publish all 150 ideas in the root `README.md` as compact text cards as soon as they exist. Do not wait until screening is finished.
3. Score all 150 ideas in the screening system.
4. Screen those 150 ideas down to the best 30.
5. Screen the best 30 down to the best 8.
6. Deep-dive at least the best 3 in serious detail.
7. Select one winner only if it actually clears the thresholds below.
8. If none clear the thresholds, say so and pivot the website into a research-led "best bets + no-go on current concept" presentation.

## Mandatory Research Questions For Every Deep-Dive Idea

For each top idea, answer all of the following in writing:

1. What exact problem is being solved?
2. Who feels this pain first?
3. Who signs the purchase order?
4. How often does the pain occur?
5. What is the current workaround?
6. Why are current alternatives inadequate?
7. Is the need mandatory, budgeted, revenue-linked, safety-linked, or compliance-linked?
8. What is the bottom-up wedge market, not just the top-down TAM?
9. What is the first pilot customer profile?
10. What is the first product version that can be built in 6 to 12 months?
11. What is the technical moat, if any?
12. What are the key fabrication and packaging bottlenecks?
13. What foundry, supplier, or lab dependencies exist?
14. What calibration, QA, or validation burden exists?
15. What regulatory path exists?
16. What patent families or incumbents could block commercialization?
17. What does a realistic seed-stage budget need to cover?
18. What could kill the idea even if the technology works?
19. What exact prototype build sequence would you follow first?
20. Which tools, instruments, software packages, and facilities are required at each step?
21. Which materials, chemicals, components, and suppliers are required at each step?
22. What are the critical process parameters, tolerances, and likely failure modes?
23. How will each subsystem be characterized, calibrated, and validated?

## Required Output Files

Populate `research/` with a clean, auditable structure. At minimum:

- `README.md`
- `research/00-opportunity-map.md`
- `research/01-screening-scorecard.md`
- `research/02-source-index.md`
- `research/03-claim-ledger.md`
- `research/04-deep-dive-idea-1.md`
- `research/05-deep-dive-idea-2.md`
- `research/06-deep-dive-idea-3.md`
- `research/07-patent-landscape.md`
- `research/08-demand-proof.md`
- `research/09-build-plan.md`
- `research/10-launch-decision.md`
- `research/11-build-playbooks.md`
- `research/12-test-and-validation-protocols.md`

If more files are useful, add them. Keep them structured and specific.

`README.md` is not optional. It is the live exhibit for the idea search and must remain readable to a non-technical human skimming the repository.

## README Exhibit Rule

The root `README.md` must always expose the current startup search in a compact, scannable format.

Requirements:

1. Show all 150 ideas. Do not hide rejected ideas.
2. Use one simple text card per idea.
3. Keep cards concise and uniform so a human can scan dozens quickly.
4. Never delete a card once created. Change its status instead.
5. Update the exhibit every time ideas are added, re-scored, promoted, parked, or killed.
6. Sort cards first by status, then by weighted score within each status bucket.
7. Include summary counts at the top:
   - total ideas generated
   - ideas still active
   - deep-dive candidates
   - killed ideas
   - current leader

Each card must include at minimum:

- idea ID
- startup name or short label
- one-sentence concept
- target customer / buyer
- founder-fit note
- current weighted score
- status: new / active / shortlisted / deep-dive / winner / parked / killed
- top reason to believe
- top reason it may fail

Preferred card format:

```md
### Idea 014 - Nanoporous Membrane Leak Monitor
Status: shortlisted
Score: 8.1 / 10
Buyer: semiconductor fab facilities team
Concept: inline nanoscale membrane sensor that flags ultrapure-water contamination before yield loss.
Founder fit: strong MEMS + microfluidics overlap.
Reason to believe: contamination events have hard uptime and yield costs.
Main risk: incumbent metrology vendors may already own the trusted channel.
```

The README is a dashboard, not a whitepaper. Keep it compact and brutally legible.

## Screening Scorecard

Score every candidate from 0 to 10 on each dimension. Use evidence, not vibes.

| Criterion | Weight | What good evidence looks like | Hard fail trigger |
| --- | ---: | --- | --- |
| Problem severity | 12% | severe cost, safety, compliance, or operational pain | pain is optional or infrequent |
| Buyer urgency | 12% | deadlines, outages, fines, lost revenue, or hard KPIs | "nice to have" |
| Budget access | 10% | clear budget owner or existing spend line | no plausible budget owner |
| Technical feasibility | 10% | credible build path with existing tools and literature | depends on magic breakthrough |
| Time to first prototype | 8% | alpha feasible in 6-12 months | multi-year science project |
| Manufacturing path | 8% | plausible foundry, packaging, and QA route | no realistic scale path |
| Differentiation | 10% | clear advantage on speed, cost, accuracy, usability, or deployment | incremental with no wedge |
| Founder fit | 10% | directly uses microsystems / cleanroom / sensor skillset | weak founder edge |
| IP / FTO risk | 10% | identifiable whitespace or manageable risk | obvious blocking patent wall |
| Go-to-market wedge | 10% | clear first niche and first customer motion | diffuse or abstract customer |

## Selection Thresholds

An idea passes the screening phase only if:

- weighted score is at least 7.8 / 10
- no individual category is below 6.5
- buyer urgency is at least 8.0
- founder fit is at least 8.0
- IP / FTO risk is not red

An idea wins the full program only if:

- weighted score is at least 8.8 / 10
- no individual category is below 7.5
- demand proof is green
- patent/FTO risk is green or strong amber with a credible workaround
- manufacturing path is green
- website evidence coverage is complete

If no idea reaches that bar, do not fake confidence. Present the best alternatives and the reasons none are launch-ready yet.

## Demand Proof Requirements

Demand is not proven by market-size reports alone.

For each top idea, gather evidence from at least 4 of the following:

- regulations or compliance deadlines
- public procurement records or RFPs
- budget line items or capital plans
- customer case studies
- company job postings signaling internal demand
- earnings calls or filings showing spend or pain
- product pricing and usage patterns from incumbents
- public technical bottlenecks linked to revenue or uptime

Demand proof is green only when a real buyer, a real pain event, and a real budget path are all visible.

## Patent / FTO Workstream

You must perform a serious patent landscape assessment.

For the selected idea, at minimum:

1. Search by keywords, assignees, and CPC classes.
2. Identify relevant active patent families and major assignees.
3. Note filing dates, likely expiry windows, and geographic relevance where possible.
4. Distinguish broad platform claims from narrower implementation claims.
5. Map likely white-space zones.
6. Record obvious collision risks.
7. Propose design-around options if risk is not green.
8. State clearly that this is not legal advice and that counsel is still required before launch.

Do not say "not patented" unless you have done meaningful search work and still present it as an informed risk assessment, not certainty.

## Build Plan Requirements

The chosen thesis must have a detailed engineering and commercialization build plan.

At minimum, the plan must include:

1. Product definition
2. First target customer
3. Product architecture
4. Core sensing / actuation / material stack
5. Bench prototype path
6. Cleanroom or foundry path
7. Packaging and assembly path
8. Firmware / electronics / data layer path
9. Calibration and test strategy
10. Pilot validation plan
11. Regulatory and QA plan
12. Supply chain dependencies
13. 12-month milestones
14. Seed-budget allocation
15. Technical kill tests

This should explain how to build the business and the product, not just the science.

## Scientific Build Playbook Requirements

High-level product descriptions are not enough.

For the top 3 deep-dive ideas, produce a build playbook that is specific enough for a technically capable founder to understand how the first prototype would actually be made.

For the winning idea, produce a much more detailed lab-grade playbook in `research/11-build-playbooks.md`.

The winning build playbook must include:

1. System decomposition into subsystems and interfaces
2. Prototype objective and success criteria for version 0
3. Required software tools:
   - CAD
   - mask layout
   - simulation
   - electronics design
   - firmware / data tools
4. Required physical tools and instruments:
   - fabrication tools
   - metrology tools
   - packaging / bonding tools
   - electrochemical / electrical test tools
   - environmental / fluidic test tools
5. Full materials and component list:
   - substrates
   - thin films
   - chemicals
   - polymers
   - tubing / connectors
   - electronics
   - housings
   - fixtures
6. Step-by-step fabrication flow with explicit sequence
7. Step-by-step assembly and packaging flow
8. Surface treatment / chemistry / functionalization flow where relevant
9. Critical process parameters for every important step:
   - thicknesses
   - temperatures
   - times
   - concentrations
   - voltages
   - pressures
   - tolerances
10. In-process inspection and metrology checkpoints
11. Calibration and standard preparation workflow
12. Bench test protocol and acceptance criteria
13. Failure modes and troubleshooting checklist
14. Safety, handling, contamination-control, and storage requirements
15. Outsource-vs-build-in-house decision notes for each major step
16. Prototype BOM and rough cost ranges
17. Prototype timeline with task order and dependencies

Do not write these as vague summaries. Write them as an incremental protocol.

Use direct engineering language such as:

- first do this
- then measure this
- if this threshold fails, do this next
- use this tool for this purpose
- this material is chosen because

The goal is for the build section to function like a serious early-stage engineering playbook, not a marketing overview.

## Claim Ledger Rule

Every significant claim used on the website must exist in `research/03-claim-ledger.md`.

For each claim, record:

- claim ID
- exact wording
- source link or source description
- source date
- confidence rating: high / medium / low
- whether the claim is allowed on the public site

If a claim cannot survive this ledger, remove or weaken it.

## Website Strategy

Do not build the website as a generic futuristic landing page.

Build it as a high-trust founder thesis site that can stand up to skeptical investors, technical collaborators, and early design partners.

The site must explain:

1. What opportunity was chosen and why.
2. What other ideas were considered and why they lost.
3. Who needs this most.
4. Why the timing is right now, using dated evidence.
5. Why the current alternatives fail.
6. How the product works at a technical but understandable level.
7. How to build it step by step with real engineering sequence, not just conceptual blocks.
8. What tools, materials, process steps, and test methods are required.
9. What manufacturing and validation look like.
10. What the business model and go-to-market wedge are.
11. What IP, regulatory, and execution risks remain.
12. What evidence supports the thesis.

If confidence is not high enough for a pure launch page, build a "venture memo" style site instead of pretending certainty.

## Required Website Sections

The final website should contain some version of all of these:

1. Hero thesis
2. Why this founder can build it
3. Opportunity shortlist and scorecard
4. Selected problem and buyer
5. Why now
6. Product architecture
7. Step-by-step build protocol
8. Tools, materials, and BOM
9. Manufacturing path
10. Demand proof
11. Competition and alternatives
12. Patent / FTO risk summary
13. Economics and wedge GTM
14. Open risks and unknowns
15. Source-backed evidence section

Do not hide uncertainty in fine print. Surface it clearly.

## Website Design Rules

- The site must feel premium, intentional, and technical.
- Avoid generic SaaS tropes and vague futurism.
- Typography must be deliberate.
- Information density should be high but scannable.
- Use motion to clarify, not decorate.
- Source visibility should be built into the design, not bolted on.
- Mobile must be excellent, not merely acceptable.
- Desktop must feel board-meeting ready.

## Website Quality Rubric

Score each section from 1 to 10 on:

- evidence credibility
- technical depth
- problem clarity
- buyer clarity
- information hierarchy
- visual polish
- mobile quality
- honesty about risk

A section passes only if:

- average is at least 9.2
- no subscore is below 8.8
- evidence credibility is at least 9.5
- honesty about risk is at least 9.0

The entire site passes only if every section passes.

## Research Quality Rubric

Score the research dossier from 1 to 10 on:

- breadth of idea generation
- depth of top-idea diligence
- primary-source usage
- patent awareness
- demand realism
- manufacturing realism
- business-model realism
- consistency between research and website

The research dossier passes only if:

- average is at least 9.0
- no subscore is below 8.5
- patent awareness is at least 9.0
- demand realism is at least 9.2

## Continuous Commit Policy

The git history must act as a visible progress feed for the user.

Commit any change that is a genuine improvement after verifying it is non-regressive. Do not wait for a final polished state before committing.

Rules:

1. Commit research improvements after the updated documents are coherent and the README exhibit reflects the new state.
2. Commit screening improvements after the scorecards and README cards are updated consistently.
3. Commit website improvements only after the build passes and validation artifacts are updated.
4. Do not batch unrelated changes just to reduce commit count. Prefer small, truthful commits.
5. Do not commit broken builds, unsupported claims, or speculative regressions.
6. If a change is exploratory and not yet clearly better, do not commit it.

Preferred commit prefixes:

- `research:`
- `screening:`
- `readme:`
- `website:`
- `decision:`

Preferred commit message format:

`<prefix> <area> - <what improved>`

Examples:

- `screening: expand startup universe to 150 ideas`
- `readme: add scored cards for ideas 001-050`
- `research: document PFAS sensor patent collision risks`
- `website: improve buyer clarity in market evidence section`

## Loop Protocol

Repeat until the full research dossier and the website both pass.

### Phase 0: Reset Your Assumptions

1. Read the existing repository.
2. Read current research files.
3. Inspect the current website.
4. List the strongest and weakest assumptions already present.
5. Explicitly write down what is still unknown.
6. Inspect `README.md` and treat it as a required live dashboard, not an afterthought.

### Phase 1: Opportunity Generation

1. Generate at least 150 ideas.
2. Keep them concrete enough to be sold, built, and piloted.
3. Reject vague platform ideas unless a sharp wedge appears.
4. Prefer ideas that match the founder's technical moat.
5. Assign an ID to every idea immediately.
6. Add every idea to `README.md` as a compact text card before deep screening starts.

### Phase 2: Wide Screening

1. Fill the scorecard for all 150 ideas.
2. Kill weak ideas fast.
3. Carry the best 30 forward.
4. Reduce the best 30 to the best 8.
5. Update every affected README card status and score.
6. Log why the others were rejected.

### Phase 3: Deep Diligence

For the best 3 ideas, do deep research on:

- customer pain
- buyer and budget
- competition
- patents
- technical feasibility
- manufacturing
- validation
- regulation
- economics
- wedge GTM

### Phase 4: Decision

Choose one of three outcomes:

1. Strong go: one thesis clearly wins.
2. Conditional go: one thesis wins but must be framed with visible risks.
3. No go: none are strong enough, and the website must say so clearly.

### Phase 5: Narrative Architecture

Only after Phase 4:

1. Define the website story arc.
2. Map every section to specific evidence.
3. Remove any section that does not improve trust or understanding.

### Phase 6: Build

1. Implement the site in `website/`.
2. Update structure freely if the current implementation is limiting.
3. If `website/screenshot.js` no longer matches the current section IDs, fix it before relying on it.
4. Ensure every important section has an anchor for capture and audit.
5. Ensure the website story stays consistent with the current README exhibit and final launch decision.

### Phase 7: Validate

Run:

```bash
cd website
npm run build
node screenshot.js
```

Rules:

- Never proceed with a broken build.
- If screenshots are missing, fix the capture flow.
- Review desktop and mobile output.
- Compare the site against the claim ledger.
- Remove any claim the evidence does not support.
- Confirm `README.md` still reflects the latest screened set, winner, and killed ideas.

### Phase 8: Brutal Review

Audit the weakest parts first. Typical failure modes:

- the site looks better than the thesis actually is
- the thesis is interesting but the buyer is vague
- the demand story is TAM-heavy and budget-light
- the patent story is absent or naive
- the build plan sounds scientific but not commercial
- the build plan sounds impressive but is not actionable in a lab or prototyping workflow
- the site says how it works but not how to actually make it
- the manufacturing plan is hand-wavy
- the copy overstates certainty
- the design is impressive but not trustworthy
- mobile degrades the information architecture

### Phase 9: Iterate

Only keep changes that improve the total outcome.

If a change weakens rigor, revert it.

If a change improves visuals but lowers truthfulness, revert it.

If new evidence undermines the chosen thesis, pivot immediately.

## Logging Rules

Update `iteration_log.md` every cycle with:

- what was researched
- what changed
- what was disproven
- current best thesis
- current biggest unresolved risk
- current research score
- current website score
- current README exhibit completeness
- what the next iteration will attack

The log should show actual progress, not vanity notes.

## Failure Conditions That Force A Reconsideration

Stop pretending the thesis is strong and re-open the search if any of these happen:

- patent/FTO risk turns red
- no clear buyer budget emerges
- prototype path exceeds realistic seed-stage resources
- current alternatives are already good enough
- core differentiation collapses under competition review
- regulatory burden makes early entry unrealistic
- the website requires unsupported claims to feel compelling

## Termination Conditions

You may stop only when all of the following are true:

1. The research dossier passes its rubric.
2. The website passes its rubric.
3. The selected thesis has a clear buyer, a real pain event, and a plausible budget path.
4. Patent/FTO risk has been investigated seriously and documented honestly.
5. The build plan is concrete enough that a technical founder could act on it.
6. The selected thesis has a detailed incremental build playbook with tools, materials, process flow, and validation steps.
7. The site explains not just why the idea is attractive, but also why it might fail.
8. No major claim on the site lacks support in the claim ledger.

If you cannot meet those conditions, do not stop. Keep iterating or publish a no-go result.

## Final Standard

The final work should feel like this:

- a skeptical technical investor would respect the rigor
- a potential pilot customer would understand why they should care
- a microsystems engineer would believe the build path is serious and specific enough to execute
- a patent attorney would at least see that real diligence was attempted
- the website would be credible enough to share publicly without embarrassment

That is the bar. Do not pass below it.
