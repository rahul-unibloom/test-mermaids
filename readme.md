# Current Impact — FLAG Emissions

How FLAG (Forest, Land & Agriculture) emissions are modelled, entered, saved, and read back on
the Current Impact data-input page.

## Key rule: no double counting

A scope's `value` is its **full** total and **already includes** that scope's FLAG emissions.
FLAG is a *breakdown* of the scope value, never additive to it.

- **Scoped FLAG** → lives inside `EmissionsScope.value`. Never added to the report total again.
- **Unscoped FLAG** → sits outside every scope, so it is the only FLAG that is added to the
  report total.

```
report.totalEmissions = Σ scope.value  +  unscoped FLAG total
```

FLAG can be entered as a single **Total**, or as a **Breakdown** of `LUC + LMGT CO2 + LMGT non-CO2`.
The Total/Breakdown choice is a UI-only affordance — it is **not** stored; on load it is re-derived
with `inferFlagMode` (breakdown if any component is non-zero).

## 1. Data model & FLAG semantics

```mermaid
flowchart TB
    subgraph Report["EmissionsReport"]
        RT["totalEmissions = Σ scope.value + unscoped FLAG total"]
        RF["flagEmissions / flagLuc / flagLmgtCO2 / flagLmgtNonCO2<br/>(= the UNSCOPED FLAG entry only)"]
    end

    subgraph Scope["EmissionsScope (one row per category)"]
        SV["value = full scope total"]
        SF["flagEmissions / flagLuc / flagLmgtCO2 / flagLmgtNonCO2<br/>(a BREAKDOWN of value — NOT additive)"]
    end

    Report -->|ScopeEntries| Scope
    SF -. "subset of" .-> SV
    SV -->|summed into| RT
    RF -->|added on top| RT

    note["No double-count:<br/>scoped FLAG lives INSIDE value → never re-added<br/>unscoped FLAG is outside all scopes → added once"]
```

`flagEmissions` replaces the earlier `flagTotal` column (they were duplicates). On both tables the
FLAG columns are coherent: `flagEmissions = flagLuc + flagLmgtCO2 + flagLmgtNonCO2` (or a manual
total when no components are entered).

## 2. Save flow (data-input → DB)

```mermaid
flowchart TD
    A["User edits form<br/>(scopes, categories, items, FLAG)"] --> B["onBlur → syncTotals()"]
    B --> C["recomputeFormTotals (pure)<br/>items→category→scope→total<br/>+ unscoped FLAG, NOT scoped FLAG"]
    C --> D["form state updated"]
    D --> E["Save → buildScopeEntriesPayload()<br/>flattens to per-category rows<br/>scope FLAG rides FIRST row only"]
    E --> F["editEmissionsReport action"]
    F --> G["calculateScopeEntriesTotal<br/>= Σ value (no FLAG added)"]
    F --> H["normalizeFlagBreakdown(unscoped)"]
    G --> I["totalEmissions = scopes + unscoped FLAG"]
    H --> J["report.flagEmissions = unscoped FLAG"]
    I --> K[("EmissionsReport.update")]
    J --> K
    E --> L["createScopeEntries → flagEmissions per scope row"]
    L --> M[("EmissionsScope rows")]
```

A scope's FLAG is stored once — it rides on the scope's **first** emitted row only, so reloading
and re-aggregating by scope cannot double-count it.

## 3. Read flow (DB → form)

```mermaid
flowchart LR
    A[("EmissionsReport + ScopeEntries")] --> B["emissionsReportSelect<br/>(flagEmissions + breakdown cols)"]
    B --> C["db-to-core: mapFlag(source)<br/>ONE mapper for report & scope<br/>(same column names)"]
    C --> D["get-emissions-report response<br/>flag = {total,luc,lmgtCO2,lmgtNonCO2}"]
    D --> E["util.getDefaultDataInputValues<br/>scope FLAG = first row's flag"]
    E --> F["form defaults → render"]
    F -. "mode re-derived" .-> G["inferFlagMode (UI-only)"]
```

## 4. Component tree (after restructure)

The data-input component was split from one ~1,595-line file into a 296-line orchestrator plus
focused subcomponents and tested pure helpers.

```mermaid
flowchart TD
    DI["data-input.tsx (296 lines)<br/>form setup · submit · syncTotals · add/del scope"]
    DI --> SC["ScopeCard ×N<br/>scope value · add-category · del scope"]
    DI --> UF["UnscopedFlagSection"]
    DI --> NF1["NumberField (total)"]
    SC --> FE1["FlagEmissionsEditor (scoped)"]
    SC --> CC["CategoryCard ×N<br/>category value · items · sub-items"]
    UF --> FE2["FlagEmissionsEditor (unscoped)"]
    CC --> NF2["NumberField (values)"]

    subgraph Pure["Pure helpers (tested)"]
        RC["recompute.ts<br/>recomputeFormTotals"]
        BP["build-payload.ts<br/>buildScopeEntriesPayload"]
        FB["flag-breakdown.ts<br/>normalize / infer (no stored mode)"]
    end

    DI -.uses.-> RC
    DI -.uses.-> BP
    FE1 -.uses.-> FB
    FE2 -.uses.-> FB
    RC -.uses.-> FB

    classDef new fill:#e6f7e6,stroke:#2d7;
    class SC,UF,NF1,FE1,CC,FE2,NF2,RC,BP new;
```

## File map

| Concern | File |
| --- | --- |
| Prisma columns | `prisma/schema/accounting.prisma` (+ migration `..._add_current_impact_flag_fields`) |
| FLAG math (normalize / total / infer mode) | `src/lib/current-impact/flag-breakdown.ts` |
| Save action + total math | `src/app/(main-app)/actions/report/edit-emissions-report/edit-emissions-report.ts`, `scope-entries.ts` |
| Payload shape | `.../actions/report/report.schema.ts` |
| Read mapper (unified `mapFlag`) | `src/lib/mappers/emissions-report/db-to-core.ts`, `.../actions/report/selectors.ts` |
| Form orchestrator | `.../current-impact/[reportId]/components/data-input.tsx` |
| Form subcomponents & pure helpers | `.../current-impact/[reportId]/components/form/*` |
| Tests | `flag-breakdown.test.ts`, `form/recompute.test.ts` |

## Not in scope (next phase)

Bulk-upload document **parsing** does not yet extract FLAG — uploaded reports still get
`flagEmissions = 0` until the parser/AI is updated. This page (manual data input) is the first step.
