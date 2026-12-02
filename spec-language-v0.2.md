# Spec Language v0.2 (draft)

**Status:** draft v0.2 in progress, for testing against real components before any public release
**v0.2 changes:** platform contract extraction (§13a); gap analysis between a component and a platform contract (§13b); `strength` and `stage` on platform constraints; open question on contract versioning (§15).
**v0.1 changes:** lineage (§9a); human control and review (§14); every constraint carries a plain-language statement (§6).
**Author:** David (Adriel Service)
**Lineage:** CVR framework (Constraint → Violation → Resolution) and the DDA schema

---

## 1. Purpose

A declarative, checkable language for describing what a software component *is* and what must *hold*, so that:

- LLMs can **generate** implementations from it (spec → code), and
- LLMs can **extract** it from existing components (code → spec), and
- machines can **check** both directions without humans reading code.

If AI is the compiler, this is the source language. Constraints are its type system.

## 2. Design principles

1. **Declarative, not prescriptive.** Say what exists and what must hold. Never say how. (HTML/CSS, SQL.)
2. **Checkable by construction.** Every layer maps to a decidable logic with an existing checker. Anything that cannot be checked is explicitly marked as judgement.
3. **Layered.** Structure, behaviour, rules, time, judgement. Each layer has its own logic.
4. **Hierarchical.** Enterprise → domain → module. Lower scopes inherit and may tighten, never loosen, higher-scope rules (the cascade).
5. **Evidence-tagged.** Every element states how it is known. Extraction never guesses silently.
6. **Composable.** Modules link through declared synchronizations and shared types, not through code.

## 3. File layout

```
specs/
  enterprise.spec.yaml          # global types and rules (scope: enterprise)
  billing/
    domain.spec.yaml            # domain types and rules (scope: domain)
    subscription.spec.yaml      # module spec (scope: module)
    invoice.spec.yaml
  sync/
    billing-notifications.sync.yaml   # cross-module synchronizations
  platforms/
    <platform>/platform.contract.yaml # what a platform requires of its consumers (§13a)
```

Each spec file has a header:

```yaml
spec: subscription
version: 0.1.0
scope: module            # enterprise | domain | module | platform
domain: billing
extends: [enterprise, billing/domain]
owner: billing-team
```

## 4. Layer 1 — Structure

**Logic:** typed schemas / description logic. **Checker:** schema validation, reference resolution.

```yaml
types:
  Money:      { kind: record, fields: { amount: decimal, currency: Currency } }
  Currency:   { kind: enum, values: [CAD, USD, EUR] }
  PlanTier:   { kind: enum, values: [basic, pro] }

objects:
  Customer:
    fields: { id: id, email: email, status: { enum: [active, closed] } }
  Subscription:
    fields: { id: id, tier: PlanTier, price: Money, status: { enum: [trial, active, cancelled] }, renews_on: date }

actors:
  CustomerUser:  { represents: Customer }
  BillingAdmin:  { role: internal }

relations:
  owns:   { from: Customer, to: Subscription, cardinality: one-to-many }
```

## 5. Layer 2 — Behaviour

