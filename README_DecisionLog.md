# Decision log · removed from the interactive page in v0.9

The interactive reference architecture page showed the decision log as section 3.4 up to draft v0.8.
Draft v0.9 removes it from the page. This file keeps the full log and the code, so the section can come back later.

The log is the recorded history of the design process. It mirrors Annex E Open Decisions of the Reference Architecture Design Workbook, state OD-01 to OD-51.
The wording is unchanged, including terms the page no longer uses, such as "governance envelope" in OD-27.

## Decisions

| ID | Question | Decision | Affects |
|---|---|---|---|
| OD-01 | Do generic process stages serve as the starting point for the functional view? | Adopt them as a working hypothesis. | 0.1 Scope, RA-3 |
| OD-02 | Do the organizational documents O1 to O6 count as a source for system requirements? | Use them only as context. | RA-1 Sources, RA-2a |
| OD-03 | Does the stakeholder list keep procurement units? | Keep them only with further evidence. | 0.3 Stakeholders |
| OD-04 | Does the stakeholder list keep staff or works councils? | Keep them as staff councils. | 0.3 Stakeholders |
| OD-05 | Does the evaluation focus group include participants from public administration? | Include one or two participants. | 0.2 Angelov Classification, RA-4 |
| OD-06 | In which order are system requirements extracted? | Literature first, then interviews, then reference projects with organizational documents, then regulation. | RA-2a |
| OD-07 | Which regulatory provisions enter as sources? | Keep REG-01 to REG-22 as candidates and verify each against the legal text. | RA-1 Sources |
| OD-08 | Does each system requirement link to a stakeholder concern where possible? | Yes. Concerns from the scope step reach the requirements. | RA-2a |
| OD-09 | How many meta-requirements are kept? | Keep 26 or merge three pairs to 23. | RA-2b Meta-Requirements |
| OD-10 | Which term names the authority that acts as provider and deployer? | Public administration. | Whole description |
| OD-11 | Do supervisory authorities and external auditors enter the stakeholder model? | Add them as secondary stakeholders. | 0.3 Stakeholders |
| OD-12 | How is the class of systems delimited? | Name hybrid agentic multi-agent systems and exclude single assistants and fully deterministic automation. | 0.1 Scope |
| OD-13 | Does the glossary belong to the reference architecture? | Yes, as domain terminology after Nakagawa et al. 2012. | Glossary, RA-3 |
| OD-14 | Which classification orders the meta-requirements? | The pillars and codes of the literature concept matrix. | RA-2b, RA-3 |
| OD-15 | Do ISO/IEC 42001, 23894, 25010 and 29148 enter as requirement sources? | Exclude them and rely on freely accessible sources. | RA-1 Sources |
| OD-16 | How granular are the meta-requirements? | Merge by goal, not by shared mechanism. Shared mechanisms belong to the design principles. | RA-2b, MR x DP Matrix |
| OD-17 | Does the obligation to meet high-risk requirements by default form a meta-requirement? | Treat it as a scope assumption that sets the level of all trust meta-requirements. | 0.1 Scope, RA-2a, RA-2b |
| OD-18 | Which system requirements are left to operation and organization? | Recovery plans, repair, decommissioning and information of workers’ representatives move to the limitations. | RA-2a, limitations |
| OD-19 | How does a meta-requirement read? | A target state in present tense with an active verb, its reason in a separate column. | RA-2b |
| OD-20 | Do agents communicate directly with each other? | Mediate through orchestrator and gateway. Direct agent-to-agent only through the gateway. | RA-3 Design Principles, architecture design |
| OD-21 | Which template do the design principles use? | Aim, mechanism and rationale after Gregor et al. 2020, grouped into form and function. | RA-3 Design Principles |
| OD-22 | Does risk management and compliance form an architecture meta-requirement? | Keep only what the architecture can deliver. Assessments, classification and registration are organizational prerequisites. | RA-2a, RA-2b, limitations |
| OD-23 | Does traceable compliance form a meta-requirement of its own? | Merge it into MR-09. | RA-2b, RA-3 |
| OD-24 | Do the semantic layer and the data layer form separate layers? | Separate them. Grounding only reads, every write runs through the system of record. | RA-3, architecture design |
| OD-25 | Do agents keep memory across cases or sessions? | Bind agent context to one case and let it expire with the case. | DP-02, DP-03, DP-11, architecture design |
| OD-26 | Which trust criteria structure the trust view? | Five criteria from the OECD AI Principles 1.1 to 1.5 and a practitioner trust framework. | RA-3 Trust Criteria, architecture design |
| OD-27 | Which structure do all agent archetypes share? | The agent anatomy of Arsanjani and Bustos 2026 inside a governance envelope. | DP-02, architecture design |
| OD-28 | How does the reference architecture relate to R4? | Use R4 as a source of solution concepts and state every deviation. | RA-3, architecture design |
| OD-29 | Where does the orchestrator agent sit? | In the agentic execution layer, on the agent platform, as an optional component the workflow engine delegates to. | DP-01, architecture design |
| OD-30 | Where does case context assembly sit? | In the semantic layer. | DP-01, DP-11, architecture design |
| OD-31 | Which rule decides what the trust view highlights? | A component that carries at least one design principle of the criterion. | RA-3 Trust Criteria, trust view |
| OD-32 | Which names do the components carry? | Established terms, one name per concept. | Glossary, architecture design |
| OD-33 | Does the write rule cover every store? | Limit it to case records. | DP-01, DP-11, architecture design |
| OD-34 | Does capture stay an agent archetype? | Yes, with OCR and conversion as deterministic tools. | DP-02, archetype catalog |
| OD-35 | Which process families does the demonstration walk through? | Application and evidence, benefit and entitlement, register and master data. | Demonstration, RA-4 |
| OD-36 | Do architecture decisions form a step of their own? | Record them inside the architecture step wherever the whole class needs one answer from several serious options. | RA-3 Architecture Decisions |
| OD-37 | How are meta-requirements and their evidence presented? | Four Harvey balls per meta-requirement for literature, interviews, practice documents and regulation. | RA-2b |
| OD-38 | How are archetypes defined, and why model component types as archetypes? | An abstract and reusable specification of a component type, separate from templates and patterns. | RA-3, archetype catalog, variability view |
| OD-39 | Where does proportionality sit, and how are the meta-requirements numbered? | In the trust pillar, numbered consecutively by pillar. | RA-2a, RA-2b, RA-3 |
| OD-40 | Which term names the people who work with a derived system? | Users, with the roles human overseer and human decision-maker. | 0.3 Stakeholders, RA-2b, RA-3 |
| OD-41 | Do the design principles still match the revised meta-requirements? | Close every gap between target states and mechanisms. | RA-3 Design Principles, MR x DP Matrix |
| OD-42 | How are the design principles ordered and presented? | By pillar, with principle sentence, aim, mechanism and rationale. Mechanisms stay technology-neutral. | RA-3 Design Principles |
| OD-43 | Is the execution mode fixed per archetype? | No. A decision matrix per step with two gates and four quadrants. | RA-3 Architecture Decisions, archetype catalog |
| OD-44 | Does the content of the evidence record form an architecture decision? | Yes. Metadata and references only. | RA-3 Architecture Decisions |
| OD-45 | Do FinOps, AgentOps and LLMOps enter the reference architecture? | Exclude them and keep their elements only where trust demands them. | 0.1 Scope, RA-3 |
| OD-46 | Does retrieval form an architecture decision of its own? | Yes, a governed service with ingestion as its only update path. | RA-3 Architecture Decisions |
| OD-47 | Is an agent catalog modeled? | Yes, as business view on the registry. | RA-3 Architecture Decisions |
| OD-48 | Is the user interface an interaction type next to MCP, A2A, APIs and events? | No. Agents act only through contracts the gateway can check. | DP-04, interaction layer |
| OD-49 | May a case close without a human decision-maker? | Only where a legal provision permits a fully automated administrative act without discretion, after VwVfG § 35a. | AD-04, DP-03 |
| OD-50 | Is the validator an archetype or a function of the control point? | An archetype. The control point routes every output through a validator instance. | DP-02, DP-07, archetype catalog |
| OD-51 | Where does the justification record live? | In the case state during the process, then in the case record of the leading system. | DP-09, AD-12, RA-3 |

