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
| Status | Required: draft / review / accepted / implemented / rejected / gap | `<status>` |
| Contract version | Required | `0.1.0` |
| Owner/reviewer | Required when known | `<role or GAP>` |
| Created/updated | Required | `<date>` |

## Traceability

| Field | Requirement | Value |
|---|---|---|
| Requirement/Contract Ref | Required; use the source ID and locator. | `<REQ/CONTRACT-ID + locator>` |
| Evidence refs | Required when the property relies on evidence outside the consumer requirement. | `<evidence IDs or none>` |
| Catalog ID | Conditional; `pbt-patterns` when its patterns informed selection. | `<catalog id>` |
| Catalog schema/version | Conditional when catalog used. | `<schema_version / catalog.version>` |
| Pattern refs | Conditional; only selected existing IDs. | `<catalog pattern IDs or none>` |
| Related specification refs | Optional | `<IDs>` |

## Specification Mode — required before implementation

### Applicability decision

- **Decision:** `applicable` / `not-applicable` / `deferred` / `gap`
- **Reason and basis:** `<brief explanation with refs>`
- **Limitations or alternative verification need:** `<details>`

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

- **Method:** property-based testing / combined method / not-applicable
- **Execution boundary:** `<unit/module/system, without tool-specific assumptions>`
- **Isolation/reset needs:** `<requirements or none>`
- **Specification readiness:** ready for implementation / blocked by GAP / rejected
- If the applicability decision is `not-applicable`, set Method to `not-applicable` and Readiness to `rejected`; explain which acceptance need PBT cannot satisfy. Use `blocked by GAP` only when missing or conflicting semantics prevent a decision.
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
- [ ] Selected catalog IDs and evidence refs resolve.

## Краткий illustrative-пример

Ниже показан проход по учебному закону из `SRC-CLAESSEN-HUGHES-2000`, §2.1.
Это опубликованный пример для конечных полностью определённых списков, а не
требование или факт системы-потребителя.

- **Specification ID:** `PROP-ILLUSTRATIVE-REV-01` (`illustrative`)
- **Basis:** `SRC-CLAESSEN-HUGHES-2000`, §2.1; `E-CH-2000-LAWS`
- **Catalog/pattern:** `pbt-patterns` 0.1.0; `pbt-patterns.properties.round-trip`
- **Domain:** конечные полностью определённые списки `xs`
- **Precondition:** нет сверх области определения источника
- **Property:** `reverse(reverse(xs)) == xs`
- **Generator:** конечные списки из выбранного тестового типа; это только
  стратегия примера, не перенос исторических параметров QuickCheck в другой tool
- **Oracle:** структурное равенство полученного списка исходному
- **Execution:** конечный набор сгенерированных случаев; бюджет не задан
- **Limit:** успешная конечная выборка не доказывает закон для всех списков

Здесь внешний источник указан как основание учебного закона. В реальном
потребительском документе `Requirement/Contract Ref` должен вести к требованию
или контракту этого потребителя; одной ссылки на библиотеку недостаточно.
