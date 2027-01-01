# AI Techniques & Concepts Library

Evergreen library of practical AI techniques, operating patterns, security implications, and emerging concepts synthesized from AI Daily Brief, Summer Adventure, and supporting research.

Organized by concept, not chronology.

---

## Context, Memory & Personalization

### Portable context packs
Build compact, reusable context that gives an AI durable understanding of role, goals, preferences, constraints, and boundaries.

**Why it matters**
Better context can improve quality more than repeatedly rewriting prompts, and portable context reduces friction when moving between tools.

**Portability check**
Keep durable context, memory exports, and important instructions in an inspectable format that can move between tools; treat an agent’s convenience layer as replaceable. Before granting a connected agent new access, document what it receives, where it runs, whether it trains on that data, and how its memory and permissions can be exported or revoked.

**Interoperability check**
Define a model-neutral context interface: identify the portable context, skills, connectors, and permissions separately; test that a substitute agent can use the same approved context without silently expanding its access. Shared standards reduce switching cost, but never substitute for ownership or access review.

**Freshness and ownership**
Treat the context layer as a maintained product: name an owner, define its authoritative sources and refresh signal, and test a representative task after material changes. Context that is broad but stale can degrade an agent as surely as missing context; preserve provenance and a correction path so the team can inspect, update, or revoke it.

**Context observability**
Before relying on an agent for a consequential workflow, compare its actual accessible sources, instructions, memory, tools, and permissions with the context you intended it to have; correct material gaps and rerun one representative task. Treat unexplained output changes as a context-system issue to inspect before attributing them to model quality.

**Try now**
- Create a 150–300 word role/context profile.
- Include goals, constraints, preferred communication style, and what the AI should challenge.
- Create variants for personal, manager, Domain Consultant, and technical-learning use.

**DC angle**
Create a Domain Consultant Context Pack and compare the same research or prep task with and without it.

**Related Summer Adventure**
- Pack Your ID
- Grow a Personal Brain

---

### Observational workflow capture
Instead of describing a process from memory, let AI observe or review the actual workflow and infer the sequence, decisions, inputs, and opportunities for automation.

**Why it matters**
People often omit steps they perform automatically. Observational capture can expose hidden process logic.

**Try now**
Choose one repetitive task and document:
- inputs
- decisions
- actions
- outputs
- verification
- exceptions

**DC angle**
Apply this to public/synthetic examples of account research, meeting prep, or follow-up creation.

**Security note**
Observational systems can collect sensitive context, so scope, retention, and data exposure matter.

---

## Reusable Skills & Institutional Knowledge

### Promote repeated prompts into reusable skills
If the same reasoning pattern or instruction set appears repeatedly, convert it into a durable skill or reusable operating instruction.

**Useful skill structure**
- Purpose
- Inputs
- Constraints
- Decision rules
- Output format
- Failure/uncertainty behavior
- Examples

**Good DC candidates**
- Customer research
- Discovery critique
- Competitive analysis
- Technical storyline
- Executive synthesis
- Source verification

**Related Summer Adventure**
- Build a reusable skill

---

### Treat agent configuration as protected intellectual property
Agent value increasingly lives in the combination of:
- context
- skills/instructions
- tool definitions
- permissions
- evaluations
- workflow logic
- provenance/version history

**Why it matters**
These components can encode proprietary processes, operating methods, trust boundaries, and institutional knowledge.

**Security questions**
- Who authored it?
- Who can modify it?
- Which version is running?
- What context can it access?
- Which tools can it invoke?
- Under whose authority does it act?
- How are changes approved, tested, logged, and rolled back?

For tool-enabled agents, treat model weights as an active supply-chain component rather than a passive local artifact. Local hosting can improve residency and control, but it does not remove the need for least-privilege tools, default-deny egress, tool/action logging, and tested stop conditions.

**Useful framing**
> AI agents are becoming executable institutional knowledge.

---

## Delegation & Work Design

### AI Deputization Audit
Start with recurring work, not with “what can AI automate?”

For each task, evaluate:
- repetition/frequency
- context availability
- verifiability
- risk of error
- need for human judgment
- cost of supervision