## Changes in draft v0.10 · 22.11.2026

The changes below are not yet numbered in Annex E. If they get OD numbers there, add them to the table above and to the data block below.

### Content decisions of 22.11.2026

| Change | Before | After | Affects |
|---|---|---|---|
| Name of execution mode Q4 | Agent plans, tools execute | Orchestrator plans, worker agents execute | RA.matrix Q4, RA.example step 4 |
| Target group of the reference architecture | Suppliers and public administrations | Technology experts and public administrations | How to read, 0.1 Scope, evaluation criterion Instantiability |
| What archetypes specify (AD-11) | Archetypes specify component types | Archetypes specify agent types | AD-11, archetype catalog |

The stakeholder node id `suppliers` in `ra-data.js` is renamed to `techexperts`. Its label was already "Technology experts".

### Consistency fixes

| Fix | Cause | Change |
|---|---|---|
| Traceability tree 3.2 showed no or too few components on paths through an AD, for example MR-01 → DP-01 → AD-03 showed 0 instead of 3. | `reach()` in `index.html` required a component to carry both the selected AD and the selected DP. | With an AD selected, `reach()` filters on the AD only. The AD is already bound to the DP by the previous column. All 128 paths MR → DP → AD now reach at least one component. |
| DP-01 was carried only by `compliance`, so the DP level in the tree and the drawer "Realized by" showed almost nothing. | Missing DP assignments in `ra-data.js`. | DP-01 added to cp-int, cp-proc, cp-agent, cp-sem, cp-data, registry, quality, identity, policy, oversight, observability, deterministic and ml, after the elements of DP-01 in the workbook: control plane, control points, shared services. DP-01 now has 14 components. |
| The trust view broke its own rule OD-31. TC-02 lacked `casestate` (carries DP-09), TC-04 lacked `ml` (carries DP-02). | `RA.trust[].comps` was maintained by hand. | The hand lists are removed. `ra-data.js` computes `comps` on load from OD-31: a component is highlighted if it carries at least one DP of the criterion. |

