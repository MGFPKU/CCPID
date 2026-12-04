# Approach Table Review Decisions (2026-12-04)

Path-table review round covering (1) approach consolidation, (2) abbreviation/code hygiene, and (3) documentation fixes. Reviewed against IFCMA comparability requirements. Scope as agreed: P0 structural fixes plus deletion of four merged/empty approaches; boundary-clarification items (TRS vs climate CPA, ECR vs CIP, EEZ vs ECM, EEM/EMR/ESA) remain open for a follow-up round.

## 1. Abbreviation collision: CPA

**Decision**: `Cleaner production audit` (清洁生产审核, Reporting requirements) retains code `CPA` (matches "Cleaner Production Audit"). `Climate performance assessment and evaluation` (气候绩效评估考核, Public appraisal rules) is reassigned code `CPE` (Climate Performance Evaluation).

**Why**: Both approaches carried code CPA, and both have live instruments whose IDs embed the code (`CHNREPCPAI01S000`, `CHNPARCPAI01S000`). Duplicate YAML keys in `rules/schema.yaml` made ID generation/validation ambiguous (the later key silently won).

**Actions**:
- `CHNPARCPAI01S000` renamed to `CHNPARCPEI01S000` in CN/EN Government I&C CSVs, cross-references in the four regulatory CSVs, and 57 evidence-log rows.
- schema.yaml `known_codes.approach` updated; abbreviation tables in `approaches_cn.md` / `approaches_en.md` updated.
- Row-height override in `scripts/export_workbooks.py` renamed accordingly.

## 2. Approach deletions (merged or empty)

### 2.1 Mandatory cleaner production audits (EAR) → merged into Cleaner production audit (CPA)
The only instrument (清洁生产审核制度, `CHNREPCPAI01S000`) was already filed under CPA, whose definition explicitly covers enterprises subject to *mandatory* audits under statutory conditions. EAR described the same legal obligation (Cleaner Production Promotion Law) from a different angle, violating the primary-legal-obligation classification rule. EAR deleted from md tables, schema known_codes, Group_Approach_dependencies and allowed_values.

### 2.2 Voluntary carbon market (VCM) → merged into Offset credits (OFC)
The only instrument (全国温室气体自愿减排交易市场 / CCER, `CHNTRAOFCI01S000`) is filed under OFC, whose definition already covers voluntary credit generation, registration and trading plus the offset function within mandatory compliance. VCM deleted; the Voluntary trading systems group is now empty and carries an explanatory note in the md tables (schema keeps the group with an empty approach list).

### 2.3 Demand response compensation (DRC) — deleted
Zero instruments; the definition itself carried the adjudication that no national-level fiscal demand-response compensation scheme exists (电力需求侧管理办法 2023, Articles 19/47). The explanatory note is retained in the Electricity market demand response participation rules (DRM) definition; the deleted-approach cross-reference removed from both DRM definitions. The historical evidence-log entry recording the mistaken DRC draft (`CHNSUBDRCI01S000`, 误建删除) is left untouched as an audit record; the dead row-height override in export_workbooks.py was removed.

### 2.4 Carbon contract for difference (CCD) — deleted
Zero instruments; the only Chinese CfD (新能源可持续发展价格结算机制) is filed under Renewable electricity contract for difference (ECD). CCD was itself an Additional approach with no IFCMA counterpart. May be reinstated if an industrial CfD emerges.

## 3. Documentation fixes

- **EIS row misplacement** in `approaches_cn.md`: Enterprise investment subsidy (企业投资补助) was listed under the Taxes section with a duplicate stub row; moved into Subsidies (matching `approaches_en.md` and schema) and the stub deleted. EIS abbreviation row added to the CN abbreviation table (was missing there).
- **Orphan abbreviation rows removed** from both md abbreviation tables: Technology promotion catalogue (TPC), Citizen code of conduct (COC), Green standard system (GSS), Voluntary procurement guidance (VPG) — none exist in the definition tables or schema.
- **DRM row repositioned** in `approaches_en.md` abbreviation table from the economic-instruments block (after OFC) to the framework-standards block.
- **Curly quotes normalised** in the EN ETS definition.
- Deleted approach names removed from structural translation maps in `scripts/generate_english_from_chinese.py` and `scripts/validate_dataset.py`.

## 4. Noted, deferred