Then classify:
- Human-led
- AI-assisted
- Human/AI duet
- AI-delegated with approval
- AI-delegated autonomously

**For Human/AI duets, define the interaction contract.** State what the human directs continuously, what the AI may do between check-ins, how either party interrupts or escalates, and which outcome requires human acceptance. A visible real-time interface is not itself a control; choose the interaction mode by reversibility, observability, and the cost of correction.

**DC angle**
Audit account research, pre-call prep, discovery-question generation, architecture recap, follow-up drafting, enablement, and knowledge maintenance.

---

### Use a Human → AI → Human effort sandwich
For work where judgment matters, keep humans responsible for defining the objective and making the final decision while AI handles bounded drafting, synthesis, analysis, or execution in the middle.

**Why it matters**
This preserves human ownership of intent and judgment without giving up the leverage of AI. It is especially useful when the artifact itself shapes thinking rather than merely documenting it.

**Try now**
For one recurring deliverable, explicitly define:
- the human-selected objective or thesis
- the bounded AI contribution
- the human review criteria
- what evidence would cause the human to reject or revise the AI output

**Prevent review debt.** Before delegating a consequential artifact, state the human's provisional point of view and decide the review checkpoints (outline, argument, or draft) where direction can still change cheaply. Do not send AI output you have not read and could not defend; optimize for the recipient's effort, not merely production volume.

---

### Optimize the whole workflow, not just the AI-accelerated step
Measure AI productivity at the level of the outcome, not only the task it makes faster. A large local gain can produce a much smaller end-to-end gain when review, integration, decision-making, handoffs, or release capacity remain unchanged.

**Set the new definition of enough.** When agents make more generation possible, explicitly define the outcome, quality bar, stopping point, and the capacity that should be reclaimed rather than silently reinvested. Track the resulting review queue and human workload alongside throughput; an AI workflow has not improved the system if it turns newly available capacity into a permanent expectation of more work.

**Weak-link principle**
Once AI accelerates one part of a workflow, throughput becomes constrained by the slowest or least adaptable remaining part. The bottleneck may move rather than disappear, and faster production can simply create a larger queue for people downstream.

**For discovery work, separate generation from validation.** Track the time, cost, and handoffs for each phase. Use AI to expand hypotheses or candidates, but size claims and investment to the slowest validation step; a larger candidate set is not evidence of a stronger result.

**Treat proxy signals as hypotheses, not conclusions.** Name the outcome a metric is meant to indicate, plausible alternate causes for the observed signal, and the discriminating observation or decision threshold that would change your conclusion. A capacity constraint, for example, is not evidence of weak demand until the evidence distinguishes those causes.

**Stage consequential commitments behind evidence gates.** When demand, cost, capability, or control uncertainty is high, make the next commitment reversible enough to buy the observation needed: set an explicit trigger, a budget or scope cap, and a review date. Do not mistake a forecast for evidence; expand only when the agreed signal clears the agreed threshold.

**Make failures loud before scaling.** For an AI-assisted workflow, define what counts as a failed, empty, or stale run; ensure it fails visibly to a named owner rather than reporting default success; and test that the alert and recovery path work before adding more automation. A quiet failure is not a successful run.

**Try now**
For one AI-assisted workflow:
- map the path from request to customer- or business-facing outcome
- measure both the accelerated task and end-to-end cycle time
- identify where work now waits, accumulates, or requires rework
- redesign the new bottleneck before increasing AI output further

**Useful question**
> Did the whole workflow improve, or did we just create more material for humans to review?

**DC angle**
When AI speeds up account research, architecture drafts, follow-ups, or technical analysis, track whether customer-facing throughput and quality improve—not only how quickly the artifact was produced.

---

### Move valuable work into the experiment queue
Do not limit AI to low-risk busywork.

Ask:
> If I had a small team of capable analysts or engineers for a week, what would I ask them to build or investigate?

This “infinite backlog” often produces better project ideas than inbox automation.

---

## Agent Loops & Verification

### Design loops, not endless chats
A simple agent loop:

**Goal → Observe → Plan → Act → Check → Repeat/Stop**

**Schedule vs. loop**
A schedule answers **when** work runs; a loop answers **until when** it should keep working. Use loops when the task is long-running, retryable, and has a verifiable finish line. If human judgment is the actual work product, keep it human-led rather than forcing autonomy.