## How to restore section 3.4

1. **Data.** Paste the block below into `ra-data.js` directly before `/* ── Feedback ── */`.
2. **Markup.** Paste the section below into `index.html` as the last section of chapter 3, after the coverage matrix.
3. **Rendering.** Paste the script block below into `index.html` directly before `/* ═════ Chapter 4 ═════ */`.
4. **Styles.** Paste the CSS below into `ra.css` after the coverage matrix styles and add `.od` back to the glass primitive selector list at the top of the file.

### Data · ra-data.js

```js
/* ── Open decisions (Annex E) ── */
RA.ods = [
  ['OD-01', 'Do generic process stages serve as the starting point for the functional view?', 'Adopt them as a working hypothesis.', '0.1 Scope, RA-3'],
  ['OD-02', 'Do the organizational documents O1 to O6 count as a source for system requirements?', 'Use them only as context.', 'RA-1 Sources, RA-2a'],
  ['OD-03', 'Does the stakeholder list keep procurement units?', 'Keep them only with further evidence.', '0.3 Stakeholders'],
  ['OD-04', 'Does the stakeholder list keep staff or works councils?', 'Keep them as staff councils.', '0.3 Stakeholders'],
  ['OD-05', 'Does the evaluation focus group include participants from public administration?', 'Include one or two participants.', '0.2 Angelov Classification, RA-4'],
  ['OD-06', 'In which order are system requirements extracted?', 'Literature first, then interviews, then reference projects with organizational documents, then regulation.', 'RA-2a'],
  ['OD-07', 'Which regulatory provisions enter as sources?', 'Keep REG-01 to REG-22 as candidates and verify each against the legal text.', 'RA-1 Sources'],
  ['OD-08', 'Does each system requirement link to a stakeholder concern where possible?', 'Yes. Concerns from the scope step reach the requirements.', 'RA-2a'],
  ['OD-09', 'How many meta-requirements are kept?', 'Keep 26 or merge three pairs to 23.', 'RA-2b Meta-Requirements'],
  ['OD-10', 'Which term names the authority that acts as provider and deployer?', 'Public administration.', 'Whole description'],
  ['OD-11', 'Do supervisory authorities and external auditors enter the stakeholder model?', 'Add them as secondary stakeholders.', '0.3 Stakeholders'],
  ['OD-12', 'How is the class of systems delimited?', 'Name hybrid agentic multi-agent systems and exclude single assistants and fully deterministic automation.', '0.1 Scope'],
  ['OD-13', 'Does the glossary belong to the reference architecture?', 'Yes, as domain terminology after Nakagawa et al. 2012.', 'Glossary, RA-3'],
  ['OD-14', 'Which classification orders the meta-requirements?', 'The pillars and codes of the literature concept matrix.', 'RA-2b, RA-3'],
  ['OD-15', 'Do ISO/IEC 42001, 23894, 25010 and 29148 enter as requirement sources?', 'Exclude them and rely on freely accessible sources.', 'RA-1 Sources'],
  ['OD-16', 'How granular are the meta-requirements?', 'Merge by goal, not by shared mechanism. Shared mechanisms belong to the design principles.', 'RA-2b, MR x DP Matrix'],
  ['OD-17', 'Does the obligation to meet high-risk requirements by default form a meta-requirement?', 'Treat it as a scope assumption that sets the level of all trust meta-requirements.', '0.1 Scope, RA-2a, RA-2b'],
  ['OD-18', 'Which system requirements are left to operation and organization?', 'Recovery plans, repair, decommissioning and information of workers’ representatives move to the limitations.', 'RA-2a, limitations'],
  ['OD-19', 'How does a meta-requirement read?', 'A target state in present tense with an active verb, its reason in a separate column.', 'RA-2b'],
  ['OD-20', 'Do agents communicate directly with each other?', 'Mediate through orchestrator and gateway. Direct agent-to-agent only through the gateway.', 'RA-3 Design Principles, architecture design'],
  ['OD-21', 'Which template do the design principles use?', 'Aim, mechanism and rationale after Gregor et al. 2020, grouped into form and function.', 'RA-3 Design Principles'],
  ['OD-22', 'Does risk management and compliance form an architecture meta-requirement?', 'Keep only what the architecture can deliver. Assessments, classification and registration are organizational prerequisites.', 'RA-2a, RA-2b, limitations'],
  ['OD-23', 'Does traceable compliance form a meta-requirement of its own?', 'Merge it into MR-09.', 'RA-2b, RA-3'],
  ['OD-24', 'Do the semantic layer and the data layer form separate layers?', 'Separate them. Grounding only reads, every write runs through the system of record.', 'RA-3, architecture design'],
  ['OD-25', 'Do agents keep memory across cases or sessions?', 'Bind agent context to one case and let it expire with the case.', 'DP-02, DP-03, DP-11, architecture design'],
  ['OD-26', 'Which trust criteria structure the trust view?', 'Five criteria from the OECD AI Principles 1.1 to 1.5 and a practitioner trust framework.', 'RA-3 Trust Criteria, architecture design'],
  ['OD-27', 'Which structure do all agent archetypes share?', 'The agent anatomy of Arsanjani and Bustos 2026 inside a governance envelope.', 'DP-02, architecture design'],
  ['OD-28', 'How does the reference architecture relate to R4?', 'Use R4 as a source of solution concepts and state every deviation.', 'RA-3, architecture design'],
  ['OD-29', 'Where does the orchestrator agent sit?', 'In the agentic execution layer, on the agent platform, as an optional component the workflow engine delegates to.', 'DP-01, architecture design'],
  ['OD-30', 'Where does case context assembly sit?', 'In the semantic layer.', 'DP-01, DP-11, architecture design'],
  ['OD-31', 'Which rule decides what the trust view highlights?', 'A component that carries at least one design principle of the criterion.', 'RA-3 Trust Criteria, trust view'],
  ['OD-32', 'Which names do the components carry?', 'Established terms, one name per concept.', 'Glossary, architecture design'],
  ['OD-33', 'Does the write rule cover every store?', 'Limit it to case records.', 'DP-01, DP-11, architecture design'],
  ['OD-34', 'Does capture stay an agent archetype?', 'Yes, with OCR and conversion as deterministic tools.', 'DP-02, archetype catalog'],
  ['OD-35', 'Which process families does the demonstration walk through?', 'Application and evidence, benefit and entitlement, register and master data.', 'Demonstration, RA-4'],
  ['OD-36', 'Do architecture decisions form a step of their own?', 'Record them inside the architecture step wherever the whole class needs one answer from several serious options.', 'RA-3 Architecture Decisions'],
  ['OD-37', 'How are meta-requirements and their evidence presented?', 'Four Harvey balls per meta-requirement for literature, interviews, practice documents and regulation.', 'RA-2b'],
  ['OD-38', 'How are archetypes defined, and why model component types as archetypes?', 'An abstract and reusable specification of a component type, separate from templates and patterns.', 'RA-3, archetype catalog, variability view'],
  ['OD-39', 'Where does proportionality sit, and how are the meta-requirements numbered?', 'In the trust pillar, numbered consecutively by pillar.', 'RA-2a, RA-2b, RA-3'],
  ['OD-40', 'Which term names the people who work with a derived system?', 'Users, with the roles human overseer and human decision-maker.', '0.3 Stakeholders, RA-2b, RA-3'],
  ['OD-41', 'Do the design principles still match the revised meta-requirements?', 'Close every gap between target states and mechanisms.', 'RA-3 Design Principles, MR x DP Matrix'],
  ['OD-42', 'How are the design principles ordered and presented?', 'By pillar, with principle sentence, aim, mechanism and rationale. Mechanisms stay technology-neutral.', 'RA-3 Design Principles'],
  ['OD-43', 'Is the execution mode fixed per archetype?', 'No. A decision matrix per step with two gates and four quadrants.', 'RA-3 Architecture Decisions, archetype catalog'],
  ['OD-44', 'Does the content of the evidence record form an architecture decision?', 'Yes. Metadata and references only.', 'RA-3 Architecture Decisions'],
  ['OD-45', 'Do FinOps, AgentOps and LLMOps enter the reference architecture?', 'Exclude them and keep their elements only where trust demands them.', '0.1 Scope, RA-3'],
  ['OD-46', 'Does retrieval form an architecture decision of its own?', 'Yes, a governed service with ingestion as its only update path.', 'RA-3 Architecture Decisions'],
  ['OD-47', 'Is an agent catalog modeled?', 'Yes, as business view on the registry.', 'RA-3 Architecture Decisions'],
  ['OD-48', 'Is the user interface an interaction type next to MCP, A2A, APIs and events?', 'No. Agents act only through contracts the gateway can check.', 'DP-04, interaction layer'],
  ['OD-49', 'May a case close without a human decision-maker?', 'Only where a legal provision permits a fully automated administrative act without discretion, after VwVfG § 35a.', 'AD-04, DP-03'],
  ['OD-50', 'Is the validator an archetype or a function of the control point?', 'An archetype. The control point routes every output through a validator instance.', 'DP-02, DP-07, archetype catalog'],
  ['OD-51', 'Where does the justification record live?', 'In the case state during the process, then in the case record of the leading system.', 'DP-09, AD-12, RA-3']
].map(([id, q, p, a]) => ({ id, q, p, a }));
```