- Group/approach code reuse: group `Voluntary targets` (VTG) and approach `Voluntary recycling target` (VTG) share a code (IDs read `CHNVTGVTG…`). Functional but poor readability; renaming would change a live instrument ID, so deferred.
- One-shot patch scripts (`scripts/_patch_generate_english.py`, `temp/fix_pp_audit.py`) still reference the old `CHNPARCPAI01S000` ID; they are already-applied historical artifacts and were left untouched.
- Approaches sheet shows only approaches with active instruments; approaches whose sole instrument has ended drop off the sheet (current example: Voluntary capacity provision and grid-connection commitments). Confirmed as current design behaviour; revisit if the user prefers an "incl. ended" count.

## 5. Regeneration

Workbooks and validation regenerated via `run_pipeline.py`.

## 6. Follow-up adjudication of the six deferred issues (user review round, 2026-12-04)

The six boundary/design issues documented in `outputs/CCPID_路径表评审_待定问题说明_20261204.docx` were adjudicated as follows (user decisions; all adopt **no ID change, no merge**):

### 6.1 TRS vs CPE boundary (issue 1) — Option A, refined

The boundary is written into both definitions by **core institutional function**, not by upstream/downstream position: **TRS = establishment and decomposition of target responsibility** (目标责任的建立与分解); **CPE = comprehensive evaluation of climate performance and application of results** (气候绩效的综合评价与结果运用). Both definitions cross-reference each other (they are two segments of one assessment chain; a monitoring/assessment step alone does not transfer an instrument out of TRS, and CPE is not confined to result evaluation). Applied to the instruments:

- 中央企业节能环保监督管理制度 (`CHNFRMTRSI04S000`) **stays in TRS**. Checked against SASAC Order No. 41 (中央企业节约能源与生态环境保护监督管理办法): Articles 41/42/45/39/43 establish a formal target responsibility mechanism — enterprises propose term assessment indicator recommendations → SASAC reviews and fixes them in the term business performance responsibility letter → targets decomposed level by level within the enterprise → annual and term-based dual assessment → results incorporated into the business performance evaluation of enterprise leaders. The instrument description and Agent (Detail) were enriched with these elements (CN/EN, evidence-log entries added). SOEs are not governments, so CPE (whose evaluation objects are mainly governments) does not apply.
- 碳排放强度和总量双控制度 (`CHNFRMTRSI02S000`) already cross-references CPE (`CHNPARCPEI01S000`); no further change.

### 6.2 ECR vs CIP boundary (issue 2) — Option A, refined

Cross-references added in both definitions. ECR wording corrected: the instrument does **not** cover all fixed-asset investment projects — it applies only to projects meeting the statutory thresholds (annual comprehensive energy consumption ≥1,000 tce or annual coal consumption ≥1,000 tonnes), i.e. a mandatory access review of projects by energy/carbon intensity. The two regimes are complementary, not nested: one government-invested project passes through CIP climate-factor appraisal at the feasibility-study stage and ECR energy review / carbon evaluation at approval; no containment relation is asserted.

### 6.3 EEZ vs ECM boundary (issue 3) — Option A, refined

EEZ definition reworded to "面向行政区域内各类空间管理单元" (spatial management units within the administrative region) — it is a comprehensive environmental access control framework over spatial units, not a per-ecosystem protection regime. ECM = mandatory protection/restoration regimes for specific ecosystem types with quantified targets. Instruments are attributed by **main operating mechanism**, not by overlap of protected areas; both definitions cross-reference each other (protection obligations for specific ecosystems inside the red line are carried by ECM-type instruments).

### 6.4 EEM / EMR / ESA split rule (issue 4) — Option A, with rule codification

The split rule is now codified: `inputs/classification/classification structure.md` gains mixed-mechanism rule 10 (no mechanical splitting of one management chain; split only on independent, identifiable legal requirements with their own implementation mechanisms, bilingual) and a new section "Energy-related enterprise obligations: EEM / EMR / ESA boundary rules" with the three-layer table (EEM = internal management system and continuous compliance; EMR = metering infrastructure and data quality; ESA = statistics, reporting and audit owed to external parties). The same rule pair was added to `rules/schema.yaml` `mixed_mechanism_rules`. The EEM definition was rewritten per the user's draft; EMR and ESA definitions cross-reference each other and EEM; `CHNFRMEEMI01S000` description now cross-references `CHNFRMEMRI01S000` (GB 17167-2025) for the metering-infrastructure layer (CN/EN, evidence-log entries added).