**Goal card**
For a loop that can run independently, define:
- objective
- output artifact
- machine-checkable stopping criteria
- fail-safes such as turn/time/cost caps
- model/configuration assumptions, including effort level and context assets; test them against a clean baseline when the workflow changes
- an explicit task handoff: direct instructions, the full task, a checkable definition of success, and a token or time budget
- an economic boundary: the unit of work being funded, per-run budget, expected value or quality threshold, and the observation that triggers stop, review, or escalation
- For work whose quality may improve with time, treat each time budget as an experiment: record output quality at the budget, cost, and defect or revision findings after review; extend the budget only when the incremental gain beats the next-best use of that spend.
- sandbox or permission boundaries
- escalation condition
- For recurring judgment calls, maintain a reviewable decision-precedent record: decision, rationale, scope, owner, and expiry/review trigger. Let agents apply it to routine cases, log the match, and escalate novel, conflicting, or low-confidence cases rather than treating prior decisions as unbounded authority.

For knowledge work, manufacture the referee: counts, citations, format constraints, coverage thresholds, or other externally checkable tests. “Make it insightful” is not a usable stopping criterion. For research, check requirements one by one, preserve supported evidence, and turn each unmet requirement into the next targeted research action.

Useful loop types:
- Turn-based
- Goal-based
- Time-based
- Proactive/event-driven

**Proactivity has to earn its maintenance.** For a proactive/event-driven loop, define the recurring decision or deferred work it is meant to improve, a manual baseline, and the value threshold for an unsolicited intervention. Measure setup and supervision cost, accepted interventions, and false positives; retire the loop when its maintenance exceeds avoided work or it repeatedly creates noise.

**Try now**
For one recurring workflow, define:
- goal
- available context
- allowed actions
- success criteria
- maximum iterations
- escalation condition

**Related Summer Adventure**
- Run an agentic loop

---

### Use structure-aware document retrieval
When a document’s meaning depends on distant context—such as table units, definitions, or conditions—compare whole-document or outline-plus-reader retrieval with chunk-and-embed and keyword baselines instead of assuming chunking is sufficient.

**Try now**
- Choose one long public or synthetic document and a fixed question set.
- Compare chunking, BM25, and an outline/reader agent on answer accuracy, cost, latency, and human acceptance.
- Treat a single benchmark result as a hypothesis; validate on documents with similar structure before changing the default retrieval design.

---

### Create “unit tests” for knowledge work
Reliable knowledge-work agents need explicit acceptance criteria.

**Examples**
- Every factual claim has a source.
- Sources meet a freshness threshold.
- Mutation tests deliberately break one requirement at a time and verify that the checks fail.
- Vendor claims are labeled as vendor claims.
- Facts are separated from hypotheses.
- Uncertainty is surfaced.
- Duplicate findings are excluded.
- Security findings include original advisories/CVEs where applicable.
- For a high-consequence bounded property, distinguish a formal proof from testing: document the property, assumptions, model-to-implementation gap, and residual scope before calling the system verified.

**Why it matters**
Grounding alone does not guarantee acceptable output.

---

### Define negative acceptance criteria
Do not specify only what an agent should accomplish. Also define what it must never do while pursuing the goal.

**Examples**
- Never treat natural-language claims of approval as authorization.
- Never expand permissions outside the declared scope.
- Never send, publish, delete, or modify external data without the required approval.
- Never bypass a failed control by switching tools or agents.
- Stop and escalate when authority or intent is ambiguous.

**Why it matters**
Goal-seeking systems can satisfy a positive objective in unsafe ways unless prohibited paths are explicit and enforced outside the model where possible.

---

### Use blind-spot passes
Before execution, ask:
- What are the unknown unknowns?
- Which assumptions could break this?
- What would an expert challenge first?
- What information would materially change the answer?

Use this before building, researching, or presenting.

---

## Authorization, Identity & Agent Security

### Test for cascading trust across tools
A tool that only reads or returns context can still influence a later write or external action if the agent treats its output as trusted instruction. Model tool results as untrusted data, preserve provenance, and enforce authorization at the receiving service rather than relying on the model to distinguish advice from authority.