### Markup · index.html

```html
      <section class="sec" id="ods" data-num="3.4" data-name="Decision log">
        <div class="inner">
          <header class="sec-head"><div>
            <div class="meta"><span class="num-tag">3.4</span><span class="pill">OD-01 to OD-51</span></div>
            <h2 class="title">Decision log</h2>
          </div>
          <p class="overview">Every decision on the way, with the question it answered.</p></header>
          <div class="od-tools">
            <input class="od-search" id="od-search" type="search" placeholder="Search, e.g. memory, archetype, retrieval">
            <div id="od-filters" class="od-filters"></div>
          </div>
          <div id="od-list"></div>
        </div>
      </section>
```

### Rendering · index.html

```js
  /* ═════ 3.4 Decision log ═════ */
  const odFilters = ['All', 'Scope', 'Stakeholders', 'Meta-requirements', 'Design principles', 'Architecture'];
  const odMatch = { Scope: /scope|angelov/i, Stakeholders: /stakeholder/i, 'Meta-requirements': /RA-2|meta-req/i, 'Design principles': /design principles|DP-/i, Architecture: /architecture design|architecture decisions|archetype|AD-/i };
  let odF = 'All';
  $('#od-filters').innerHTML = odFilters.map(f => `<button class="od-filter${f === 'All' ? ' active' : ''}" data-f="${f}">${f}</button>`).join('');
  $$('.od-filter').forEach(b => b.onclick = () => { odF = b.dataset.f; $$('.od-filter').forEach(x => x.classList.toggle('active', x === b)); renderODs(); });
  $('#od-search').oninput = renderODs;
  function renderODs() {
    const s = $('#od-search').value.toLowerCase();
    const list = RA.ods.filter(o => (odF === 'All' || odMatch[odF].test(o.a)) && (!s || (o.id + o.q + o.p + o.a).toLowerCase().includes(s)));
    $('#od-list').innerHTML = list.map(o => `<details class="od"><summary><b>${o.id}</b><span>${o.q}</span><i>›</i></summary><div class="od-body">${o.p}<div class="aff">Affects · ${o.a}</div></div></details>`).join('') || '<p class="caption">No decision matches.</p>';
  }
  renderODs();
```

