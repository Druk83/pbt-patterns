# Property specification

**Contract version:** 0.1.0<br>
**Purpose:** record a property-based verification specification in a form that
can be reviewed before code exists.

Copy this template per property. Use `unknown`/`GAP-*` for unresolved values;
do not invent business meaning. Mark unneeded conditional fields `not-applicable`
with a reason. Delete this instruction text after copying.

## Status and identity

| Field | Requirement | Value |
|---|---|---|
| Specification ID | Required; stable consumer-project ID. Distinct from pattern, requirement and executable test IDs. | `<PROP-ID>` |
| Title | Required | `<short name>` |
| Specification version | Required; version of this consumer property record. | `<version>` |
| Approval status | Required: draft / in-review / accepted / rejected / superseded | `<approval status>` |
| Contract version | Required | `0.1.0` |
| Owner/reviewer | Required when known | `<role or GAP>` |
| Created/updated | Required | `<date>` |

## Traceability

| Field | Requirement | Value |
|---|---|---|
| Requirement/Contract Ref | Required; use the source ID and locator. | `<REQ/CONTRACT-ID + locator>` |
| Evidence refs | Required when the property relies on evidence outside the consumer requirement. | `<evidence IDs or none>` |
| Catalog repository | Required when the catalog was consulted. | `https://github.com/Druk83/pbt-patterns` |
| Catalog ID | Required when the catalog was consulted. | `<catalog.id>` |
| Catalog version | Required when the catalog was consulted; not the schema or pattern version. | `<catalog.version>` |
| Catalog schema version | Required when the catalog was consulted. | `<schema_version>` |
| Source repository revision (`source_revision`) | Required when repository documents were consulted; one full Git commit object ID covering every consumed document. | `<full commit ID>` |
| Source document paths (`source_document_paths`) | Required when repository documents were consulted; list each document actually read from that revision. | `<repository-relative paths>` |
| Catalog coverage | Required when the catalog was consulted: matched / partial / outside-catalog. | `<coverage>` |
| Pattern refs and versions | Required only for selected existing records; do not invent an ID. | `<Pattern ID @ pattern.version, or none>` |
| Pattern artifact paths | Required for selected records; copy `extensions.artifact_path` exactly. | `<repository-relative path(s), or none>` |
| Related specification refs | Optional | `<IDs>` |

Use one repository revision for every consumed methodology document, including
the manifest, procedure, methodology, catalog, selected cards, evidence, and
templates. A local consumer obtains it with `git rev-parse HEAD` and confirms
the entire checkout is clean with
`git status --porcelain --untracked-files=all`. Without cloning, retrieve each
path through the GitHub Contents API with `ref=<same full commit SHA>` (or an
equivalent immutable source URL). A branch or tag is not an exact revision. If
documents come from different revisions, or a local checkout is dirty, record
the deviation and a provenance GAP; do not substitute the catalog version or
truncate another commit ID.

## Specification Mode — required before implementation

### Applicability decision

- **Decision:** `applicable` / `not-applicable` / `deferred` / `gap`
- **Reason and basis:** `<brief explanation with refs>`
- **Limitations or alternative verification need:** `<details>`
- **Deferral control:** `<for deferred only: non-semantic reason, owner, resume condition, and review date/event; otherwise not-applicable>`
- **Implementation readiness:** `ready` / `not-ready` / `not-applicable`
- **Readiness reason:** `<accepted status and complete fields, blocking GAP, or reason PBT is not applicable>`

Keep applicability and Implementation readiness here separate from the Approval
status in Status and identity. `not-applicable` rejects PBT only, not the
consumer requirement, and does not automatically set Approval status to
`rejected`. Use `deferred` only after PBT applicability is known and execution is
postponed for a stated non-semantic reason. Missing or conflicting business
semantics, an unknown oracle, or unknown required guarantee is `gap`. `ready`
requires `applicable`, Approval status `accepted`, complete
Property/Generator/Oracle/Execution, and no blocking GAP. See
`methodology/applicability.md` for allowed transitions.

### Property

- **Subject/operation:** `<operation or state transition>`
- **Input/state domain:** `<types, valid values, constraints, excluded cases>`
- **Preconditions:** `<conditions; state none explicitly>`
- **Property statement:** `<formal or precise natural-language relation>`
- **Observed behavior:** `<return values, state, errors, effects>`
- **Equivalence/comparison semantics:** `<relation, normalization, tolerance, order; not-applicable with reason>`
- **Exceptions:** `<allowed exceptions or none>`

### Generator strategy

- **Input classes:** `<valid, boundary, invalid classes required by contract>`
- **Dependencies/relationships:** `<constraints between generated values>`
- **Distribution or priority:** `<what must be represented; avoid unsupported numeric claims>`
- **Precondition handling:** `<generation by construction / filtering / other; expected discard risk>`
- **Generator validity check:** `<how generated values are checked against domain constraints>`
- **Known blind spots:** `<classes not reached or GAP>`

### Oracle

- **Oracle type:** direct expected result / invariant / reference model / relational / other
- **Acceptance criterion:** `<exact rule over observations>`
- **Basis and independence:** `<contract/evidence and shared-defect risks>`
- **Nondeterminism, precision, normalization:** `<rules or not-applicable>`

### Verification plan