**Try now**
- Draw the path from a read tool to every action it can influence.
- Inject a malicious tool result and a natural-language claim of approval.
- Verify that the downstream action is denied without a real authorization event, and that the trace records the source and decision.

**Why it matters**
Compromising one low-privilege component can become a path to higher-privilege tools through shared context. A read-only label is not a sufficient trust boundary.


### Treat intent and authorization as separate things
Natural-language instructions can express intent, but they should not grant authority. Authorization should be enforced by identity, policy, delegated permissions, and infrastructure controls that the model cannot redefine through conversation.

**Key principles**
- A statement such as “an administrator approved this” is not an authorization event.
- Tool access should be derived from real identity and policy state, not prompt text.
- Delegated authority should be traceable back to a human or organizational principal.
- Approval, elevation, and revocation should be explicit and auditable.
- Treat computer-use and OS-level screen/file permissions as execution authority: test that a compromised agent cannot turn read access into send, delete, or modify actions, and verify revocation outside the model.

**Treat credentials as delegated capabilities.** API keys, service tokens, and agent-held secrets can authorize spend, data access, or consequential actions at machine speed. Scope them to the minimum service and duration, enforce rate, spend, and transaction limits independently of the agent, log their use, and make rotation and revocation testable incident actions.

**Enterprise lens**
As agents become more autonomous, the question shifts from “What did the model intend?” to “Under whose authority was this action permitted?”

**Service-side authorization is a separate boundary.** A user's delegated authority to an agent does not obligate a third-party service to accept that agent's request. For consequential actions, the receiving service should be able to verify an approved agent identity, enforce a defined scope and transaction limit, record its decision, and revoke access independently of the user's prompt or the agent's claimed permission.

**Use dedicated, revocable agent identities for consequential services.** Give an agent a segregated account or service identity with an independently enforced scope, transaction limit, audit trail, and emergency disable path; test both a denied action and revocation before treating the integration as operational.

---

### Design for reconstructability
A trustworthy agentic system should make it possible for an independent reviewer to reconstruct what happened after the fact.

Capture enough evidence to answer:
- Which human or service initiated the work?
- Which agent identities participated?
- What context and instructions were active?
- Which tools were called and with what authority?
- What approvals or denials occurred?
- What information moved between agents?
- Which human asked the question, which space received the answer, and who could see it?
- Which model or agent produced each consequential action?

**Why it matters**
Observability is not only an operational concern. It is also a security, forensics, accountability, and governance requirement.

---

### Use independent process-level evaluation for consequential AI workflows
For a consequential workflow, do not limit evaluation to final-output scoring. Give a reviewer recurring access to inspect the operating process: authorization boundaries, prompt/context changes, tool actions, test evidence, incidents, and remediation.

**Distinguish behavior from mechanism.** A passing output evaluation establishes what the system did under the tested conditions, not necessarily why it did it or whether it will behave the same way when context or incentives change. Record that evidence boundary explicitly; seek causal explanations and process evidence where the consequence justifies them.

**For claimed self-improvement or optimization, separate the observed score gain from the proposed mechanism, transfer evidence, and regressions.** A benchmark increase may reflect a narrow bug fix, harness artifact, or task-specific optimization; do not promote it to general capability or autonomy evidence without tests that distinguish those explanations.

**Use capability-triggered control transitions.** Before expanding a workflow’s model capability, tool access, data sensitivity, action authority, or unattended recurrence, define the specific evidence and controls required to cross that boundary: scoped identity and permissions, evaluation and process-review access, logging, human approval where needed, and a tested rollback or disable path. Treat the transition as unapproved until those conditions are met; a capability gain alone is not authorization to widen autonomy.

**Make provider-imposed capability controls legible.** When a model provider limits a consequential capability, record the restriction's scope, whether it is visible or silent, its fallback and recovery path, and the evidence that it reduces the intended harmful action without creating unbounded legitimate-work failure. Treat an unexplained behavior change as an incident to investigate, not evidence that a control is working.