### 6.5 VTG group/approach code collision (issue 5) — keep codes, comment, correct the record

Codes retained. A comment was added in `rules/schema.yaml` at the group entry (with a pointer at the approach entry) recording the collision as deliberate historical practice and the rule for the future: keep as-is unless a new VTG-group instrument forces a rename, and then rename the **path** code, not the group code.

**Correction to the issue document**: its Option B impact statement said a path-code change would affect "1 active + 1 ended instrument ID". That is wrong — `CHNVTGVCPI01S000` embeds path code VCP, so renaming the VTG path code would change only `CHNVTGVTGI01S000`; only a group-code change would affect both instruments. Recorded here as the operative statement.

### 6.6 Approaches sheet counts and ended-sheet approach column (issue 6) — Option C

- The Approaches sheet now carries **two count columns**: 生效工具数量 / Active instruments and 已终止工具数量 / Ended instruments (option C; the mixed "2（3）" format of option B was rejected). Approaches whose instruments have all ended remain visible with active count 0 (e.g. Voluntary capacity provision and grid-connection commitments, VCP). A legend line under the sheet explains the two count scopes.
- The Ended sheet gains an **Approach column** (路径 / Approach, inserted after Instrument group, column H) in both workbook templates, and `write_ended_sheet()` now fills it from the ended CSVs. The seven curated historical rows in the templates were given best-effort approach values by mechanism-based mapping to the current taxonomy (no historical CSV/evidence source retains these instruments' original approach assignments): 新能源汽车推广应用补贴 → 低碳车辆购置补贴 / Vehicle purchase subsidy; 电动汽车充电基础设施建设奖补 → 低排放设备购置补贴 / Low-emission equipment purchase subsidy; 可再生能源上网电价补贴 → 可再生电力上网电价补贴（FiT） / Renewable electricity feed-in tariff; 风力发电增值税优惠 & 核电增值税优惠 → 增值税优惠 / VAT incentive; 燃料电池汽车示范应用奖补 → 技术应用绩效奖励 / Performance-based technology deployment subsidy; 支持煤炭清洁高效利用专项再贷款 → 央行定向再贷款 / Central bank targeted relending.

### 6.7 Regeneration

Definitions (CN/EN approaches md), classification rules, the two CSV rows (with EN generator pins and evidence-log entries), `export_workbooks.py` (two count columns, ended counting, ended-sheet approach column) and both workbook templates were updated, and the pipeline re-run via `run_pipeline.py`.

## 7. EN alignment to confirmed CN (user decision 2026-12-04: 以中文为准)

The Chinese CSVs were confirmed as authoritative; the English outputs were regenerated to follow them exactly.

**Findings**: a field-level CN-vs-EN comparison found Emission-sector pins in `ROW_TRANSLATIONS` (`scripts/generate_english_from_chinese.py`) that diverged from the confirmed CN values — 27 regulatory rows (end-use product MEPS, lighting, motor, thermal-equipment, plastic-ban and related standards) were pinned to `Industry` in the EN working tree while the CN rows carried the schema-consistent use-stage sector sets (e.g. 能源；工业；建筑), plus one economic row (`CHNADPIDPI01S000`) with Economic sector `C24; C23; D35` against CN `D35`.

**Decision**: all 28 pins corrected to translate the confirmed CN values with CN order preserved (e.g. CHNPRFMELI08S000 → `Transport; Buildings; Industry`, CHNTECBPPI01S000 → `Industry; Waste`, CHNPRFMEEI06S000/19 → `Cross-sectoral`, CHNADPIDPI01S000 → `D35`). The five EN CSVs were regenerated via `generate_english_from_chinese.py` (protected mode); the three ended EN CSVs were verified already consistent with CN (no changes); pipeline re-run via `run_pipeline.py`.

**Verification**: CN/EN emission-sector approach counts now converge — 能源/Energy 36, 工业/Industry 33, 建筑/Buildings 31, 交通/Transport 30, 废弃物/Waste 13, AFOLU 10, 跨部门/Cross-sectoral 37; both overview pages report 116 approaches / 312 instruments; validation 0 errors, 40 warnings (2 pre-existing quantitative-source-missing + 38 non-official source_url, both unchanged by this round).