**Logic:** state machines with pre/post-conditions (after Daniel Jackson's *concepts*). **Checker:** model checking of reachable states.

A **concept** is an independent unit of behaviour: its own state, actions and purpose.

```yaml
concepts:
  SubscriptionLifecycle:
    purpose: Let a customer pay for ongoing access and stop paying when they choose.
    state: Subscription.status
    actions:
      start_trial:
        by: CustomerUser
        pre:  "no Subscription s owned by actor.customer where s.status in [trial, active]"
        post: "new Subscription s with s.status = trial"
      activate:
        by: system
        pre:  "s.status = trial and payment_succeeded(s)"
        post: "s.status = active"
      cancel:
        by: [CustomerUser, BillingAdmin]
        pre:  "s.status in [trial, active]"
        post: "s.status = cancelled"
    operational_principle: >
      After a customer starts a trial and payment succeeds, the subscription is active
      until they cancel; after cancelling, they are not charged again.
```

**Synchronizations** connect concepts across modules (the silo-breaker):

```yaml
sync: billing-notifications
when:  SubscriptionLifecycle.cancel
then:  Notifications.send(template: cancellation_confirmed, to: s.owner)
```

## 6. Layer 3 — Rules (constraint types)

**Logic:** Datalog with arithmetic (SMT-checkable). **Checker:** Datalog engine / SMT solver for consistency; runtime evaluation for violations.

Every constraint has a **type**, which defines its violation signature.

| Type | Violated by |
|---|---|
| `invariant` | a state |
| `permission` | the wrong actor performing an action |
| `limit` | crossing a threshold |
| `contract` | a malformed input or output |
| `boundary` | data crossing a scope |

```yaml
constraints:
  - id: SUB-INV-1
    type: invariant
    statement: "A customer has at most one active subscription."
    rule: "count(s owned by c where s.status = active) <= 1"
    severity: critical
    owner: billing-team

  - id: SUB-PERM-1
    type: permission
    rule: "action = refund implies actor is BillingAdmin"

  - id: SUB-LIM-1
    type: limit
    rule: "refunds(c, last 30 days) <= 2"

  - id: SUB-CON-1
    type: contract
    rule: "every Money value has a currency"

  - id: ENT-BND-1
    type: boundary
    scope: enterprise
    rule: "Customer.email never appears in events outside domain billing"
```

**Statement rule:** every constraint carries a plain-language `statement` (shown on the first example; required on all). The checker round-trips it: the formal `rule` is translated back to language and compared with the `statement`; a mismatch blocks acceptance. Humans read statements; machines check rules; the round-trip keeps them the same thing.

**Cascade rule:** a module may add constraints or tighten a higher-scope constraint (e.g. lower a limit). It may never remove or loosen one. The checker rejects violations of this rule.

## 7. Layer 4 — Time

**Logic:** linear temporal logic (bounded). **Checker:** trace checking against event logs; model checking for designs.

```yaml
temporal:
  - id: SUB-SEQ-1
    type: sequence
    rule: "before(activate(s), payment_succeeded(s))"

  - id: SUB-SEQ-2
    type: deadline
    rule: "cancel(s) implies within(24h, Notifications.sent(cancellation_confirmed, s.owner))"

  - id: SUB-SEQ-3
    type: sequence
    rule: "after(cancel(s), never(charge(s)))"
```

## 8. Layer 5 — Judgement

**Logic:** none (by design). **Checker:** LLM judge + human adjudication of exceptions.

For rules that cannot be formalized. Marked explicitly so nobody mistakes them for checked rules.

```yaml
judgement:
  - id: SUB-JDG-1
    criterion: "Cancellation flow does not use manipulative design to discourage cancelling."
    judge: llm
    escalate_to: product-owner
    examples:
      pass: ["One confirmation step with a clear cancel button."]
      fail: ["Cancel link hidden below three retention offers."]
```

Every adjudicated judgement case is recorded as a resolution and becomes training data (stage 3 judgement systems).

## 9. Provenance (required on every element)

```yaml
provenance:
  source: code | doc | human | inferred
  ref: "src/billing/subscription.py:142"     # file:line, doc URL, or person
  status: observed | inferred | open_question
  evidence: "verbatim snippet or quote"
```

Rules:
- `observed` requires `ref` and verbatim `evidence`.
- `inferred` is allowed but must say what it was inferred from.
- Missing information becomes an `open_question` element, never a guess.

## 9a. Lineage (required across elements and versions)

Provenance says where one element came from. Lineage says what it was derived from and what was derived from it.

```yaml
lineage:
  derived_from: [V-2026-000123, "spec:subscription@0.2.0#SUB-INV-1"]
  generates:    ["tests/sub_inv_1_test.py", "src/billing/subscription.rs:start_trial"]
```

Uses:
- **Trace back:** any generated line of code or test → the constraint → the violation or decision that created it.
- **Impact analysis:** changing a constraint lists everything that must be regenerated or re-verified.
- **Audit:** who approved each step in the chain.

## 10. Violations and resolutions (CVR records)

The runtime and checkers emit records against constraint ids:

```yaml
violation:
  id: V-2026-000123
  constraint: SUB-INV-1
  observed_at: 2026-11-27T10:14:00Z
  fingerprint: "two active subscriptions after concurrent start_trial"
  occurrence_refs: [evt-88121, evt-88122]

resolution:
  violation: V-2026-000123
  kind: fix | spec_change | accepted_exception
  change: "start_trial acquires per-customer lock"
  new_constraints: []          # resolutions may promote new rules
  approved_by: billing-team
```

## 11. Mapping to the DDA schema

| DDA type | Spec language element |
|---|---|
| OBJECT, ACTOR, RELATION | Layer 1 structure |
| SPEC | A module spec file |
| CONSTRAINT | Layer 3 rules and Layer 4 time |
| CONTEXT | `scope`, `extends`, cascade |
| OCCURRENCE | Events in traces that rules are checked against |
| VIOLATION | Violation record |
| RESOLUTION | Resolution record |
| PATTERN | Recurring violation fingerprints across modules |

## 12. Validation levels

| Level | Meaning | How |
|---|---|---|
| **L0** | Well-formed | Schema validation of the YAML |
| **L1** | Consistent | All references resolve; no contradictory constraints (Datalog/SMT); cascade respected |
| **L2** | Faithful | Generated tests or shadow traffic show the component behaves as specified |
| **L3** | Governed | Every constraint has an owner; every `open_question` is assigned |

Extraction output is accepted at L1. A spec is trusted at L2.

## 13. The extraction skill (code → spec)

1. Read the component: entry points, data models, handlers, tests, config.
2. Emit Layer 1 from data models; Layer 2 from handlers and state transitions; Layers 3–4 from guards, validations, retries, schedules; Layer 5 only where code defers to human review.
3. Tag every element with provenance. No `ref`, no `observed`.
4. Validate to L1. Report contradictions and open questions.
5. Generate L2 tests from constraints and run them against the component.
6. Output: spec files, a provenance report, an open-questions list, and the L2 test results.

The legacy component is the oracle: where the spec and the component disagree, the disagreement is a finding, not an error to smooth over.

## 13a. Platform contract extraction (platform → constraints on consumers)

§13 extracts what a component *does*. A platform needs the opposite: what it *requires* of anything onboarded onto it. The output is a contract, a spec with `scope: platform` whose constraints apply to consumers.

**Sources, ranked by authority:**

| Rank | Source | Provenance status | Notes |
|---|---|---|---|
| 1 | Enforcing code: validators, schemas, admission checks | `observed` | What the platform actually rejects |
| 2 | CI / pipeline gates the platform installs | `observed` | Enforced at build or deploy time |
| 3 | Rejection messages from failed onboardings | `observed` | A constraint seen through its own violation; the message is the evidence |
| 4 | Templates and scaffolds | `inferred` | May be required or merely conventional (see `strength`) |
| 5 | Reference consumers already onboarded | `inferred` | Evidence that a constraint can be satisfied, and how |
| 6 | Documentation | `inferred` (`source: doc`) | Stated intent; may lag the enforcing code |

**Additional fields on platform constraints:**

```yaml
constraints:
  - id: PLT-REG-1
    type: contract
    applies_to: consumer
    stage: register              # onboard | build | register | deploy | run | monitor
    strength: required           # required | conventional
    statement: "Every model is registered with an owner and a risk tier before deployment."
    rule: "deploy(m) implies registered(m) and has(m.owner) and has(m.risk_tier)"
    owner: platform-team
    provenance:
      source: code
      ref: "<validator file>:<line>"
      status: observed
      evidence: "<verbatim check or rejection message>"
```

**Steps:**

1. Inventory enforcing code, CI gates, templates, reference consumers and docs.
2. Extract constraints from ranks 1–3 first; mark them `required`, `observed`.
3. Add ranks 4–6; mark `strength` honestly (a template default is `conventional` unless something enforces it).
4. Where documentation and enforcing code disagree, record a finding: code wins as observed behaviour, and the mismatch becomes an `open_question` for the platform owner.
5. Group constraints by `stage` so the contract reads as an onboarding sequence.
6. Validate to L1. Output: `platform.contract.yaml`, a provenance report, findings and open questions.

## 13b. Gap analysis (component spec × platform contract)

Checking a component spec against a platform contract produces the migration or onboarding backlog. Nobody writes it by hand.

For each contract constraint, the checker assigns one outcome:

| Outcome | Meaning | Record |
|---|---|---|
| `satisfied` | The component spec shows the constraint holds | Evidence links on both sides |
| `violated` | The component spec shows it does not hold | Violation record, `kind: gap` |
| `unknown` | The component spec is silent | `open_question` on the component |
| `not_applicable` | The constraint's stage or scope does not apply | Reason stated |

```yaml
violation:
  id: GAP-0007
  kind: gap
  constraint: PLT-REG-1
  component: "<component spec id>"
  evidence: "no registration step found; deploy job pushes artifact directly"
  proposed_resolution:
    kind: fix
    change: "add registration with owner and risk tier before deploy"
    effort: S | M | L
  depends_on: [GAP-0003]
```

Rules:
- The backlog is ordered by `stage`, then by `depends_on`.
- `conventional` constraints produce gaps with lower priority; `required` constraints block onboarding.
- Progress is measured as gaps closed over time and coverage (`satisfied` ÷ applicable constraints). These two numbers are the onboarding's evidence.
- Each closed gap keeps its resolution record, so the next onboarding of a similar component starts from precedent.

The same mechanism applies to product intent: a PRD and design expressed as a contract (`scope: domain`, `applies_to: component`) checked against the component gives the delivery backlog. Conflicts between contracts resolve by the cascade: enterprise and policy constraints outrank platform constraints, which outrank product wants; unresolved conflicts go to a named owner, never to an agent.

## 14. Human control and review

**The risk this section exists for:** once LLMs generate and "optimize" policies, nobody can predict what the system will do. That is the code-comprehension problem moved up one layer. Today SMEs prevent it by knowing every policy; they are a bottleneck, but they keep policy understood and controlled. The language must keep that control without keeping the bottleneck.

**Principle:** examples verify; they do not define. A set of examples is existential ("these cases behave so") and always underdetermines a policy. Control comes from **properties**: short, universally quantified statements that must hold for every input.

### 14.1 Properties: what SMEs own

SMEs stop being the place where every policy lives and become owners of the properties every policy must satisfy.

```yaml
properties:
  - id: PROP-1
    owner: billing-sme
    statement: "No policy change ever allows a second active subscription for one customer."
    rule: "forall c: count(active subscriptions of c) <= 1"
  - id: PROP-2
    owner: billing-sme
    statement: "Refund limits never loosen without an owner's approval."
    rule: "forall v_new, v_old: limit(v_new, refunds) <= limit(v_old, refunds) or approved(owner)"
```

The solver proves each generated or changed policy satisfies every property, over all inputs, not over sampled cases. A handful of properties controls a large generated rule set.

### 14.2 Semantic diff: impact assessment, automated

Every policy change is reviewed as a **semantic diff**, not a text diff: the solver computes the exact region of inputs whose outcome changes between versions.

```
Change: SUB-LIM-1 refunds per 30 days 2 → 3
Outcome changes for: customers with exactly 3 refund requests in 30 days
Outcome unchanged for: every other input
Properties: PROP-1 holds, PROP-2 requires approval (limit loosened)
```

This is the SME's impact assessment, made exhaustive. Scenarios are generated from the changed region only, as illustrations of the diff, never as its definition.

### 14.3 Gated optimization

- **Refactoring** (merge, simplify, reorder rules): allowed only if the solver proves the old and new policy sets are **equivalent**. No behaviour change, no review.
- **Behaviour change:** requires the semantic diff and approval from the owners of affected constraints.
- No LLM may commit a behaviour change on its own authority.

### 14.4 Legibility budget

Comprehension is a constraint on the spec itself:

- Maximum rules per module and maximum expression depth (configurable; start at 40 rules, depth 4).
- A module over budget must be split into sub-modules, not compressed into dense expressions.
- Every constraint keeps its round-tripped `statement` (§6).

### 14.5 Where human attention goes

| Queue | Content | Who |
|---|---|---|
| Properties | New or changed properties | SME / owner |
| Semantic diffs | Behaviour-changing policy edits | Owners of affected constraints |
| Open questions | Extraction gaps, with options and consequences | Domain owner |
| Disagreements | Two extractions, or spec vs legacy oracle, disagree | Domain owner |
| Violations | Production violations needing adjudication | Constraint owner |

Everything else (equivalent refactors, low-severity rules confirmed in production) needs no human review.

### 14.6 Limits of this approach

- Proofs hold against the formal model, not reality. L2 (shadow traffic, generated tests against the real component) remains necessary.
- The judgement layer (§8) cannot be proven; it is controlled by adjudication and examples, and should stay small.
- Properties themselves can be wrong. They are the smallest, most-reviewed artefact, which is the point: put scarce human attention where it has the most leverage.

## 15. Open questions for v0.2

- **Expression syntax.** Is the rule language a Datalog subset with a readable surface syntax, or an existing policy language (Cedar, Rego)? Reusing one gains tooling; a custom one gains readability.
- **Concept granularity.** How small is a concept? Test against three real components before deciding.
- **Numeric reasoning.** Which limits need SMT versus simple runtime evaluation?
- **Versioning.** How spec changes propagate to dependent modules through `extends` and syncs.
- **Coverage metric.** What fraction of a component's observed behaviour the spec accounts for (the extraction equivalent of a match rate).
- **Contract versioning.** A platform contract is pinned to a platform version; how gap results are invalidated and recomputed when the platform changes.
- **Public validation.** Run §13a and §13b on an open-source ML platform (Kubeflow Pipelines or MLflow registry) and a public pipeline before any internal use.