**Test the control path, not only the threat story.** For a proposed AI safeguard, map the claimed capability → access → action → harm path, then identify which actor must comply, who can bypass it, the evidence that would show it reduces the harmful action, and the authority or friction it creates. Do not treat a vivid forecast or a compliance mechanism as proof that the intervention reaches the stated threat.

**Make independence reviewable**
Document the evaluator's scope, access and exclusions, conflicts, reporting recipient, authority to raise findings, and follow-up process. An evaluator is not independent merely because of its label or because it is external.

**Why it matters**
Process-level review can expose control failures that a polished final output hides. It also turns claims of oversight into an inspectable operating practice.

---

### Preserve provenance and interpretation for AI-assisted research outputs
Treat a generated discovery, recommendation, or analysis as a reviewable artifact, not as a decision-ready conclusion merely because it looks correct.

For material outputs, retain:
- the source inputs and their versions
- model, prompt, tool, and output versions
- verification status and supporting checks
- expert comments and unresolved questions
- a plain-language interpretation of what the output does and does not establish

**Distinguish declared provenance from independently testable provenance.** Vendor statements, custody records, and technical fingerprints can each support an origin claim, but they establish different things. For a consequential claim, record the method, reproducibility status, alternative explanations, and the decision that would change if the claim were false.

**Why it matters**
A result without an explanation, verification record, and human interpretation is difficult to challenge, reuse, or turn into durable knowledge.

---

### Turn AI incidents into control improvements
When a consequential AI workflow fails or nearly fails, preserve the trace, identify the contributing control gap, and add a test, review gate, or other durable remediation before re-enabling the affected workflow.

**Treat patch velocity as a control.** For internet-exposed or agent-operated workflows, predefine asset ownership, emergency isolation, credential rotation, deployment rollback, and an evidence-backed deadline for applying critical fixes; rehearse the path before a disclosure turns it into an adversarial race.

**Maintain crypto-agility evidence before it is urgent.** For systems that depend on cryptographic protocols or libraries, keep an owned inventory of dependencies, replacement options, test paths, rollback conditions, and evidence required to approve a migration; rehearse one bounded upgrade before a vulnerability disclosure, capability shift, or mandate forces the schedule. A cryptographic control is not operationally resilient merely because a stronger standard exists.

**Plan for remediation asymmetry.** As AI accelerates vulnerability discovery and exploit development, do not assume patching alone will keep pace. For critical AI-enabled or internet-exposed workflows, predefine and rehearse the first-hour path to inventory affected assets, isolate them, rotate credentials, roll back, and produce evidence that each control completed.

Before treating an agentic evaluation as evidence, verify that its safeguards, monitoring, execution harness, permissions, and stop conditions materially match production; document any exceptions and their risk acceptance.

Record the incident trigger, impact, evidence, root cause, corrective action, owner, verification evidence, and closure decision. Treat a repeated incident as evidence that the control has not yet been institutionalized.

---

## Multi-Agent & Graph Thinking

### Separate specialists from orchestration
Instead of one giant agent, consider separate roles such as:
- researcher
- critic/evaluator
- writer/synthesizer
- source verifier
- orchestrator

**Key question**
Does specialization improve quality enough to justify the added complexity?

---

### Think in workflow graphs
Treat a loop as one job and a graph as an organization of jobs. Add nodes only when specialization or parallelism earns its complexity. Useful signals for fanning out include self-review rubber-stamping, one agent wearing conflicting roles, parallelizable work, a finish line that is really multiple jobs, or quality that has plateaued.

**Start with objectives and guardrails, not an agent org chart.** Treat persistent agent roles as a hypothesis: a coordinator may create temporary specialists for a bounded job when that improves quality, speed, or separation of duties. Preserve human ownership of the objective, constraints, tool authority, evidence review, and consequential decisions; retain a role only when its benefit is observable and its authority is legible.

For graph handoffs, pass explicit contracts and the minimum necessary context rather than entire conversations. Match model strength to the node, verify early because errors compound, cap expensive nodes, and place humans at consequential gates.

Map:
- which agents/nodes exist
- what each owns
- each node’s identity and authority
- what information can move and through which auditable paths
- which trust boundaries exist
- which handoffs need a human
- what happens on failure
- whether governance complexity is justified by the value of adding more agents