- **Verification method:** PBT / PBT + Example-Based / Example-Based / other / unresolved
- **Execution boundary:** `<unit/module/system, without tool-specific assumptions>`
- **Isolation/reset needs:** `<requirements or none>`
- Use the single **Implementation readiness** value recorded in Applicability decision; do not restate it here.
- Verification plan details are independent from readiness. See `methodology/applicability.md` for the consistency rules.
- Keep blocking GAP IDs and questions in Open GAPs; do not encode a GAP as `deferred` or as a rejected requirement.
- When PBT is `not-applicable`, record the required alternative or `unresolved`; Implementation readiness for PBT is `not-applicable`, and property approval status remains an independent owner decision.
- **Open GAPs:** `<IDs, questions, dependent fields, owners>`

## Implementation Mode — fill when a test is implemented

Do not change the accepted Property or Oracle silently. Link a revised
specification if implementation reveals a real contract ambiguity.

| Field | Timing | Value |
|---|---|---|
| Executable Test ID | Required after implementation; distinct from Specification ID. | `<TEST-ID>` |
| Tool/library and version | Required after implementation. | `<name/version>` |
| Generator implementation | Required after implementation; link its code/config. | `<reference>` |
| Run budget/configuration | Required after implementation; record actual configured values. | `<details>` |
| Seed/replay mechanism | Required when supported; otherwise explain. | `<value/how to replay>` |
| Executed cases and classifications | Required after a run when available. | `<observed report>` |
| Verification evidence | Required after execution; link logs/report/build. | `<reference>` |
| Result | Required after execution: passed / failed / inconclusive / not-run. | `<result>` |
| Counterexample | Fill only when found; preserve original and minimized form separately if the tool shrinks it. | `<input/sequence or none found>` |
| Known implementation limitations | Required after implementation review. | `<details>` |

## Review checklist

- [ ] The property basis is a confirmed requirement, contract, or explicit decision.
- [ ] Domain, preconditions, observations and comparison are unambiguous.
- [ ] Generator, oracle and execution are separate and sufficient for the stated claim.
- [ ] The oracle is not merely a copy of the implementation under test.
- [ ] Finite test results are not presented as a proof for all inputs.
- [ ] Every unknown that changes meaning is a GAP; no business semantics were guessed.
- [ ] Applicability, approval status and implementation readiness are separate and consistent.
- [ ] Catalog ID, version, schema, full source revision, selected pattern versions and artifact paths resolve.
- [ ] A property outside the catalog has no fabricated Pattern ID and remains fully specified.

## Краткий illustrative-пример

Ниже показан проход по учебному закону из `SRC-CLAESSEN-HUGHES-2000`, §2.1.
Это опубликованный пример для конечных полностью определённых списков, а не
требование или факт системы-потребителя.

- **Specification ID:** `PROP-ILLUSTRATIVE-REV-01` (`illustrative`)
- **Basis:** `SRC-CLAESSEN-HUGHES-2000`, §2.1; `E-CH-2000-LAWS`, `E-HU-2020-QUALITY`
- **Catalog repository:** `https://github.com/Druk83/pbt-patterns`
- **Catalog ID/version:** `pbt-patterns` / `0.1.0`
- **Pattern:** `pbt-patterns.properties.round-trip`
- **Catalog schema / pattern version:** `1.0.0` / `1.0.0`
- **Source revision:** `<full SHA of the exact immutable source snapshot used>` (illustrative placeholder; resolve all listed paths from this same revision)
- **Source document paths:** `README.md`, `.manifest/pbtmanifest.md`, `pbt-pattern-selection.md`, `methodology/README.md`, `methodology/applicability.md`, `methodology/terminology.md`, `pattern-catalog.yml`, `properties/round-trip.md`, `sources/evidence.yml`, `templates/property-specification.md`
- **Catalog coverage:** matched; **Artifact path:** `properties/round-trip.md`
- **Applicability / approval / readiness:** `applicable` / `draft` / `not-ready`; this illustrative example is not an accepted consumer property.
- **Domain:** конечные полностью определённые списки `xs`
- **Precondition:** нет сверх области определения источника
- **Property:** `reverse(reverse(xs)) == xs`
- **Generator:** конечные списки из выбранного тестового типа; это только
  стратегия примера, не перенос исторических параметров QuickCheck в другой tool
- **Oracle:** структурное равенство полученного списка исходному
- **Execution:** конечный набор сгенерированных случаев; бюджет не задан
- **Limit:** успешная конечная выборка не доказывает закон для всех списков
- **Quality limit:** identity function также удовлетворяет этому round-trip
  закону; он недостаточен как единственная спецификация одной операции reverse.

Здесь внешний источник указан как основание учебного закона. В реальном
потребительском документе `Requirement/Contract Ref` должен вести к требованию
или контракту этого потребителя; одной ссылки на библиотеку недостаточно.

## Illustrative property without a matching catalog card

Assume an exercise contract explicitly defines a total operation
`combine: ℕ × ℕ → ℕ` and requires `combine(a,b) = combine(b,a)` for all natural
numbers `a,b`. This is a synthetic teaching fixture, not a consumer requirement
or an external source claim.

- **Catalog coverage:** `outside-catalog`
- **Pattern Ref:** `none`; no Pattern ID is assigned.
- **Property:** for all `a,b` in the exercise domain, `combine(a,b) = combine(b,a)`.
- **Generator:** pairs `(a,b)` from the exercise domain, constructed according
  to its stated constraints.
- **Oracle:** compare both observations using the equality promised by the
  exercise contract.
- **Why no card is selected:** the catalog has no dedicated commutativity card;
  the `equivalence` card concerns agreement between distinct paths or
  transformations. The property can still be specified directly.
- **Limit:** the relation alone does not establish that `combine` returns the
  intended value. This example assigns no project IDs and claims no universal
  business rule.
