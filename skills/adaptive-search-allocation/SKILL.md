---
name: adaptive-search-allocation
description: Allocate investigation and compute across alternative approaches during substantial open-ended research, persistent autonomous runs, or long engineering investigations. Detect narrowing too early, diminishing decision value, and dead-end branches while work is ongoing; report material pivots before consuming more resources. Skip routine implementation with known scope and ordinary required verification.
---

# Adaptive Search Allocation

Treat scarce time, model calls, compute, and human attention as resources to allocate dynamically. Optimize for decision-relevant evidence and a verified deliverable, not the number of completed computations. A persistent run grants time to explore, not permission to expand external effects or work indefinitely.

## Establish a small search contract

Identify the user's objective, the decision or deliverable that makes the work useful, minimum acceptance evidence, constraints, and current authority. Reuse an existing delegation contract; do not ask routine questions again. Distinguish the requested outcome from the initial proposed method. Mark any inferred budget or scope assumptions. Keep commitments and mandatory correctness, safety, reproducibility, and acceptance gates intact.

Reserve meaningful effort for two kinds of work:
- **Exploration:** cheap discriminating probes of genuinely different hypotheses, explanations, methods, or product alternatives, including the possibility that the apparent problem is not the real bottleneck. Wider reversible inquiry is valuable when authorized and cheap, even if most probes yield nothing useful.
- **Exploitation:** complete the most promising authorized branch to the required evidence standard. Preserve the best verified result and enough information to resume unselected branches later.

Do not allocate a fixed universal percentage; use the size, uncertainty, risks, and remaining budget of the actual task. If there is a sensible known path, do not invent competing investigations. If the user chooses a narrow fixed deliverable, keep it fixed; note alternatives rather than implementing beyond scope. Research/discovery may broaden within authorized access, but new product features, data access, paid services, deployments, security changes, and external communications require their own authority.

## Allocate and update during execution

Start with existing evidence. For a consequential uncertainty, choose a small set of materially different alternatives. For each useful probe identify which result could alter the chosen action, what the cheapest discriminating check is, and its approximate cost and risks. Unknown costs stay unknown. Independent reversible probes can run in parallel if authorized and appropriate; avoid competing workers mutating the same files. Do not presume that the likeliest first hypothesis deserves all the effort.

After each meaningful probe or batch, update the branch's status (exploring, promising, necessary validation, parked, disproved, or complete), the new finding, the decision it enables, and the next discriminating test. Use a brief ledger in the current task when helpful; no mandatory new report. Keep negative and inconclusive results. In empirical research separate exploratory findings from confirmatory evidence; do not choose a result after seeing a holdout and claim it was pre-specified.

For long computations, choose observable progress and a sensible checkpoint/upper bound before launch. Where supported use bounded batches or resumable processes so an unexpected result can be acted on without waiting for the entire run. Avoid endless monitoring or automatic retries. An expected long run that remains necessary for acceptance is not a dead end.

## Detect and respond early

Re-evaluate allocation when:
- a new finding shows that the current implementation path is not the product path, or the apparent blocker is really inaccessible data, permissions, a missing dependency, or a human commercial/policy decision;
- two or more materially similar attempts produce no new discriminating evidence (not a mechanical limit for justified independent samples);
- returning to old snapshots, increasing sample counts, or re-running successful suites no longer changes the decision or a mandatory acceptance gate;
- generated work or validation cost grows materially, or evidence contradicts the premise;
- an alternate cheap probe opens a more promising direction, or adequate evidence has already resolved the question.

Ask: What changed? What remains uncertain? Which next observation could actually reverse the recommendation or reduce a consequential risk? Is its marginal value worth the expected cost versus another branch, including stopping?

Continue necessary validation even when it is repetitive; stop only discretionary work whose value no longer justifies it. Carefully distinguish evidence needed to ship a patch from evidence needed to decide whether to build the product. Treat a lack of new output as a progress/transport diagnosis first, not proof of a bad research direction.

When a material branch loses value, checkpoint the useful output, preserve uncommitted work and evidence, and park or stop that branch safely. Continue independent authorized high-value work. Do not kill unrelated jobs or silently change the agreed objective. If a change of objective, deadline, cost, risk, or authority requires the owner, pause the affected action and send a decision request. Otherwise reallocate promptly within scope and send one concise material update during the run:

> **Branch checkpoint:** [what we learned and its evidence]. [What decision is now possible / what is still blocked]. [Which work is parked and why]. [Next higher-value probe, approximate remaining effort, or what needs owner's decision].

Do not notify for routine steps. In hosts where the user cannot receive progress messages, record the checkpoint as soon as possible and surface it in the next available update; this skill is not an out-of-process watchdog.

## Finish

Deliver the verified result, key decisions, important discarded alternatives and reasons, actual limits/uncertainty, and the next useful action if blocked. Distinguish elapsed effort and tool/test counts observed from hypothetical savings. Do not claim a broad research conclusion from a narrow fixture; do not leave a mandatory acceptance criterion unverified to look efficient. Stop when further exploration cannot realistically change the conclusion or the agreed budget/stop condition is reached.

## Worked checks

- **Product-vs-legacy:** A current customer handoff differs from an old sandbox path. A reproduced old defect remains useful but does not justify a new product wrapper. Run the necessary targeted regression for the defect, park unrelated historical reconstructions after establishing lineage, and examine the current handoff and missing provider evidence. If provider access or agreement is the blocker, don't fabricate it with more offline mocks.
- **Integrity audit:** Concurrent writes fail on the real target engine but pass after a patch. Continue required race, persistence, migration-compatibility, and acceptance checks. If a different semantic counterexample emerges, preserve it for an explicitly authorized follow-up rather than indefinitely rerunning every successful suite or changing goldens.
- **Exploratory research:** Several inexpensive independent approaches are authorized. Try them, retain failures, select the one with meaningful evidence, and use a fresh confirmation set rather than fitting the visible benchmark. Do not stop merely because the first acceptable-looking result appeared.