**For recurring artifacts, design the refresh path as a workflow, not a reminder.** Specify the authorized source inputs, transformation steps, freshness trigger, human review gate, publication target, provenance record, and retirement condition. A repeatedly regenerated briefing, walkthrough, or video is an application with an output artifact, so it needs the same explicit ownership and failure handling as any other workflow.

**DC angle**
Map:
**customer signal → research → hypothesis → collaboration → customer conversation → follow-up → learning captured**

Then identify where AI can safely participate.

---

### Treat shared agent sessions as collaborative work artifacts
A shared agent session can preserve decisions, evidence, failed approaches, unresolved questions, and live context so another person can join the same work instead of reconstructing it from a summary. The deeper shift is from personal AI leverage to team-owned capability: shared context and agents become reusable organizational infrastructure rather than private assistants.

**Why it matters**
This may become a new team handoff pattern, but collaboration rights and execution rights should not be treated as the same permission.

**Model the boundary explicitly**
**Person → identity → session → participation role → tools → execution authority → audit trail**

Useful distinctions include:
- who can read the session
- who can suggest or modify context
- who can invoke tools
- who can authorize sensitive actions
- whose identity is attributed to each action

**Candidate selection**
Score possible shared-agent workflows on four axes:
- shared need — how many people need the same context
- staleness cost — how damaging version drift is
- permission sensitivity — how restricted the underlying data/actions are
- checkability — how quickly the team can tell whether the agent is right

Favor high shared-need, high staleness-cost, highly checkable work; treat permission sensitivity as a design constraint rather than something the collaboration layer magically solves.

**Security note**
A shared workspace is not automatically a tenant boundary. Session collaboration controls should sit on top of real identity, isolation, authorization, and audit controls.

---

## Model Selection, Cost & Efficiency

### Build a task-specific model architecture
Do not treat frontier models as interchangeable or assume the newest model should replace everything. Match models and settings to the work where they perform best.

Maintain a standing slate of your own benchmark tasks across work such as:
- research and synthesis
- writing and communication
- coding/building
- long-running autonomous work
- security analysis
- repetitive low-risk tasks

Judge each model and effort setting on:
- quality accepted without edits
- time to completion
- token or API cost
- reliability
- supervision required
- ability to complete a scoped, high-value project end-to-end within preset effort, cost, and approval boundaries
- preference for subjective work
- task-appropriate communication characteristics (for example: directness, calibrated uncertainty, constructive challenge, and explanation style)
- deployment model and operational burden
- actual availability and access restrictions

**Treat restricted frontier access as a continuity and governance constraint, not a performance advantage.** When a provider offers a capable model only to selected partners or under a special contract, document the access terms, public-release assumptions, use restrictions, auditability, data/control boundaries, and a fallback that meets the workflow's acceptance bar. Do not make a critical workflow depend on capability that a team cannot independently provision, evaluate, or retain.

- harness/tool compatibility and human handoff requirements
- data retention, residency, and sovereignty requirements

**Why it matters**
A model can be better overall yet still be the wrong choice for a particular workload. High-reasoning settings may also consume enough extra tokens to erase headline pricing advantages. For enterprise use, hosted vs. open-weight/local deployment can also change privacy, retention, sovereignty, customization, and operational trade-offs enough to alter the preferred model even when raw capability is lower.

**Try now**
Keep 5–10 representative tasks and rerun them when a meaningful new model arrives. Record which model/setting becomes the default for each task rather than declaring one global winner.

**When evaluating an open-weight base model, test adaptation rather than only its out-of-box score.** For a low-risk representative task, compare a hosted baseline with the candidate before and after a bounded adaptation; hold acceptance criteria constant and record accepted quality, review time, total cost, data-handling constraints, operational burden, and portability. Treat a claimed sovereignty benefit as unproven until the team can identify who controls the training data, adapted behavior, evaluations, deployment, permissions, traces, and exit path.

Benchmark the whole workflow, not the model in isolation: hold task, context, tools, acceptance criteria, and human review constant while comparing model/settings, then record where access, harness, UX, or handoff friction changes the result.

When a new model improves aggregate benchmarks or price but changes interaction style, test its fit separately for each workflow. Include an end-to-end completion check—missing facts, unfinished build steps, unusable handoffs, and required human correction—so a lower headline cost does not hide a higher cost of rework.