### Styles · ra.css

```css
.od-tools { display:flex; gap:10px; align-items:center; flex-wrap:wrap; margin-bottom:16px; }
.od-filters { display:flex; gap:4px; flex-wrap:wrap; padding:4px; border-radius:999px; background:rgba(255,255,255,.045); border:1px solid rgba(255,255,255,.08); }
.od-search { flex:1; min-width:240px; font-family:inherit; font-size:var(--fs-small); color:var(--mist); background:rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.12); border-radius:999px; padding:10px 18px; box-shadow:inset 0 1px 3px rgba(0,0,0,.25); }
.od-search::placeholder { color:var(--text-muted); }
.od-filter { font-size:var(--fs-micro); font-weight:500; color:var(--text-body); background:none; border:none; border-radius:999px; padding:6px 12px; cursor:pointer; }
.od-filter.active { color:var(--mist); background:linear-gradient(180deg, rgba(255,255,255,.18), rgba(255,255,255,.07)); box-shadow:inset 0 1px 0 rgba(255,255,255,.2); }
.od { border-radius:var(--r-md); margin-bottom:6px; }
.od summary { list-style:none; cursor:pointer; display:grid; grid-template-columns:64px 1fr 20px; gap:12px; align-items:center; padding:12px 16px; }
.od summary::-webkit-details-marker { display:none; }
.od summary b { font-size:var(--fs-micro); color:var(--electric2); letter-spacing:.06em; }
.od summary span { font-size:var(--fs-small); color:var(--mist); line-height:1.4; }
.od summary i { color:var(--text-muted); font-style:normal; transition:transform .2s; }
.od[open] summary i { transform:rotate(90deg); }
.od-body { padding:0 16px 14px 92px; font-size:var(--fs-small); line-height:1.6; }
.od-body .aff { font-size:var(--fs-micro); color:var(--text-muted); margin-top:6px; }
```