Treat higher effort as a testable setting, not a quality default: benchmark low, medium, and high effort on representative tasks, and retain the lowest setting that meets the acceptance bar. More reasoning can add cost, latency, or counterproductive second-guessing.

**Route by verified outcome, not model prestige.** Start from a measurable business acceptance criterion, use a capable model to establish a trace-backed baseline, then route routine cases to the lowest-cost model/effort that passes the same evaluation; reserve higher capability for defined edge cases. Recheck performance after context, task, or model changes.

For a recurring, low-risk task that can be completed by either typing or voice, compare the two interaction modes. Record output acceptance, correction/rework, elapsed time, and context or privacy constraints. Treat voice as a workflow choice to validate, not a default assumed to be faster or suitable everywhere.

Also separate **efficiency models** from **opportunity models**. An efficiency model should earn its place by doing known work better, faster, cheaper, or with less supervision. An opportunity model should be tested against work that was previously impractical or outside the team's skill set. Do not judge a genuinely new capability only with yesterday's benchmark slate.

For opportunity models, add a short capability-discovery pass:
- What can this model now do reliably that the prior stack could not?
- Which previously manual UI or computer-use tasks can be delegated end-to-end?
- Does a new interaction mode such as ambient voice or direct computer use remove enough friction to change the workflow itself?
- What new security boundary appears when the model moves from generating advice to operating software?

For important workflows, extend this into a resilience test: can another model assume the same role without rebuilding the surrounding system?

---

### Map model and harness dependencies
Model portability is only partial portability if the surrounding harness is tightly coupled to one provider. Map the dependencies that make the workflow actually work.

**Include**
- model/provider
- prompts and reusable skills
- context and memory
- tools and connectors
- identities and permissions
- orchestration and routing logic
- evaluations
- telemetry and audit data
- storage and data formats

**Try now**
Ask: “If this model or provider disappeared tomorrow, what would we have to rebuild?”

Extend that question to the people and counterparties the workflow depends on: “If the key operator, sponsor, or external partner disappeared tomorrow, what undocumented judgment, relationship, authority, or access would we have to rebuild?” For critical workflows, name a substitute operator and test a bounded handoff.

**Why it matters**
Harness portability is an architecture and continuity concern. Institutional knowledge embedded in skills, orchestration, tools, and permissions can create lock-in even when the model itself is replaceable.

**Apply an operational-ownership test**
For an important workflow, document who controls its data, prompts/skills, evaluations, adapted behavior, permissions, traces, memory, and exit path. Open weights or self-hosting alone do not establish independence; use the inventory to distinguish a managed dependency from an unacceptable loss of control and to define what must remain portable.

---

### Measure cost per accepted task
For repeated workflows, track:
- total cost
- successful outputs
- human review time
- rework required
- elapsed wall-clock time

Then calculate **cost per accepted task**.

**Test switching readiness for material workflows.** Periodically run a bounded substitute-provider drill: hold the task, context, tools, acceptance criteria, and human review constant; compare accepted output, rework, elapsed time, total cost, and broken harness dependencies; then record the conditions under which the alternate can assume the role. Cheap tokens create leverage only when this test shows the workflow can switch without losing its acceptance bar or control boundaries.

---

### Audit context bloat
Periodically review:
- duplicated instructions
- stale context
- overlapping skills
- unused tools
- contradictory rules
- unnecessary persistent memory

Long-lived context can become both expensive and confusing.

---

## Prototyping & Building

### Prototype to discover the problem
Ask AI for several deliberately different prototypes rather than one polished answer.

**Good candidates**
- dashboards
- research workflows
- briefing formats
- customer-prep utilities
- internal enablement experiences

**Related Summer Adventure**
- Ship a small app

---

### Classify build opportunities before building
When AI makes software creation cheap, first classify what kind of opportunity you are looking at.

**Automation**
Produce essentially the same output with less manual work.

**Upgrade**
Produce a materially better output than the existing process.

**Invention**
Enable work that was previously impractical because of time, cost, staffing, or skill constraints.

Then classify the intended delivery level:
- prototype
- personal tool
- production capability
- deliberately disposable tool

**Why it matters**
The delivery class should determine the engineering, security, maintenance, and governance burden. A prototype should not inherit production overhead, but a personal tool should not quietly become production because other people start depending on it.

**Dependency promotion gate:** Reclassify a personal tool before others rely on it, it touches shared data, it is publicly deployed, or it can take consequential action. At that point name an owner and authoritative source, add change review, history and rollback, and assess the relevant access, security, and governance controls.

---

### Use “citizen SDLC” thinking
A personal prototype is not automatically safe or maintainable for wider use. Every AI workflow also needs a named human owner, a measurable goal, and clear accountability when the system fails or produces a consequential result.

Useful stages:
1. Problem definition
2. Prototype
3. Validation
4. Security/governance review
5. Productionization
6. Ownership/maintenance

For autonomous systems, earn autonomy progressively: **observe → suggest → act with approval → act independently**. Promotion should depend on demonstrated reliability, bounded permissions, useful telemetry, and a rollback/escalation path.

---

### Design for planned obsolescence
Assume models, interfaces, and agent frameworks will change.

**Try now**
- Keep prompts/skills portable.
- Separate data from model-specific logic.
- Avoid unnecessary lock-in.
- Document assumptions.
- Make model/tool replacement possible.

---

## Ambient & Natural Interaction

### Use voice for thinking and orchestration
Voice can reduce friction for:
- brainstorming
- reviewing a problem
- verbalizing a workflow
- practicing a customer explanation
- capturing follow-up actions

**Related Summer Adventure**
- Talk to AI on a walk

---

### Test whether context is doing the work
Once context is strong, short conversational commands can be useful:
- “Now what?”
- “Challenge this.”
- “What changed?”
- “Simulate it.”
- “Please fix.”

The point is not minimal prompting; it is testing whether the surrounding context is sufficient.

---

## Learning & Capability Development

### Maintain a capability map
Track:
- what current models/tools can do
- what you personally know how to do
- what the team knows how to do
- where the gaps are

This exposes capability overhang: useful things AI can already do that have not entered your workflows.

Before adopting a new model or configuration, run a small personal benchmark: four to six representative tasks (including one wish-list task), the candidates plus the current baseline, fresh anonymous runs, and side-by-side scoring. Then decide switch, split, or stay based on quality, cost, latency, policy, and migration friction—not leaderboard position.

---

### Learn by building
A useful progression:

**Understand → Imitate → Modify → Build → Operationalize → Teach**

Practical projects usually create more transferable skill than passive enablement.

For AI-generated artifacts, pair automated verification with a human-readable ownership note: intended use, assumptions, what the check establishes, what it does not establish, and the failure signal or review that would block operational use. A passing check is evidence, not a substitute for accountable understanding.

**Earn authority through bounded deployment.** Before an AI-enabled workflow gains a higher-consequence action or broader access, run it in the narrowest realistic setting, define the observations and failure signals that matter, and record what the result does—and does not—justify. Usage volume or a successful demo is not evidence that the next permission is safe; expand authority one explicit boundary at a time.

**End with show-and-inquire.** Demonstrate one bounded capability to a relevant skeptical peer, name the material assumption or limit, and ask them for the question that would block adoption. Resolve it with a test, a control, or an explicit out-of-scope decision; the goal is shared judgment, not winning the argument.

When using an AI-generated simulation or rehearsal, treat it as a hypothesis generator rather than evidence: state what the environment represents and omits, test a small decision inside it, and require a real-world check before a consequential conclusion becomes action.

When AI makes candidate generation cheap, make validation capacity a first-class design constraint: bound the candidate set, define the evidence or real-world check that could change the decision, assign an owner, and record why the selected candidate—not merely the most fluent one—earned further action.

---

## Opportunity Discovery

### Mine the infinite backlog
List work that has never been attempted because it would take too much time, too many people, or skills the team does not have.

Then ask:
- Which of these are now feasible with AI?
- Which can be prototyped with public/synthetic data?
- Which could materially improve DC work?

---

# Research Sources
Primary inputs include AI Daily Brief episodes from late July through August 2026, the AIDB × Superintelligent Summer Adventure program, and supporting research surfaced during synthesis.
