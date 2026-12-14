# Inclusion / Exclusion Decisions

Record instrument boundary decisions here, especially when deciding whether a policy text is a policy package, a database instrument, or a subscheme.

For every user-requested data-filling item, record the inclusion gate before filling data:

- Requested item:
- Decision: include / exclude.
- Reason:
- If included: template, classification, and instrument/subscheme boundary.
- If excluded: concise reason to report to the user and any existing row it duplicates, if relevant.

## CHNTRAETSI01S000 - 全国碳排放权交易市场

- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Trading scheme / Emissions trading system.
- Rationale: The national carbon market creates a tradable allowance compliance system for key emitting entities.
- Subscheme decision: split current covered industries into four subscheme rows: power generation, steel, cement, and aluminum smelting. This preserves the parent national ETS row while allowing industry-specific coverage, allocation rules, and compliance data to be filled when available.
- Review flag: confirm whether future compliance-period allocation plans require additional phase or sector-detail subscheme rows.

## CHNTRARECI01S000 - 可再生能源绿色电力证书市场

- Requested item: 可再生能源绿色电力证书市场.
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Trading scheme / Tradable renewable electricity credits, quota or tradable performance standards.
- Rationale: The green electricity certificate system creates tradable certificates for renewable electricity environmental attributes. It is a specific market-based instrument rather than only a policy target or broad strategy.
- Instrument boundary: one parent instrument covering national GEC issuance and trading; no subscheme split in this first pass.

## CHNTRARECI02S000 - 可再生能源电力消纳责任权重制度

- Requested item: 可再生能源电力消纳责任权重制度.
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Trading scheme / Tradable renewable electricity credits, quota or tradable performance standards.
- Rationale: The system establishes mandatory renewable electricity consumption responsibility weights and allows obligated market entities to meet obligations through actual renewable electricity consumption, purchases of excess consumption amounts, or green certificate purchases. It is therefore a specific RPS/quota-style market instrument rather than only a broad renewable-energy target.
- Instrument boundary: one parent instrument covering the national renewable electricity consumption responsibility weight mechanism; no subscheme split in this first pass.

## CHNTRATPSI01S000 - 乘用车企业平均燃料消耗量与新能源汽车积分并行管理办法

- Requested item: 乘用车企业平均燃料消耗量与新能源汽车积分并行管理办法.
- Decision: include as one national-level trading-scheme instrument with two subscheme rows.
- Template: Economic instruments.
- Classification: Trading scheme / Tradable performance standards.
- Rationale: The measure creates a tradable performance-credit compliance system for passenger vehicle firms. CAFC and NEV credits are separately calculated but jointly assessed, and negative-credit compliance can be met through credit carry-forward, transfer, purchase, and the NEV credit-pool mechanism.
- Subscheme decision: parent row `CHNTRATPSI01S000`; CAFC credit subscheme `CHNTRATPSI01S001`; NEV credit subscheme `CHNTRATPSI01S002`.
- Legal-source decision: use the official gov.cn measure text (`https://www.gov.cn/zhengce/2022-11/27/content_5722693.htm`) as the primary Legal document. Keep the 2017 original page, 2020 amendment, 2023 MIIT revision page, and 2025 MIIT 2026-2027 management notice in Other weblinks.
- Latest-revision decision: use the 2025 MIIT notice (`https://www.miit.gov.cn/zwgk/zcwj/wjfb/tz/art/2025/art_c22055da7deb48c397ad16247beaff22.html`) as the latest formal operational revision because it sets 2026-2027 CAFC/NEV credit management rules, including NEV credit ratios of 48% and 58%.
- Review flag: confirm whether official annual disclosures provide transaction volume or transaction value for CAFC/NEV credits; current market-operation value uses a secondary source for 2022 NEV credit transaction value and estimated volume.

## CHNSUBCLGI01S000 - 中期借贷便利（MLF）绿色担保品范围扩容

- Requested item: 中期借贷便利（MLF）绿色担保品范围扩容.
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Concessional loans, loan guarantees and credit support.
- Rationale: The PBOC notice changes central-bank MLF collateral eligibility by accepting AA-or-above green financial bonds and high-quality green loans. This is a specific credit-support / financial-risk-mitigation mechanism, and the IFCMA typology treats concessional loans, loan guarantees, and other financial risk-mitigation mechanisms as subsidies.
- ID decision: use `SUB` for subsidy and `CLG` for concessional loans / loan guarantees / credit support, giving `CHNSUBCLGI01S000`.
- Instrument boundary: one instrument row for the 2018 green-collateral eligibility expansion; no subscheme split in this first pass.
- Review flag: confirm the new credit-support approach label and whether later PBOC collateral rules should be represented as revisions or separate instruments.

## CHNSUBCLGI02S000 - 碳减排支持工具

- Requested item: 碳减排支持工具.
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Concessional loans, loan guarantees and credit support.
- Rationale: The PBOC provides low-cost central-bank funding to eligible financial institutions after they issue qualified carbon-reduction loans. This is a credit-support and concessional-funding mechanism rather than a trading scheme or regulatory performance standard.
- ID decision: use `SUB` for subsidy and `CLG` for concessional loans / loan guarantees / credit support, giving `CHNSUBCLGI02S000`.
- Instrument boundary: one instrument row for the national carbon emission reduction support tool; no subscheme split in this first pass. The eligible project areas are captured as sub-sector/asset details rather than separate subschemes.
- Source/revision decision: use the PBOC carbon emission reduction support tool page as Legal document and record the PBOC 15/01/2026 revision source in Other weblinks. Record the end date as 31/12/2027 and the latest revision date as 15/01/2026.

## CHNSUBCLGI03S000 - 设备更新贷款财政贴息

- Requested item: 设备更新贷款财政贴息.
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Concessional loans, loan guarantees and credit support.
- Rationale: The measure subsidizes interest costs for eligible equipment-renewal loans, reducing financing costs for equipment renewal and technological transformation. This is a concessional-credit/interest-subsidy mechanism rather than a direct regulatory standard or trading scheme.
- ID decision: use `SUB` for subsidy and `CLG` for concessional loans / loan guarantees / credit support, giving `CHNSUBCLGI03S000`.
- Instrument boundary: one instrument row for the national equipment renewal loan fiscal interest subsidy; no subscheme split in this first pass.
- Source/revision decision: use the 2024 gov.cn notice as Legal document and the 2026 gov.cn optimization notice as Other weblinks. User-provided gov.cn PDFs were used to verify the 2024 notice date, the 2026 latest revision date, the 1.5 percentage point optimized interest subsidy rate, the two-year maximum subsidy period, expanded covered fields, and the 31/12/2026 implementation end date.

## CHNSUBESPI01S000 - 退耕还林还草

- Requested item: 退耕还林还草 (Grain for Green / Sloping Land Conversion Program).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments.
- Rationale: A concrete, specific program with its own State Council regulation (《退耕还林条例》, Decree 367, 2002; revised 2016). Compensates farmers for converting sloping/degraded cropland to forest or grassland. GGP contributed >60% of Loess Plateau vegetation NPP growth, shifted the region from carbon source to sink, and contributed >4% of global net green growth area. Mitigation relevance: indirect — primary objectives are erosion control and rural development, but substantial carbon sequestration co-benefit.
- New approach: Ecosystem service payments (ESP) added to the Subsidy group.
- Instrument boundary: one parent instrument covering both 退耕还林 and 退耕还草 under the unified legal framework; no subscheme split in this first pass.
- ID: CHNSUBESPI01S000 = CHN + SUB + ESP + I01 + S000.
- Source decision: legal basis is 《退耕还林条例》(State Council Decree 367). Key operational documents: 2007 State Council notice (国发〔2007〕25号) and 2022 five-agency notice (自然资发〔2022〕191号).
- Review flag: confirm whether 退耕还林 and 退耕还草 should be split into separate subscheme rows; confirm whether 1999 first round and 2014 second round should be one continuous instrument or two phases.

## CHNSUBESPI02S000 - 森林生态效益补偿

- Requested item: 森林生态效益补偿 (Forest Ecological Benefit Compensation).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments.
- Rationale: The Central Fiscal Forest Ecological Benefit Compensation Fund (中央财政森林生态效益补偿基金), established under the Forest Law (Arts. 7, 29), provides per-unit-area payments for ongoing management and protection of nationally designated ecological welfare forests (~1.7 billion mu, ~113 million ha). Payments compensate for logging restrictions and incentivize forest quality maintenance. China's forest vegetation carbon stock is ~7.8 billion tonnes of carbon, with annual net sequestration of ~359 million tonnes CO2. Public benefit forests account for ~67% of national forest stock. Mitigation relevance: direct — carbon sequestration is an explicit ecosystem service, with forest carbon sinks integrated into CCER and carbon ticket pilots.
- Instrument boundary: one parent instrument covering the unified national compensation fund; no subscheme split in this first pass. Separate from NFPP (天然林保护工程) and GGP (退耕还林) — these are three distinct pillars of China's forest ecological protection fiscal architecture, though the NFPP and FEBC are progressively converging under the 2025 Long-term Plan.
- ID: CHNSUBESPI02S000 = CHN + SUB + ESP + I02 + S000.
- Source decision: legal basis is 《森林法》(2019 revision) Arts. 7, 29. Current operative regulation: 财资环〔2024〕159号. Key historical: 财农〔2007〕7号 (2007 fund management rules). National-level public benefit forest delineation: 林资发〔2017〕34号.
- Review flag: confirm mitigation relevance (direct vs indirect); confirm whether state-owned and collective/individual components should be subschemes given different payment rates (10 vs 16 yuan/mu/year).

## CHNSUBESPI03S000 - 草原生态保护补助奖励

- Requested item: 草原生态保护补助奖励 (Grassland Ecological Protection Subsidy and Reward).
- Decision: include as one national-level policy instrument with two subschemes.
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments.
- Rationale: Established by State Council 128th Executive Meeting (2010-10-12), effective 2011. Provides conditional cash payments to herders for grazing bans and grass-livestock balance compliance across 13 provinces, ~38 billion mu of grassland, benefiting 1,200+ million herder households. Cumulative central budget >2,300 billion yuan (2011-2025). Mitigation relevance: indirect but material — China's grasslands cover ~40 billion mu (27.6% of territory); the policy governs grazing intensity on this land, with significant carbon sink implications. However, carbon is not an explicit policy objective (stated goals are "两保一促进": ecology, livestock supply, herder income).
- Subscheme decision: parent row CHNSUBESPI03S000; Grazing Ban Subsidy subscheme CHNSUBESPI03S001 (禁牧补助); Grass-Livestock Balance Reward subscheme CHNSUBESPI03S002 (草畜平衡奖励). The two components have different payment rates (7.5 vs 2.5 yuan/mu/year), different obligations (total prohibition vs stocking rate limits), and mutually exclusive land designations.
- Instrument boundary: separate from 退牧还草 (CHNSUBESPI04S000) — 退牧还草 is an infrastructure/engineering project (fencing, reseeding, sheds), while 草原补奖 is a cash transfer program. The two form a two-pillar grassland protection system. The 2011 policy explicitly transferred feed grain subsidies from 退牧还草 to the new 草原补奖 mechanism.
- ID: CHNSUBESPI03S000 = CHN + SUB + ESP + I03 + S000.
- Source decision: Round 1: 农财发[2011]85号; Round 2: 农办财[2016]10号; Round 3: 财农[2021]82号. Round 4 announced in 2026 Central Document No. 1 for 2026-2030. Use Round 3 guidance as primary legal document.
- Review flag: confirm Round 4 formal guidance once published; confirm whether mitigation relevance should be indirect or direct given grassland carbon sink pilots.

## CHNSUBESPI04S000 - 退牧还草

- Requested item: 退牧还草 (Returning Grazing Land to Grassland).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments.
- Rationale: A major national grassland ecological engineering project (生态建设工程) authorized by State Council 国发〔2002〕19号 and launched March 2003. Constructs fencing, reseeding, artificial forage land, and livestock shed infrastructure across 8 provinces/regions, covering 215 counties and ~1.2 million herder households. Cumulative central investment through 2011: ~209 billion yuan. Mitigation relevance: indirect — primary objectives are combating desertification, watershed protection, and ecological restoration. Carbon sequestration is increasingly recognized (40-60% CO2 sink enhancement in restored alpine grasslands) and grassland carbon trading pilots are active, but carbon was not a founding objective.
- Instrument boundary: one parent instrument covering the unified engineering program; no subscheme split. Distinct from 草原生态保护补助奖励 (CHNSUBESPI03S000) — 退牧还草 funds infrastructure ("hardware"), while 草原补奖 funds cash compensation to herders ("software"). The two were operationally separated in 2011 when feed grain subsidies were transferred from 退牧还草 to the new 草原补奖 mechanism.
- ID: CHNSUBESPI04S000 = CHN + SUB + ESP + I04 + S000.
- Source decision: legal basis is 《草原法》Arts. 35, 42, 46-48. Founding policy: 国发〔2002〕19号. Key operational: 国西办农〔2003〕8号 and 发改西部〔2011〕1856号. Current framework: 国办发〔2021〕7号.
- Review flag: confirm whether the program is still actively funded as a standalone line item or has been fully absorbed into integrated frameworks (三北, 山水林田湖草沙); confirm whether 退牧还草 and 退耕还林还草 (CHNSUBESPI01S000) share the same Grassland Law provisions.

## CHNSUBESPI05S000 - 天然林保护工程

- Requested item: 天然林资源保护工程 / 天然林保护修复 (Natural Forest Protection Program).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments.
- Rationale: One of China's largest conservation investments (cumulative >5,000 billion yuan, 1998-2020). Covers 17 provinces, 56.43 million ha of natural forest. Enforces logging bans, funds forest tending and restoration, resettles displaced forestry workers (675,000 in Phase I). Carbon sequestration explicit from Phase II (target: +416 million tonnes forest carbon sink). Post-2019 transitioned from time-limited "project" (工程) to permanent "system" (制度) under the 2019 System Plan (中办/国办). 2025 Long-term Plan (2021-2035) consolidates budget lines. Mitigation relevance: indirect — primary objectives are ecological disaster prevention, soil/water conservation, biodiversity, and forest industry restructuring. Carbon sequestration was NOT a Phase I objective but became explicit and quantified from Phase II (2011) onward.
- Instrument boundary: one continuous instrument covering all phases (Phase I 2000-2010, Phase II 2011-2020, post-2019 permanent system). The two geographic implementation plans (Upper Yangtze/Yellow River vs. Northeast/Inner Mongolia) are operational subdivisions of the same instrument, not separate instruments. Distinct from 森林生态效益补偿 (FEBC, CHNSUBESPI02S000) — NFPP is an ecological construction project (工程建设) funding operational costs + worker resettlement; FEBC is a compensation system (补偿制度) paying for development opportunity loss on designated public-benefit forests. The two are converging under the 2025 Long-term Plan but remain administratively distinct.
- ID: CHNSUBESPI05S000 = CHN + SUB + ESP + I05 + S000.
- Source decision: highest legal basis is 《森林法》(2019 revision) Art. 32. Authoritative programmatic document: 2019 System Plan (https://www.gov.cn/zhengce/2019-07/23/content_5413850.htm). Key operational: 林天发[2001]180号 (Phase I management rules), 发改西部〔2011〕1856号. Latest: 2025 Long-term Plan (六部门, Feb 2025).
- Review flag: confirm whether the pre-2019 "工程" and post-2019 "制度" should be one continuous instrument or two entries; confirm mitigation relevance given explicit Phase II carbon targets; confirm whether "environment" is correct functioning channel.

## CHNSUBTISI01S000 - 老旧营运船舶报废更新补贴

- Requested item: 老旧营运船舶报废更新补贴 (Old operating ship scrapping and renewal subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy.
- New approach: Trade-in subsidy (TIS) added to the Subsidy group.
- Rationale: Part of China's 大规模设备更新和消费品以旧换新 (Large-scale equipment renewal and consumer goods trade-in) initiative. Provides subsidies to shipping companies for scrapping old operating vessels and purchasing new, more energy-efficient replacements. Mitigation relevance: direct — the policy explicitly targets replacement of high-emission, low-efficiency vessels with modern fuel-efficient ships, reducing fuel consumption and CO2 emissions per tonne-kilometre.
- Instrument boundary: one parent instrument; no subscheme split. Covers both maritime and inland waterway operating ships.
- ID: CHNSUBTISI01S000 = CHN + SUB + TIS + I01 + S000.
- Source decision: key legal basis 交办水〔2024〕60号 (交通运输部、国家发展改革委老旧营运船舶报废更新补贴实施细则). Supporting policy documents include 国发〔2024〕7号 and 发改环资〔2024〕1104号.
- Review flag: confirm subsidy rate structure across vessel types and fuel options (LNG, electric, etc.).

## CHNSUBTISI02S000 - 农业机械报废更新补贴

- Requested item: 农业机械报废更新补贴 (Agricultural machinery scrapping and renewal subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy.
- Rationale: Part of the same 大规模设备更新和消费品以旧换新 initiative. Provides subsidies to farmers and agricultural operators for scrapping old, high-emission agricultural machinery and purchasing new, more efficient replacements. Mitigation relevance: indirect — primary objectives are agricultural modernization, productivity improvement, and safety; fuel efficiency and emission reduction are material co-benefits.
- Instrument boundary: one parent instrument; no subscheme split. Covers tractors, harvesters, planters, and other agricultural machinery categories with differentiated subsidy rates.
- ID: CHNSUBTISI02S000 = CHN + SUB + TIS + I02 + S000.
- Source decision: key legal basis 农办机〔2024〕4号 (农业农村部办公厅、财政部办公厅通知). Also linked to 国发〔2024〕7号 and 发改环资〔2024〕1104号.
- Review flag: confirm whether provincial variation in subsidy rates should be captured as subschemes.

## CHNSUBTISI03S000 - 家电以旧换新补贴

- Requested item: 家电以旧换新补贴 (Home appliances trade-in subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy.
- Rationale: Part of the same 大规模设备更新和消费品以旧换新 initiative. Provides subsidies to households for trading in old, energy-inefficient home appliances and purchasing new, higher-energy-efficiency-grade replacements. Mitigation relevance: indirect — primary objectives are consumer spending stimulation and industrial production support; energy efficiency improvement is a secondary co-benefit achieved through efficiency-grade requirements on new appliances.
- Instrument boundary: one parent instrument; no subscheme split. Covers multiple appliance categories (air conditioners, refrigerators, washing machines, televisions, water heaters, etc.) with differentiated subsidy rates based on energy efficiency grade.
- ID: CHNSUBTISI03S000 = CHN + SUB + TIS + I03 + S000.
- Source decision: key legal basis 商消费发〔2024〕18号 (商务部等13部门通知). Also linked to 国发〔2024〕7号 and related MOFCOM/MOF implementation circulars.
- Review flag: confirm whether energy efficiency grade requirements and subsidy rate differences across appliance categories warrant subscheme splitting.

## CHNSUBTISI04S000 - 老旧营运货车报废并新购补贴

- Requested item: 老旧营运货车报废更新补贴的报废并新购通道（交规划发〔2024〕90号、〔2025〕17号、〔2026〕36号）。
- Decision (24/11/2026, 按 revision suggestions.docx 条目1 修正): include as one national-level policy instrument, reclassified from Vehicle purchase subsidy to Trade-in subsidy; supersedes the former CHNSUBVPSI01S000 structure (见 review/revision_suggestions_response_20261124.md 条目1).
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy（以旧换新补贴）.
- Rationale: 补贴以报废旧车为前提条件并叠加新购补贴（2024年报废国三及以下、2025-2026年报废国三和国四排放标准营运柴油货车，并新购国六或新能源货车，按吨位/轴数/燃料类型分档 2.5-9.5 万元/辆）。报废+新购同时促进旧资产退出与低碳替代，符合 IFCMA Trade-in subsidy 定义（以淘汰旧资产并购置低碳替代品为条件的财政支付），而非单纯的 Vehicle purchase subsidy。
- Instrument boundary (final structure, 24/11/2026): 与 CHNSUBVSSI01S000（仅报废通道）、CHNSUBVPSI05S000（仅新购通道）三分机制；父工具不再包含无报废条件的新购补贴子方案（原 CHNSUBVPSI01S001/S002 删除）。
- ID: CHNSUBTISI04S000 = CHN + SUB + TIS + I04 + S000.
- Source decision: 交规划发〔2024〕90号（交通运输部、财政部，2024-07-30）；交规划发〔2025〕17号（2025-03）；交规划发〔2026〕36号（2026-03）。支持性文件：国发〔2024〕7号、发改环资〔2024〕1104号、交办运〔2024〕44号。URL: https://app.www.gov.cn/govdata/gov/202408/02/517908/article.html.

## CHNSUBVPSI05S000 - 新能源城市冷链配送货车购置补贴

- Requested item: 仅新购新能源城市冷链配送货车通道（原 CHNSUBVPSI01S001）。
- Decision (24/11/2026, 按 revision suggestions.docx 条目1 修正): include as a standalone national-level policy instrument, split from the former CHNSUBVPSI01S000 parent.
- Template: Economic instruments.
- Classification: Subsidy / 低碳车辆购置补贴（Vehicle purchase subsidy）.
- Rationale: 无需报废旧车、仅新购新能源城市冷链配送货车即获 3.5 万元/辆补贴。其补贴条件（无报废前提）与报废并新购通道不同，按一工具一机制原则独立成工具。
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNSUBVPSI05S000 = CHN + SUB + VPS + I05 + S000.
- Source decision: 同 CHNSUBTISI04S000（交规划发〔2024〕90号 / 〔2025〕17号 / 〔2026〕36号）。

## CHNSUBVSSI01S000 - 老旧营运货车提前报废补贴

- Requested item: 老旧营运货车报废更新补贴的仅提前报废通道（交规划发〔2024〕90号、〔2025〕17号、〔2026〕36号）。
- Decision (24/11/2026, 按 revision suggestions.docx 条目1 修正): include as one national-level policy instrument, split by mechanism from the purchase-side instruments CHNSUBTISI04S000 / CHNSUBVPSI05S000.
- Template: Economic instruments.
- Classification: Subsidy / Vehicle scrappage subsidy（车辆报废更新补贴）.
- Rationale: 报废通道以报废为前提、不以购置替代车辆为支付条件（中型1.0-2.5万元/辆、重型1.2-4.5万元/辆，按提前报废年限分档），是独立于购置环节的激励机制；IFCMA 低碳车辆购置补贴（VPS）定义明确"仅报废不置换的计划另行归入车辆报废更新补贴"，故单列为车辆报废更新补贴路径。与船舶（CHNSUBTISI01S000）、农机（CHNSUBTISI02S000）的以旧换新单工具不冲突：其"仅报废"支付为更新费率的变体（新建同型补贴标准的50%），货车报废费率则为独立费率表。
- Instrument boundary: one parent instrument row; no subscheme split (rate bands recorded in the description).
- ID: CHNSUBVSSI01S000 = CHN + SUB + VSS + I01 + S000.
- Source decision: same as CHNSUBTISI04S000 (交规划发〔2024〕90号 / 〔2025〕17号 / 〔2026〕36号).
- Cross-reference: 报废并新购场景的购置补贴另见以旧换新补贴（CHNSUBTISI04S000）；仅新购（无需报废）场景另见 CHNSUBVPSI05S000；三行描述互注。

## CHNSUBTISI05S000 - 汽车报废更新补贴

- Requested item: 汽车报废更新补贴 (Car scrapping and renewal subsidy).
- Decision (24/11/2026, 按 revision suggestions.docx 条目1 修正): include as one national-level policy instrument, reclassified from Vehicle purchase subsidy to Trade-in subsidy.
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy（以旧换新补贴）.
- Rationale: Part of the same 大规模设备更新和消费品以旧换新 initiative. Provides subsidies to individual consumers for scrapping old China III and below fuel passenger cars or pre-2018 NEVs and purchasing new NEVs or fuel-efficient ICE vehicles — 报废旧车是获得补贴的前提条件，同时促进旧车退出与低碳新车替代，符合 IFCMA Trade-in subsidy 定义。Mitigation relevance: direct — explicitly targets high-emission old vehicles for replacement with NEVs or fuel-efficient ICEs, reducing transport sector emissions. 与仅出售旧车不报废的汽车置换更新补贴（CHNSUBVPSI03S000，维持 VPS）区分。
- Instrument boundary: one parent instrument; no subscheme split. 费率沿革：商消费函〔2024〕75号（NEV 1万、燃油 0.7万）→ 商消费函〔2024〕392号（NEV 2万、燃油 1.5万）→ 商办消费函〔2025〕8号（2025年延续定额并扩大旧车范围）→ 商办消费函2025年第467号（2026年改为按新车销售价格比例：NEV 12%、上限2万元/辆；燃油 10%、上限1.5万元/辆）。
- ID: CHNSUBTISI05S000 = CHN + SUB + TIS + I05 + S000.
- Source decision: Primary legal basis is 商消费函〔2024〕75号 (商务部等7部门, 2024-04-24). Rate updated by 商消费函〔2024〕392号 (2024-08-15); continued by 商办消费函〔2025〕8号 (2025-01); 2026 rules 商办消费函2025年第467号 (2025-12-30). URLs: http://www.mofcom.gov.cn/zfxxgk/fdzdgknr/ztfl/gnmygl/art/2024/art_00ec662a1a234fa6878308334ad0d728.html and https://www.mofcom.gov.cn/zfxxgk/gkml/art/2024/art_d4224d2ebd8b4120875bc99963538fbe.html.
- Review flag: confirm whether NEV and ICE subsidy tiers should be tracked as subschemes.

## CHNSUBVPSI03S000 - 汽车置换更新补贴

- Requested item: 汽车置换更新补贴 (Car replacement/swap subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Vehicle purchase subsidy.
- Rationale: Established within the 商消费函〔2024〕392号 framework as a national-level instrument requiring provincial implementation. Individual consumers trading in old vehicles for new ones receive provincial subsidies. While subsidy amounts vary by province, the instrument is defined and authorized at the national level. Mitigation relevance: direct — targets replacement of older vehicles with newer, more efficient or zero-emission models.
- Instrument boundary: one parent instrument for the national framework; no subscheme split. Provincial variations in subsidy rates are implementation details, not separate instruments. Typically NEV replacements receive higher subsidies (1.5-2万) than ICE replacements (0.8-1.5万 depending on engine size).
- ID: CHNSUBVPSI03S000 = CHN + SUB + VPS + I03 + S000.
- Source decision: Legal basis is 商消费函〔2024〕392号 (商务部等7部门, 2024-08-15), which established the national framework and required provinces to set their own subsidy standards. URL: https://www.mofcom.gov.cn/zfxxgk/gkml/art/2024/art_d4224d2ebd8b4120875bc99963538fbe.html.
- Review flag: confirm that provincial variation does not warrant subscheme splitting; confirm whether a central funding mechanism exists.
- Note (24/11/2026): revision suggestions.docx 条目1 确认本工具维持 Vehicle purchase subsidy——仅出售旧车（非报废/永久退出）不满足以旧换新前提，不必归入 Trade-in subsidy。

## CHNSUBTISI06S000 - 新能源城市公交车及动力电池更新补贴

- Requested item: 新能源城市公交车及动力电池更新补贴 (New energy city bus and power battery renewal subsidy).
- Decision (24/11/2026, 按 revision suggestions.docx 条目1 及用户指令「公交车一并修正」): include as one national-level policy instrument, reclassified from Vehicle purchase subsidy to Trade-in subsidy.
- Template: Economic instruments.
- Classification: Subsidy / Trade-in subsidy（以旧换新补贴）.
- Rationale: Part of the same 大规模设备更新和消费品以旧换新 initiative. Provides subsidies to city bus operators for scrapping old (8-year+) buses and purchasing new energy buses, and/or replacing power batteries — 以报废旧公交车或更换动力电池为前提，同时促进旧资产退出与低碳替代，符合以旧换新机制。Mitigation relevance: direct — explicitly promotes zero-emission public transport and battery renewal to maintain NEV fleet performance.
- Instrument boundary: one parent instrument; no subscheme split. The bus renewal (8万/vehicle) and battery replacement (4.2万/vehicle, capped at 50% of new battery price) are two components of the same instrument. 2026年规则（交办运〔2026〕28号）将车龄阈值放宽至2018年底前注册（2024年：2016年底前；2025年：2017年底前）。
- ID: CHNSUBTISI06S000 = CHN + SUB + TIS + I06 + S000.
- Source decision: Primary legal basis is 交运函〔2024〕390号 (交通运输部、财政部, 2024-07-29). Continued by 交办运〔2025〕4号 (2025-02) and 交办运〔2026〕28号 (2026-05). URL: https://www.ndrc.gov.cn/xwdt/ztzl/tddgmsbgxhxfpyjhx/gzdt/202410/t20241031_1394144_ext.html.
- Review flag: confirm whether bus renewal and battery replacement should be separate subschemes given different rates and conditions.

## CHNSUBCHSI01S000 - 北方地区冬季清洁取暖补贴

- Requested item: 北方地区冬季清洁取暖补贴 (Northern winter clean heating subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Clean heating subsidy.
- New approach: Clean heating subsidy (CHS) added to the Subsidy group.
- Rationale: Central fiscal funds (via 大气污染防治资金) subsidise coal-to-clean-heating conversion in northern Chinese cities for both equipment purchase (heat pumps, gas boilers, biomass stoves) and operating costs. Since 2017 the program has covered 88 cities across 4 batches; 204亿元 budgeted for 2025. Mitigation relevance: direct — replacing coal heating with electricity, gas, biomass, or geothermal directly reduces CO2, SO2, NOx, and PM emissions from the buildings sector.
- Instrument boundary: one parent instrument covering the national framework implemented through city-level programs; no subscheme split in this first pass. The program operates as a unified national fiscal transfer mechanism even though individual cities set local subsidy rates and eligible technology menus.
- ID: CHNSUBCHSI01S000 = CHN + SUB + CHS + I01 + S000.
- Source decision: legal basis is 大气污染防治资金管理办法 and annual MOF/MEE joint funding notices. Key policy documents include the central government clean heating planning notices since 2017.
- Review flag: confirm whether different heating technology types (electric, gas, biomass, geothermal) warrant subscheme splitting given different subsidy rates; confirm exact legal statute title for the national framework.

## CHNSUBRTSI01S000 - 废弃电器电子产品回收处理奖补

- Requested item: 废弃电器电子产品回收处理奖补 (Waste electrical and electronic equipment recycling and treatment reward/subsidy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Recycling and treatment subsidy.
- New approach: Recycling and treatment subsidy (RTS) added to the Subsidy group.
- Rationale: 财资环〔2024〕119号 transitioned WEEE recycling funding from a producer-funded scheme to a central budget special fund (专项资金) in 2024, with 75亿元 (2024) and 50亿元 (2025). Supports collection, recycling, and environmentally sound treatment across 5 categories of WEEE. Mitigation relevance: indirect — primary objectives are circular economy and resource efficiency, but the instrument generates material GHG co-benefits through HFC refrigerant recovery (high-GWP substances), avoided landfill methane, and reduced virgin-material energy demand. Per IFCMA scope, mitigation-relevant instruments with indirect climate effects are eligible.
- Instrument boundary: one parent instrument; no subscheme split in this first pass.
- ID: CHNSUBRTSI01S000 = CHN + SUB + RTS + I01 + S000.
- Source decision: primary legal basis is 财资环〔2024〕119号 (财政部、生态环境部). The 2024 reform replaced the earlier producer-funded WEEE disposal fund (废弃电器电子产品处理基金, established 2012) with direct central budget appropriations.
- Review flag: confirm whether the 5 WEEE categories (televisions, refrigerators, washing machines, air conditioners, computers) warrant subscheme splitting; confirm whether the pre-2024 producer-funded fund and the post-2024 central budget special fund should be one continuous instrument or two entries.

## CHNSUBMPSI01S000 - 农机购置与应用补贴（新能源）

- Requested item: 农机购置与应用补贴（新能源）(Agricultural machinery purchase and application subsidy — new energy).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Low-emission machinery purchase subsidy.
- New approach: Low-emission machinery purchase subsidy (MPS) added to the Subsidy group.
- Rationale: 农办机〔2024〕3号/6号, 2024–2026 period. Provides a preferential purchase subsidy rate for new energy agricultural machinery (35% subsidy rate vs. 30% standard rate for conventional machinery, with up to 20% additional uplift for certain categories). Mitigation relevance: direct — explicitly incentivises replacement of diesel agricultural machinery with electric, hybrid, or hydrogen alternatives, directly reducing agricultural sector fuel combustion emissions.
- Instrument boundary: one parent instrument; no subscheme split in this first pass. Distinct from CHNSUBTISI02S000 (农业机械报废更新补贴) which is a trade-in/scrapping subsidy; this instrument is a purchase subsidy specifically incentivising new energy equipment regardless of whether old machinery is scrapped.
- ID: CHNSUBMPSI01S000 = CHN + SUB + MPS + I01 + S000.
- Source decision: primary legal basis is 农办机〔2024〕3号 and 农办机〔2024〕6号 (农业农村部办公厅、财政部办公厅). Part of the broader 农机购置与应用补贴 program (2024–2026) with the new-energy component receiving differentiated preferential rates.
- Review flag: confirm whether the new-energy component is legally a standalone instrument or a preferential rate tier within the general agricultural machinery purchase subsidy; confirm whether conventional and new-energy agricultural machinery subsidies should be tracked as separate instruments or as differentiated rates within one instrument.

## 农田建设补助 — EXCLUDE

- Requested item: 农田建设补助 (Farmland construction subsidy / High-standard farmland construction subsidy).
- Decision: exclude.
- Reason: Primary objectives are food security, agricultural productivity, and farmland infrastructure (irrigation, drainage, field roads, land levelling). Any climate mitigation effect — theoretical soil carbon sequestration or water pumping energy efficiency — is too attenuated and incidental to qualify even as an indirect mitigation-relevant instrument. Including this would open the door to nearly any agricultural infrastructure program. No material, measurable impact on GHG emissions that can be attributed to the instrument's design.

## CHNSUBTDRI02S000 - 县域充换电设施补短板试点

- Requested item: 县域充换电设施补短板试点 (County-level charging and battery-swapping facility pilot to fill gaps).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Technology deployment reward (技术应用推广奖励（以奖代补）).
- Rationale: 财建〔2024〕57号, 2024–2026 pilot program. Central government provides reward funds to selected pilot counties (67 in 2024, 75 in 2025) to build EV charging and battery-swapping infrastructure, up to 4500万元 per county. Requires ≥120kW fast chargers and ≥99% availability, targeting township-level coverage (乡乡全覆盖). Mitigation relevance: direct — builds essential enabling infrastructure for EV adoption in underserved rural areas where private investment in charging has been insufficient.
- Reclassification (2026-11-17): moved from Government I&C / Public investment / Central budget investment to Economic instruments / Subsidy / Technology deployment reward. The operating mechanism is a performance-based fiscal reward: central finance disburses reward funds to pilot counties on a pre-allocate-first, settle-later basis (≥70% advance, then settlement against annual assessment), with three annual reward tiers (1000万/1200万/1500万元) determined by a quantitative deployment/operational indicator (charging pile power utilisation rate) and tiered assessment by provincial NEV penetration — the same 以奖代补 mechanism as the hydrogen comprehensive application pilot (CHNSUBTDRI01S000), not central budget investment in government fixed capital.
- Classification review (2026-11-17): user raised an OECD-definition argument for classifying this instrument as Public investment — public investment is government spending forming fixed capital (including transport and energy infrastructure); subsidies are unrequited payments from government to non-government units; public investment excludes lump-sum transfers; the 2025 implementation notice states central rewards are allocated by local governments to support public charging infrastructure construction, operation, distribution-grid upgrades and energy information management. Reviewed and confirmed Subsidy / Technology deployment reward:
  - IFCMA lists performance-based subsidies as an explicit subsidy form; the pilot's tiered utilisation-rate settlement (先预拨后清算) matches it.
  - Ownership test: charging facilities are built, owned and operated by charging operators (enterprises); 公共充电基础设施 means publicly accessible, not publicly owned. The reward funds are unrequited payments ultimately flowing to non-government units and form enterprise-owned assets — subsidies to firms, not government gross fixed capital formation.
  - The reward is a lump-sum transfer payment (奖补资金 via the energy conservation and emission reduction subsidy fund channel), not the central budget investment project channel (中央预算内投资) that defines the dataset's Public investment approach.
  - Consistency: same 以奖代补 mechanism as CHNSUBTDRI01S000 (hydrogen comprehensive application pilot) and CHNSUBTDRI03S000 (manufacturing new-type technological transformation city pilot).
  - Noted hybrid element: distribution-grid upgrades and energy information management platforms carry some public-infrastructure character. Revisit if future evidence shows the funds predominantly form government-owned assets.
- Instrument boundary: one parent instrument covering the national pilot program; no subscheme split. County-level implementation variation is operational, not structural.
- ID: CHNSUBTDRI02S000 = CHN + SUB + TDR + I02 + S000 (formerly CHNPIVCBII01S000).
- Source decision: primary legal basis is 财建〔2024〕57号 (财政部、工业和信息化部、交通运输部). The pilot was expanded in 2025 with a second cohort of counties.
- Review flag: confirm whether the 2024 and 2025 cohorts should be tracked as phases or as one continuous instrument; confirm whether charging and battery-swapping infrastructure should be separate subschemes.

## CHNSUBTDRI01S000 - 氢能综合应用试点

- Requested item: 氢能综合应用试点 (Hydrogen comprehensive application pilot).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Technology deployment reward (技术应用推广奖励（以奖代补）).
- Rationale: 2026年3月 jointly launched by 工信部、财政部、国家发展改革委. Selects 5 city clusters for a 4-year pilot period, with central government funding up to 16亿元 per cluster. Covers 6 application scenarios: fuel cell vehicles (FCVs), green ammonia/methanol production, hydrogen chemicals, hydrogen metallurgy, hydrogen co-firing in power generation, and innovative applications. Mitigation relevance: direct — targets emission reductions across multiple hard-to-abate sectors (heavy transport, chemicals, steel, power) through hydrogen deployment.
- Reclassification (2026-11-16): moved from Government I&C / Public investment / Government-funded RD&D programmes to Economic instruments / Subsidy / Technology deployment reward. The operating mechanism is a performance-based fiscal reward (以奖代补): funds are tiered against verified deployment outcomes (FCV promotion scale, hydrogen driving mileage, station operation, key component scale application, low-carbon hydrogen supply) and disbursed on a pre-allocate-first, settle-later basis — an unrequited payment to enterprises rather than government spending toward fixed capital or R&D. New approach TDR added under Subsidy in schema and classification docs.
- Instrument boundary: one parent instrument; no subscheme split in this first pass. The 6 application scenarios are captured within the Description and Asset fields rather than as separate subschemes.
- ID: CHNSUBTDRI01S000 = CHN + SUB + TDR + I01 + S000 (formerly CHNPIVRDDI01S000).
- Source decision: primary legal basis is the 2026 joint notice from MIIT/MOF/NDRC establishing the pilot program. The program represents China's flagship hydrogen economy deployment initiative.
- Review flag: confirm whether the 6 application scenarios warrant subscheme splitting given different technologies, sectors, and funding mechanisms; confirm whether the pilot nature (4-year fixed term) and the 5 city clusters imply future phase-based subscheme rows.

## CHNTAXFETI01S000 - 成品油消费税 (Fuel excise tax)

- Requested item: 成品油消费税 (Fuel excise tax).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / Fuel excise tax.
- Rationale: China's fuel excise tax (成品油消费税) is a per-unit excise tax on gasoline, diesel, naphtha, kerosene, fuel oil, and solvent oil consumption under the 消费税暂行条例. It raises the price of fossil fuel consumption relative to alternatives and is the most material carbon-price-equivalent economic instrument in China's tax system. For 2024, fuel excise revenue was approximately 1.6 trillion yuan, with the effective carbon price averaging ~89 yuan/tCO2 for gasoline and ~48 yuan/tCO2 for diesel. Mitigation relevance: direct — the tax explicitly raises the cost of fossil fuel combustion, which is the primary source of GHG emissions.
- Instrument boundary: one parent instrument covering consumption tax on all成品油 categories; no subscheme split. Differential rates across fuel types are captured in Intensity/Details fields.
- ID: CHNTAXFETI01S000 = CHN + TAX + FET + I01 + S000.
- Source decision: legal basis is 《中华人民共和国消费税暂行条例》(State Council Decree 539, 2008 revision) and its implementation rules. Rate schedules are set by MOF/SAT notices.

## CHNTAXDVTI01S000 - 汽车消费税 (Differentiated vehicle tax)

- Requested item: 汽车消费税 (Automobile consumption tax).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / Differentiated vehicle tax.
- New approach: Differentiated vehicle tax (DVT) added to the Tax group.
- Rationale: China's automobile consumption tax (汽车消费税) levies different tax rates based on engine displacement, creating a structural price incentive against large-displacement, high-emission vehicles. Rates range from 1% (≤1.0L) to 40% (>4.0L). The tax is levied on manufacturers/importers at the production/import stage and is distinct from the vehicle purchase tax (车辆购置税) and the annual vehicle and vessel tax (车船税). Mitigation relevance: direct — the tax structure explicitly differentiates by engine displacement, which is strongly correlated with CO2 emissions, creating a price mechanism that discourages high-emission vehicle purchases.
- Instrument boundary: one parent instrument; no subscheme split. The rate tiers by engine displacement are captured within Intensity/Details fields rather than as separate subschemes.
- ID: CHNTAXDVTI01S000 = CHN + TAX + DVT + I01 + S000.
- Source decision: legal basis is 《中华人民共和国消费税暂行条例》(State Council Decree 539, 2008 revision), specifically the automobile (小汽车) tax item schedule. Rate schedules are maintained by MOF/SAT.

## CHNTAXVOTI01S000 - 节能与新能源车船税优惠 (Vehicle ownership tax incentive)

- Requested item: 新能源车船免征车船税 (NEV vehicle and vessel tax exemption) and 节能汽车减半征收车船税 (fuel-efficient vehicle 50% reduction).
- Decision: include as one national-level policy instrument with two subschemes.
- Template: Economic instruments.
- Classification: Tax / Vehicle ownership tax incentive.
- New approach: Vehicle ownership tax incentive (VOT) added to the Tax group.
- Rationale: China's Vehicle and Vessel Tax Law (《中华人民共和国车船税法》, 2011) provides for tax exemptions and reductions for new energy and fuel-efficient vehicles. NEVs (pure electric, fuel cell, plug-in hybrid) receive full exemption from the annual vehicle and vessel tax (车船税). Fuel-efficient passenger cars that achieve fuel consumption below a specified threshold receive a 50% reduction. These are recurring annual tax incentives that reduce the total cost of ownership for low-carbon vehicles. Mitigation relevance: direct — explicitly incentivises ownership and continued operation of low-carbon vehicles through the annual tax system.
- Subscheme decision: parent row CHNTAXVOTI01S000; NEV exemption subscheme CHNTAXVOTI01S001 (新能源车船免征车船税); fuel-efficient vehicle 50% reduction subscheme CHNTAXVOTI01S002 (节能汽车减半征收车船税). The two components have different eligibility criteria (vehicle type vs. fuel consumption threshold) and different incentive levels (100% exemption vs. 50% reduction).
- Instrument boundary: one parent instrument covering vehicle ownership tax incentives for low-carbon vehicles; the basic vehicle and vessel tax rate structure without climate differentiation is excluded from the database.
- ID: CHNTAXVOTI01S000 = CHN + TAX + VOT + I01 + S000.
- Source decision: legal basis is 《中华人民共和国车船税法》Art. 4 (NEV exemption) and Art. 5 (energy-saving vehicle reduction). Implementing regulations in 《中华人民共和国车船税法实施条例》and MOF/SAT/MIIT joint notices.

## CHNTAXVATI01S000 - 合同能源管理项目增值税优惠 (VAT incentive for energy performance contracting)

- Requested item: 合同能源管理项目暂免征收增值税（货物）and 合同能源管理项目免征增值税（服务）.
- Decision: include as one national-level policy instrument merging both the goods and services VAT relief components.
- Template: Economic instruments.
- Classification: Tax / VAT incentive.
- New approach: VAT incentive (VAT) added to the Tax group.
- Rationale: Energy Performance Contracting (EPC) projects are a key delivery mechanism for energy efficiency retrofits in industry and buildings. The VAT incentive removes the tax burden on EPC companies' provision of both goods (equipment) and services (energy management), lowering the cost of energy efficiency projects. This is a mechanism-based approach classification: all VAT incentives for climate-relevant goods and services are grouped under one "VAT incentive" approach regardless of sector. Mitigation relevance: direct — explicitly targets energy efficiency improvement through reducing the tax cost of EPC delivery.
- Instrument boundary: one parent instrument combining both the goods component (暂免征收增值税 for equipment transferred under EPC) and the services component (免征增值税 for energy management services). The two components are legally intertwined as part of the EPC VAT relief framework.
- ID: CHNTAXVATI01S000 = CHN + TAX + VAT + I01 + S000.
- Source decision: legal basis is 财税〔2010〕110号 (MOF/SAT notice on VAT policy for energy performance contracting) and subsequent extensions/supplements.

## CHNTAXVATI02S000 - 资源综合利用产品及劳务增值税即征即退 (VAT refund for resource comprehensive utilization)

- Requested item: 资源综合利用产品及劳务增值税即征即退 (Immediate VAT refund for resource comprehensive utilisation products and services).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / VAT incentive.
- Rationale: The VAT immediate refund (即征即退) mechanism provides refunds of 30%, 50%, 70%, or 100% of VAT paid on products manufactured from recycled or waste materials (e.g., recycled building materials, waste plastics, scrap metals, waste paper, waste rubber). Mitigation relevance: indirect — primary objectives are circular economy and resource efficiency, but the instrument generates material GHG co-benefits through avoided virgin-material energy intensity, avoided landfill methane, and reduced industrial process emissions. The IFCMA scope includes mitigation-relevant instruments even when climate is not the primary objective.
- Instrument boundary: one parent instrument covering all product categories under the unified VAT refund catalogue; no subscheme split. Differentiated refund rates by product category are captured in Intensity/Details fields.
- ID: CHNTAXVATI02S000 = CHN + TAX + VAT + I02 + S000.
- Source decision: legal basis is 财税〔2015〕78号 (MOF/SAT notice on VAT policy for resource comprehensive utilisation products and services) and its updated catalogue.

## CHNTAXVATI03S000 - 有机肥产品免征增值税 (VAT exemption for organic fertiliser products)

- Requested item: 有机肥产品免征增值税 (VAT exemption for organic fertiliser products).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / VAT incentive.
- Rationale: The VAT exemption for organic fertiliser products reduces the cost of organic fertiliser relative to synthetic nitrogen fertilisers, whose production is highly energy-intensive (Haber-Bosch process) and generates substantial N2O emissions during use. By incentivising substitution toward organic fertilisers, the instrument has indirect but material GHG mitigation effects through reduced industrial energy use and agricultural N2O emissions. Mitigation relevance: indirect — primary objective is agricultural sustainability and soil health, but fertiliser substitution generates measurable GHG co-benefits.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNTAXVATI03S000 = CHN + TAX + VAT + I03 + S000.
- Source decision: legal basis is 财税〔2008〕56号 (MOF/SAT notice on VAT exemption for organic fertiliser products).

## CHNTAXVATI04S000 - 海上风力发电增值税即征即退50% (50% VAT refund for offshore wind power)

- Requested item: 海上风力发电增值税即征即退50% (50% VAT immediate refund for offshore wind power).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / VAT incentive.
- Rationale: This instrument provides a 50% VAT immediate refund (即征即退) for offshore wind power generation, reducing the effective VAT burden from 13% to 6.5%. Offshore wind is a high-cost, high-potential renewable energy technology that is central to China's carbon neutrality strategy. The VAT refund improves project economics and investment viability. Mitigation relevance: direct — explicitly targets deployment of zero-emission electricity generation technology.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNTAXVATI04S000 = CHN + TAX + VAT + I04 + S000.
- Source decision: legal basis is MOF/SAT joint notice on VAT policy for offshore wind power.

## CHNTAXEPTI01S000 - 环境保护税 (Environmental protection tax)

- Requested item: 环境保护税 (Environmental protection tax).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / Environmental pollution tax.
- New approach: Environmental pollution tax (EPT) added to the Tax group.
- Rationale: China's environmental protection tax (《中华人民共和国环境保护税法》, 2016-12-25, effective 2018-01-01) taxes air pollutants (1.2-12 yuan/pollution equivalent, with provincial rate-setting), water pollutants (1.4-14 yuan), solid waste (5-1,000 yuan/tonne), and industrial noise. It replaced the old pollutant discharge fee system (排污费). Annual revenue is approximately 200+ billion yuan. Mitigation relevance: indirect — the tax raises the cost of fossil fuel combustion by taxing associated conventional pollutants (SO2, NOx, PM), creating an implicit carbon price signal. While the statutory tax base is pollutant emissions (pollution equivalents) not GHG emissions, the IFCMA scope includes mitigation-relevant instruments with indirect climate effects.
- Instrument boundary: one parent instrument covering the unified national environmental protection tax framework; no subscheme split. Differentiated rates across pollutant categories and provincial variations are captured in Intensity/Details and Jurisdiction fields.
- ID: CHNTAXEPTI01S000 = CHN + TAX + EPT + I01 + S000.
- Source decision: legal basis is 《中华人民共和国环境保护税法》(2016-12-25, Presidential Order No. 61) and its implementing regulations (国务院令第693号).
- Review flag: confirm whether provincial rate variations warrant subscheme splitting; confirm indirect mitigation relevance classification.

## 车船税基准税率 — EXCLUDE

- Requested item: 车船税 (Vehicle and vessel tax, basic rate structure).
- Decision: exclude.
- Reason: The baseline vehicle and vessel tax rate schedule, while differentiated by engine displacement, is a general fiscal revenue instrument predating and structurally separate from climate policy. Only the climate-specific tax incentives (NEV exemption and fuel-efficient vehicle reduction) qualify for inclusion. Including the basic tax structure would over-extend the database scope to general-purpose tax instruments.

## 资源税 — EXCLUDE

- Requested item: 资源税 (Resource tax).
- Decision: exclude.
- Reason: China's resource tax is a fiscal instrument for natural resource extraction revenue distribution with no GHG-related rate differentiation or climate objective. The tax applies to crude oil, natural gas, coal, minerals, and salt based on extraction volume or revenue, not on carbon content or emissions. Its primary purposes are resource conservation and fiscal revenue sharing between central and local governments.

## 中国清洁发展机制基金取得的收入免征企业所得税 — EXCLUDE

- Requested item: 中国清洁发展机制基金取得的收入免征企业所得税 (CIT exemption for China CDM Fund income).
- Decision: exclude.
- Reason: This CIT exemption applies to one specific government-affiliated fund's own income, not to firms or individuals undertaking mitigation activities. The affected agent is the CDM Fund itself — an internal fiscal treatment rather than a behavioral incentive. The China CDM Fund's grant/loan disbursement activities could be a separate public-finance instrument, but the CIT exemption for the fund's own balance sheet is an administrative tax treatment, not a policy instrument.

## 实施清洁发展机制项目减免企业所得税 — EXCLUDE

- Requested item: 实施清洁发展机制项目减免企业所得税 (CIT reduction/exemption for implementing CDM projects).
- Decision: exclude.
- Reason: This CIT incentive for CDM project CER revenue was active during the Kyoto Protocol era. China's last new CDM projects were registered before 2013, and the CDM Executive Board has not registered new Chinese projects since. China has transitioned to the domestic CCER voluntary carbon market. The policy is effectively ended. If evidence surfaces that it remains in force, re-evaluate.

## CHNTAXCITI01S000 - 节能服务公司实施合同能源管理项目的所得定期减免企业所得税 (CIT incentive for energy performance contracting)

- Requested item: 节能服务公司实施合同能源管理项目的所得定期减免企业所得税 (Periodic CIT reduction/exemption for income from energy performance contracting projects by ESCOs).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / CIT incentive.
- Rationale: ESCOs implementing EPC projects receive a 3+3 tax holiday (first 3 years CIT-exempt, next 3 years half-rate) on project income. EPC is the primary delivery mechanism for industrial and building energy efficiency retrofits in China. By reducing the tax cost of ESCO operations, the instrument directly incentivises energy efficiency improvement. Mitigation relevance: Direct — explicitly targets energy consumption reduction through the EPC delivery model.
- Instrument boundary: one parent instrument; no subscheme split. This is the CIT counterpart to the existing EPC VAT incentive (CHNTAXVATI01S000) — distinct tax type, different mechanism (income exemption vs. VAT relief).
- ID: CHNTAXCITI01S000 = CHN + TAX + CIT + I01 + S000.
- Legal basis: Enterprise Income Tax Law Art. 27; Implementation Regulations Art. 88; 财税〔2010〕110号; 国家税务总局 国家发展改革委公告2013年第77号.

## CHNTAXCITI02S000 - 环境保护、节能节水项目企业所得税优惠 (CIT incentive for environmental protection, energy-saving and water-saving projects)

- Requested item: 环境保护、节能节水项目企业所得税优惠 (CIT incentives for environmental protection, energy-saving and water-saving projects).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / CIT incentive.
- Rationale: Qualifying environmental protection, energy-saving, and water-saving projects receive a 3+3 tax holiday (first 3 years CIT-exempt, next 3 years half-rate) on project income, starting from the first revenue-generating year. Energy-saving projects directly reduce fossil fuel consumption and associated GHG emissions. Environmental protection projects (e.g., wastewater treatment) have indirect mitigation co-benefits. The instrument operates through a defined project catalogue that determines eligibility.
- Mitigation relevance: Direct — energy-saving projects explicitly reduce energy consumption and GHG emissions.
- Instrument boundary: one parent instrument covering all project categories under the unified catalogue; no subscheme split. Differentiated project categories captured in Asset/Details fields.
- ID: CHNTAXCITI02S000 = CHN + TAX + CIT + I02 + S000.
- Legal basis: Enterprise Income Tax Law Art. 27; Implementation Regulations Art. 88; 财税〔2009〕59号; 国家税务总局公告2012年第30号; 财政部等公告2021年第36号 (updated catalogue).

## CHNTAXCITI03S000 - 环境保护、节能节水专用设备投资额抵免企业所得税 (CIT credit for investment in special equipment for environmental protection, energy-saving and water-saving)

- Requested item: 环境保护、节能节水专用设备投资额抵免企业所得税 (CIT credit for investment in special equipment for environmental protection, energy-saving and water-saving).
- Decision: include as one national-level policy instrument, separate from CHNTAXCITI02S000.
- Template: Economic instruments.
- Classification: Tax / CIT incentive.
- Rationale: Enterprises purchasing qualifying special equipment for environmental protection, energy-saving, or water-saving purposes may credit 10% of the equipment purchase price against their CIT payable in the current year. Any excess credit may be carried forward for up to five years. This is a different mechanism from CHNTAXCITI02S000 — CITI02 exempts project operating income (income-based), while CITI03 credits equipment capital expenditure (investment-based). Different economic channel, different compliance calculation, independent legal basis.
- Instrument boundary: one parent instrument; no subscheme split. Equipment categories across EP, energy-saving, and water-saving covered as one instrument with differentiation in Asset/Details.
- ID: CHNTAXCITI03S000 = CHN + TAX + CIT + I03 + S000.
- Legal basis: Enterprise Income Tax Law Art. 34; Implementation Regulations Art. 100; 财税〔2008〕48号; 财税〔2017〕71号; 财政部等公告2021年第36号 (updated equipment catalogue).

## CHNTAXCITI04S000 - 环境保护、节能节水专用设备数字化智能化改造投资抵免企业所得税 (CIT credit for digital and intelligent transformation of EP/energy/water-saving special equipment)

- Requested item: 环境保护、节能节水专用设备数字化智能化改造投资抵免企业所得税 (CIT credit for digital and intelligent transformation investment in EP/energy/water-saving special equipment).
- Decision: include as one national-level policy instrument, separate from CHNTAXCITI03S000.
- Template: Economic instruments.
- Classification: Tax / CIT incentive.
- Rationale: This instrument provides a 10% CIT credit for investment in digital and intelligent retrofitting of existing special equipment for environmental protection, energy-saving, and water-saving purposes. It is independently issued with a distinct legal basis from CHNTAXCITI03S000, covers a different eligible expenditure type (digital/intelligent retrofit of existing equipment vs. purchase of new equipment), and has a different policy timeline. The separation mirrors the dataset's approach for distinct VAT incentive instruments that share the same approach but have independent legal bases.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNTAXCITI04S000 = CHN + TAX + CIT + I04 + S000.
- Legal basis: Enterprise Income Tax Law Art. 34; Implementation Regulations Art. 100; 财政部 税务总局公告2024年第9号.

## CHNTAXCITI05S000 - 资源综合利用企业所得税优惠 (CIT incentive for comprehensive resource utilization)

- Requested item: 资源综合利用企业所得税优惠 (CIT incentives for comprehensive resource utilization).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Tax / CIT incentive.
- Rationale: Income from products manufactured using qualifying comprehensive-resource-utilization inputs (waste materials, residues, co-associated minerals, etc.) is taxed at a reduced rate — only 90% of the income is included in taxable income. This is the CIT counterpart to the existing VAT immediate-refund instrument (CHNTAXVATI02S000), but uses a different mechanism (taxable income reduction vs. VAT refund). Mitigation relevance: Indirect — primary objective is circular economy and resource efficiency, but the instrument generates material GHG co-benefits through avoided virgin-material production energy intensity and avoided landfill methane.
- Instrument boundary: one parent instrument covering all resource categories under the unified catalogue; no subscheme split.
- ID: CHNTAXCITI05S000 = CHN + TAX + CIT + I05 + S000.
- Legal basis: Enterprise Income Tax Law Art. 33; Implementation Regulations Art. 99; 财税〔2008〕47号; 财税〔2008〕117号; 财政部等公告2021年第36号 (updated catalogue).

## 滴灌产品免征增值税 — EXCLUDE

- Requested item: 滴灌产品免征增值税 (VAT exemption for drip irrigation products).
- Decision: exclude.
- Reason: While drip irrigation improves agricultural water efficiency and may indirectly reduce energy use for water pumping, the primary objective is water conservation, not GHG mitigation. The carbon benefit pathway is too attenuated — agricultural water pumping energy represents a tiny fraction of emissions, and water efficiency does not reliably translate to measurable GHG reductions. Including water-saving agricultural equipment would open the door to nearly any resource-efficiency tax incentive.

## CHNADPIDPI01S000 - 高耗能行业阶梯电价制度 (差别电价)

- Requested item: 高耗能行业阶梯电价制度 (Industrial differentiated electricity pricing / Differential electricity pricing for energy-intensive industries).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Administered price / Industrial differentiated electricity pricing.
- Rationale: NDRC policy (发改价格〔2004〕1383号, improved by 国办发〔2006〕77号 and subsequent notices) imposes per-kWh surcharges on electricity consumed by energy-intensive industries based on enterprise classification (permitted/encouraged, restricted, or eliminated). Initially covering 6 industries (electrolytic aluminum, ferroalloy, calcium carbide, caustic soda, cement, steel), expanded to 8 in 2006 (adding yellow phosphorus, zinc smelting). Restricted-class enterprises pay 0.05 yuan/kWh surcharge; eliminated-class enterprises pay 0.20 yuan/kWh surcharge (further raised in 2010 to 0.10 and 0.30 yuan/kWh respectively). Mitigation relevance: direct — the price incentive explicitly penalises excessive industrial electricity consumption, which is the largest driver of China's indirect energy-related GHG emissions.
- New approach: Industrial differentiated electricity pricing (IDP) added under the new Administered price (ADP) group.
- Instrument boundary: one parent instrument covering all covered energy-intensive industries under the unified national framework; no subscheme split in this first pass. Differentiated rates by enterprise category are captured in Intensity/Details.
- ID: CHNADPIDPI01S000 = CHN + ADP + IDP + I01 + S000.
- Source decision: primary legal basis is 发改价格〔2004〕1383号 (NDRC notice on differential electricity pricing pilot for high energy-consuming industries), with subsequent strengthening under 国办发〔2006〕77号, 发改价格〔2010〕978号, and the 2024-2025 energy conservation and carbon reduction action plan (节能降碳行动方案).
- Review flag: confirm whether the 8 industry categories warrant subscheme splitting given different electricity consumption profiles; confirm exact current surcharge rates per enterprise category.

## CHNADPRITI01S000 - 居民阶梯电价

- Requested item: 居民阶梯电价 (Residential increasing-block electricity pricing).
- Decision: include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Administered price / Residential increasing-block pricing.
- Rationale: NDRC 发改价格〔2011〕2617号 established a three-tier increasing-block tariff for residential electricity consumption. Tier 1 covers 80% of residential users' monthly consumption at a low base rate; Tier 2 covers 80-95% with a surcharge of at least 0.05 yuan/kWh; Tier 3 covers consumption above the 95th percentile with a surcharge of approximately 0.30 yuan/kWh (roughly 1.5× the Tier 2 rate). The marginal price incentive discourages excessive residential electricity consumption. Mitigation relevance: indirect — primary objectives are social equity (basic energy needs affordability) and demand-side management; household electricity conservation provides a secondary but material emissions reduction co-benefit.
- New approach: Residential increasing-block pricing (RIT) added under the new Administered price (ADP) group.
- Instrument boundary: one parent instrument; no subscheme split. Provincial implementation variation (different tier thresholds and rates) is captured as jurisdictional implementation, not separate instruments.
- ID: CHNADPRITI01S000 = CHN + ADP + RIT + I01 + S000.
- Source decision: primary legal basis is 发改价格〔2011〕2617号 (NDRC Guiding Opinions on Trial Implementation of Increasing-block Electricity Pricing for Residential Electricity Consumption). Framework refined by 发改价格〔2013〕2523号.
- Review flag: confirm whether provincial tier thresholds and rates warrant subscheme splitting; confirm whether 2026 rates remain consistent with 2011 framework.

## CHNADPCPMI01S000 - 发电侧容量电价机制

- Requested item: 发电侧容量电价机制 (Generation-side capacity pricing mechanism).
- Decision: include as one national-level policy instrument with four subschemes.
- Template: Economic instruments.
- Classification: Administered price / Capacity pricing mechanism.
- Rationale: China's generation-side capacity pricing reform establishes a two-part tariff (energy price + capacity price) to remunerate generators for available capacity separate from energy delivered. Four technology types are covered under two distinct legal bases with different effective dates, rate structures, and eligibility criteria.
- Subscheme decision: parent row CHNADPCPMI01S000; Coal-fired capacity pricing subscheme CHNADPCPMI01S001 (煤电容量电价, 发改价格〔2023〕1501号, effective 2024-01-01); Gas-fired capacity pricing subscheme CHNADPCPMI01S002 (天然气发电容量电价, 发改价格〔2026〕114号, effective 2026); New-type energy storage capacity compensation subscheme CHNADPCPMI01S003 (新型储能容量补偿, 发改价格〔2026〕114号); Pumped hydro storage capacity pricing subscheme CHNADPCPMI01S004 (抽水蓄能容量电价, 发改价格〔2026〕114号). The four technologies have different rate-setting methodologies: coal uses a national uniform fixed-cost standard with recovery ratio; gas is set by provincial authorities; storage is anchored to the coal benchmark with a duration-based conversion factor; pumped hydro uses a cost-of-service model differentiated by project vintage.
- Instrument boundary: one parent instrument covering the national generation-side capacity pricing framework; four subschemes split by technology type and legal basis.
- ID: CHNADPCPMI01S000 = CHN + ADP + CPM + I01 + S000.
- Source decision: coal capacity pricing established by 发改价格〔2023〕1501号 (NDRC/NEA, 2023-11-08). Gas, storage, and pumped hydro added by 发改价格〔2026〕114号 (NDRC/NEA, 2026-01-27).
- Review flag: confirm mitigation effect classification per subscheme; confirm whether provincial gas capacity pricing implementation warrants further subscheme splitting; confirm whether the post-spot-market reliable capacity compensation mechanism transition should be captured as a future revision.

## CHNPPCGPPI01S000 - 节能产品政府采购

- Requested item: 节能产品政府采购 (Energy-saving products government procurement).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public procurement / Green public procurement.
- Rationale: 财库〔2004〕185号 (MOF/NDRC, 2004-12-17) established China's first mandatory government procurement list for energy-saving products. Government agencies at all levels must prioritise or exclusively purchase products certified under the energy-saving product certification system when making procurement decisions within the listed categories. The procurement list covers energy-consuming products including air conditioners, lighting, computers, printers, monitors, transformers, electric motors, and water pumps. Mitigation relevance: direct — explicit statutory objective of reducing government energy consumption and associated GHG emissions through procurement market power.
- Instrument boundary: one parent instrument; no subscheme split. The product categories covered by the procurement list are captured in Asset/Details.
- ID: CHNPPCGPPI01S000 = CHN + PPC + GPP + I01 + S000.
- Source decision: primary legal basis is 财库〔2004〕185号 (MOF/NDRC Opinions on Implementing Government Procurement of Energy-Saving Products). The procurement list is updated periodically; current framework under 财库〔2019〕9号 (MOF notice on adjusting the energy-saving product government procurement list mechanism).
- Review flag: confirm whether the 2019 reform (财库〔2019〕9号) changed the legal status from a mandatory list to a category-based procurement preference mechanism; confirm current list revision date.

## CHNPPCGPPI02S000 - 环境标志产品政府采购

- Requested item: 环境标志产品政府采购 (Environmental labeling products government procurement).
- Decision: include as one national-level policy instrument, separate from CHNPPCGPPI01S000.
- Template: Government investment and procurement.
- Classification: Public procurement / Green public procurement.
- Rationale: 财库〔2006〕90号 (MOF/SEPA, 2006-10-24) established a parallel mandatory government procurement list for products certified under China's Environmental Labeling (十环认证) program. While CHNPPCGPPI01S000 targets energy efficiency specifically, this instrument targets broader environmental criteria (hazardous substance limits, recyclability, production process environmental management). The two lists have partially overlapping but distinct product categories and certification requirements. Mitigation relevance: indirect — primary objectives are pollution prevention and resource conservation; climate mitigation is a co-benefit through lifecycle environmental performance standards that include energy efficiency components.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNPPCGPPI02S000 = CHN + PPC + GPP + I02 + S000.
- Source decision: primary legal basis is 财库〔2006〕90号 (MOF/SEPA Opinions on Implementing Government Procurement of Environmental Labeling Products).
- Review flag: confirm whether the environmental labeling procurement list has been consolidated with the energy-saving list under a unified green procurement framework; confirm current list revision date.

## CHNPPCGPPI03S000 - 新能源汽车政府采购

- Requested item: 新能源汽车政府采购 (New energy vehicles government procurement).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public procurement / Green public procurement.
- Rationale: This instrument mandates government fleet procurement quotas for new energy vehicles (BEVs, PHEVs, FCEVs). Central and local government agencies are required to meet specified NEV procurement proportions when replacing or expanding official vehicle fleets. The policy uses government procurement market power to build NEV demand at scale, support domestic manufacturing, and reduce transport sector emissions from public-sector operations. Mitigation relevance: direct — explicitly replaces ICE official vehicles with zero-emission alternatives.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNPPCGPPI03S000 = CHN + PPC + GPP + I03 + S000.
- Source decision: primary legal basis to be confirmed — key documents include MOF/NDRC/MIIT joint notices on government NEV procurement quotas. Framework linked to State Council NEV development plan (新能源汽车产业发展规划 2021-2035).
- Review flag: confirm exact legal statute and procurement quota percentages for central vs. local government fleets; confirm whether public service vehicles (buses, sanitation, logistics) are covered under this instrument or separate mandates.

## CHNPPCGPPI04S000 - 绿色建筑和绿色建材政府采购

- Requested item: 绿色建筑和绿色建材政府采购 (Green building and green building materials government procurement).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public procurement / Green public procurement.
- Rationale: 财库〔2020〕31号 (MOF/MOHURD, 2020-10-13) launched a pilot program requiring government-funded construction projects to use green building materials and meet green building standards. Initially piloted in 6 cities (Nanjing, Hangzhou, Shaoxing, Huzhou, Qingdao, Foshan), subsequently expanded. Government procurement of construction services is conditioned on meeting specified green building standards (e.g., GB/T 50378) and using materials with green certification. Mitigation relevance: direct — buildings sector accounts for ~20% of China's carbon emissions; mandatory green procurement standards for government construction directly reduce operational and embodied carbon.
- Instrument boundary: one parent instrument; no subscheme split in this first pass. The pilot-to-national rollout transition is captured as a single continuous instrument.
- ID: CHNPPCGPPI04S000 = CHN + PPC + GPP + I04 + S000.
- Source decision: primary legal basis is 财库〔2020〕31号 (MOF/MOHURD Notice on Pilot Work for Government Procurement Supporting Green Building Materials to Promote Building Quality Improvement). Subsequent expansion notices to be added as Other weblinks.
- Review flag: confirm whether the pilot has been formally converted to a national-level mandate; confirm exact criteria for green building material certification; confirm whether operational carbon and embodied carbon are both addressed.

## CHNPPCGPPI05S000 - 绿色数据中心政府采购

- Requested item: 绿色数据中心政府采购 (Green data center government procurement).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public procurement / Green public procurement.
- Rationale: This instrument mandates green certification and energy efficiency standards for government-procured data center services and infrastructure. Government agencies are required to prioritise or exclusively select data center service providers meeting specified PUE thresholds and green certification standards. With government digital transformation driving rapid growth in public-sector data center demand, procurement-based energy efficiency requirements directly reduce ICT sector electricity consumption. Mitigation relevance: direct — explicitly imposes energy efficiency requirements on government data center procurement.
- Instrument boundary: one parent instrument; no subscheme split.
- ID: CHNPPCGPPI05S000 = CHN + PPC + GPP + I05 + S000.
- Source decision: primary legal basis to be confirmed — key sources include MIIT/NDRC/MOE joint guidance on green data center development and MOF procurement circulars specifying data center green certification requirements for government cloud service procurement.
- Review flag: confirm exact legal statute and PUE/energy efficiency thresholds; confirm whether this is a standalone procurement instrument or part of a broader green ICT procurement framework.

## CHNPIVCBII02S000 - 节能降碳中央预算内投资专项

- Requested item: 节能降碳中央预算内投资专项 (Energy Conservation and Carbon Reduction Central Budget Investment Special).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public investment / Central budget investment.
- Rationale: 发改环资规〔2025〕1228号 (NDRC, 2025-09-19, 5-year validity) supports six categories of investment projects: (1) key industry energy-saving and carbon-reduction retrofit; (2) coal consumption clean substitution; (3) circular economy for carbon reduction; (4) low/zero/negative-carbon demonstration; (5) carbon peak/neutrality capacity building; (6) other CPC/State Council assignments. The instrument name explicitly includes 降碳 (carbon reduction) and support areas directly target GHG mitigation through CCUS, zero-carbon pilots, coal substitution, and carbon accounting infrastructure. Mitigation relevance: direct — 降碳 is an explicit statutory objective of the instrument.
- New approach: none — fits under existing Central budget investment (CBI).
- Instrument boundary: one parent instrument covering all six support directions under the unified management rules; no subscheme split in this first pass.
- ID: CHNPIVCBII02S000 = CHN + PIV + CBI + I02 + S000.
- Source decision: primary legal basis is 发改环资规〔2025〕1228号 (NDRC Notice on Issuing the Administrative Measures for the Energy Conservation and Carbon Reduction Central Budget Investment Special). Replaces 发改环资规〔2024〕338号.
- Review flag: confirm whether the six support directions warrant subscheme splitting given different funding ratios (20% for four categories, 60-80% for capacity building) and asset types; confirm annual budget/expenditure figures.

## CHNPIVCBII05S000 - 生态保护修复中央预算内投资专项

- Requested item: 生态保护修复中央预算内投资专项 (Ecological Protection and Restoration Central Budget Investment Special).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public investment / Ecosystem restoration investment.
- New approach: Central budget investment (CBI) added under the Public investment group.
- Rationale: 发改农经〔2026〕713号 (NDRC, 2026-05-21, 5-year validity) supports four categories: (1) key regional ecological protection and restoration (afforestation, degraded grassland restoration, desertification control); (2) key ecological resource protection (forest/grassland fire prevention, national reserve forest, pest control); (3) nature reserve and wildlife protection (national parks, wetland restoration); (4) forestry law enforcement capacity building. Mitigation relevance: indirect — primary objectives are ecosystem protection, biodiversity conservation, and land degradation control; carbon sequestration is a substantial co-benefit. Precedent: 退耕还林还草 (CHNSUBESPI01S000), 天然林保护工程 (CHNSUBESPI05S000), and 森林生态效益补偿 (CHNSUBESPI02S000) were all included with carbon sink co-benefits even when not the primary stated objective. This instrument differs from those in being a Public investment program (infrastructure/project funding) rather than a Subsidy transfer.
- Instrument boundary: one parent instrument covering all four support categories; no subscheme split in this first pass.
- ID: CHNPIVCBII05S000 = CHN + PIV + CBI + I01 + S000.
- Source decision: primary legal basis is 发改农经〔2026〕713号 (NDRC Notice on Issuing the Administrative Measures for the Ecological Protection and Restoration Field Central Budget Investment Special). Replaces 发改农经规〔2024〕590号. Note: the predecessor 发改农经规〔2024〕590号 had already abolished and absorbed the former 农业绿色发展中央预算内投资专项管理办法 (2021).
- Review flag: confirm whether carbon sequestration is explicitly mentioned as an objective in the document text; confirm whether the four support categories warrant subscheme splitting given different regional funding ratios; confirm annual budget/expenditure.

## CHNPIVCBII03S000 - 铁路专项中央预算内投资

- Requested item: 铁路项目中央预算内投资专项 (Railway Project Central Budget Investment Special).
- Decision: include as one national-level policy instrument.
- Template: Government investment and procurement.
- Classification: Public investment / Central budget investment.
- Rationale: 发改基础规〔2025〕1516号 (NDRC, 2025-11-27, valid until 2030-12-31) provides central budget capital injections for trunk railways and intercity railways. Railways are a core low-carbon transport mode — modal shift from road and air to rail reduces GHG emissions per passenger-km and tonne-km. The IFCMA paper explicitly includes government spending on public transport and low-carbon mobility under public investment. Mitigation relevance: indirect — primary objectives are transport connectivity, economic development, and national defence; GHG reduction is a co-benefit of modal shift rather than a stated objective of the investment rules. Precedent: 县域充换电设施补短板试点 (CHNPIVCBII01S000) was included under the same approach as low-carbon transport infrastructure.
- Instrument boundary: one parent instrument covering trunk railways and intercity railways under the unified management rules; no subscheme split in this first pass.
- ID: CHNPIVCBII03S000 = CHN + PIV + CBI + I03 + S000.
- Source decision: primary legal basis is 发改基础规〔2025〕1516号 (NDRC Notice on Issuing the Administrative Measures for the Railway Special Central Budget Investment). Replaces 发改基础规〔2023〕1761号.
- Review flag: confirm whether the document mentions climate, green, or low-carbon objectives explicitly; confirm whether trunk railways and intercity railways warrant subscheme splitting given different funding ratios; confirm annual budget/expenditure figures.

## CHNFRMEPMI01S000 - 公共机构节能管理框架

- Requested item: 公共机构节能管理框架 (Energy performance management framework for public institutions).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Framework regulation / Energy performance management framework for public institutions.
- New approach: Energy performance management framework for public institutions (EPM) added to the Framework regulation group.
- Rationale: 《公共机构节能条例》(State Council Decree 531, 2008; revised 2017) establishes a mandatory governance framework for the ~1.7 million public institutions (国家机关、事业单位、团体组织) funded by public finance. It requires energy consumption quota management, energy metering/statistics/reporting, periodic energy audits (7 audit items), and energy conservation target responsibility with performance evaluation tied to officials' performance appraisal. The regulation is a framework regulation rather than a performance standard because it establishes governance processes and institutional arrangements (planning—quota—audit—evaluation) without prescribing specific energy performance thresholds (e.g., kWh/m² caps), which are set by provincial and sectoral subsidiary rules. Although the regulated entities are public institutions, the mechanism is regulatory (mandatory quotas, audits, targets, sanctions), not government investment or procurement. Mitigation relevance: direct — public institutions account for ~5% of national building energy consumption; the regulation's explicit objective is energy conservation and emission reduction, and the 14th Five-Year Plan for Public Institution Energy and Resource Conservation sets binding targets including 5% reduction in energy consumption per unit building area and 7% reduction in carbon emissions per unit building area during 2021-2025.
- Instrument boundary: one parent instrument covering the unified national regulatory framework; no subscheme split in this first pass. Provincial and sectoral subsidiary quota rules are captured as implementing details, not separate instruments.
- ID: CHNFRMEPMI01S000 = CHN + FRM + EPM + I01 + S000.
- Source decision: primary legal basis is 《公共机构节能条例》(State Council Decree 531, 2008; revised by Decree 676, 2017-03-01). Key supporting: 《"十四五"公共机构节约能源资源工作规划》(国管局/发改委, 2021); 《公共机构能源审计管理暂行办法》(国管局/发改委, 2016).
- Review flag: confirm whether the 2026 15th Five-Year Plan successor document has been issued; confirm exact energy consumption and carbon emission data for public institutions nationally; confirm whether the 2017 revision was purely technical (no substantive changes to key provisions).

## CHNTECODSI01S000 - 消耗臭氧层物质管理条例

- Requested item: 消耗臭氧层物质管理条例 (Regulation on the Administration of Ozone-Depleting Substances).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Bans and phase-outs of ozone-depleting substances.
- New approach: Bans and phase-outs of ozone-depleting substances (ODS) added to the Technology standard group.
- Rationale: 《消耗臭氧层物质管理条例》(State Council Decree No. 573, 2010; revised 2018; revised 2023 by Decree No. 770) establishes a systematic control framework for ODS and HFCs production, sale, use, import and export. It implements China's obligations under the Montreal Protocol. The 2023 revision expanded coverage to HFCs to implement the Kigali Amendment. It is classified as a Technology standard rather than a Performance standard because it bans or phases out specific substances rather than prescribing performance thresholds. Mitigation relevance: indirect — many ODS are also potent GHGs (e.g., CFC-12 has GWP ~10,200), and their phase-out has generated substantial climate co-benefits, but the regulation's primary objective is ozone layer protection.
- Instrument boundary: one parent instrument covering the unified national ODS/HFC regulatory framework; no subscheme split.
- ID: CHNTECODSI01S000 = CHN + TEC + ODS + I01 + S000.
- Source decision: primary legal basis is 《消耗臭氧层物质管理条例》(State Council Decree No. 573, 2010; revised 2018; second revision by Decree No. 770, effective 2024-03-01). Key supporting: 《中国受控消耗臭氧层物质清单》.
- Review flag: confirm annual ODS/HFC production and consumption quota data; confirm total emission reduction attributable to ODS phase-out in China.

## CHNTECHFCI01S000 - 禁止生产以HFCs为制冷剂的家用电冰箱和冰柜产品

- Requested item: 关于禁止生产以氢氟碳化物（HFCs）为制冷剂的家用电冰箱和冰柜产品的公告.
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Bans and phase-outs of hydrofluorocarbons (HFCs).
- New approach: Bans and phase-outs of hydrofluorocarbons (HFCs) (HFC) added to the Technology standard group.
- Rationale: 《关于禁止生产以氢氟碳化物（HFCs）为制冷剂的家用电冰箱和冰柜产品的公告》(MEE Announcement 2025 No. 27, 2025-11-15) bans the production of household refrigerators and freezers using HFCs as refrigerants from 2026-01-01. It implements the Kigali Amendment obligations under《中国履行〈关于消耗臭氧层物质的蒙特利尔议定书〉国家方案（2025—2030年）》which mandated the household refrigeration sector ban from 2026. It is a Technology standard (ban/phase-out) rather than a Performance standard because it prohibits a specific product type based on its chemical composition rather than setting energy performance thresholds. Mitigation relevance: direct — HFCs are potent GHGs with GWP hundreds to thousands of times that of CO2, and the ban directly reduces HFC emissions from the household refrigeration sector.
- Instrument boundary: one parent instrument covering the specific HFC refrigerator production ban; no subscheme split.
- ID: CHNTECHFCI01S000 = CHN + TEC + HFC + I01 + S000.
- Source decision: primary legal basis is 《关于禁止生产以氢氟碳化物（HFCs）为制冷剂的家用电冰箱和冰柜产品的公告》(MEE 2025 No. 27). Key supporting: 《中国履行〈关于消耗臭氧层物质的蒙特利尔议定书〉国家方案（2025—2030年）》.
- Review flag: confirm whether other HFC-containing product bans (e.g., foams, air conditioning, commercial refrigeration) are planned or issued and whether they should be separate instruments or subschemes; confirm market share of HFC-based refrigerators at ban effective date.

## CHNTECMEMI01S000 - 电动机能效限定值及能效等级

- Requested item: 电动机能效限定值及能效等级 (GB 18613-2020).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Minimum Energy Performance Standards (MEPS) for electric motors.
- Rationale: GB 18613-2020 is a mandatory national standard setting minimum energy efficiency requirements for general-purpose electric motors (three-phase asynchronous, single-phase asynchronous, air conditioner fan motors). It sets IE3 as the minimum efficiency threshold. It is a Technology standard in the IFCMA taxonomy. Mitigation relevance: direct — motors account for approximately 60% of industrial electricity consumption, and higher efficiency standards directly reduce electricity-related emissions.
- Instrument boundary: one parent instrument covering the unified motor MEPS standard for general-purpose motors; distinct from the two specialised motor standards (GB 30253, GB 30254) which cover specific motor sub-types.
- ID: CHNTECMEMI01S000 = CHN + TEC + MEM + I01 + S000.
- Source decision: primary legal basis is GB 18613-2020《电动机能效限定值及能效等级》(published 2020-05-29, effective 2021-06-01). Replaces GB 18613-2012 and GB 25958-2010.
- Review flag: confirm China's motor efficiency market shares by grade at standard effective date; confirm whether IE4/IE5 upgrade pathway has been announced.

## CHNTECMEMI02S000 - 永磁同步电动机能效限定值及能效等级

- Requested item: 永磁同步电动机能效限定值及能效等级 (GB 30253-2024).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Minimum Energy Performance Standards (MEPS) for electric motors.
- Rationale: GB 30253-2024 is a mandatory national standard setting minimum energy efficiency requirements for permanent magnet synchronous motors, replacing GB 30253-2013. The 2024 revision extends the power range to 0.55–1,000 kW and adds high-voltage motor requirements. Mitigation relevance: direct — permanent magnet motors are more efficient than induction motors and are increasingly used in energy-saving applications.
- Instrument boundary: one parent instrument; distinct from the general motor MEPS (GB 18613) and high-voltage motor MEPS (GB 30254).
- ID: CHNTECMEMI02S000 = CHN + TEC + MEM + I02 + S000.
- Source decision: primary legal basis is GB 30253-2024《永磁同步电动机能效限定值及能效等级》(effective 2025-10-01). Replaces GB 30253-2013.
- Review flag: confirm market penetration of permanent magnet motors and energy savings attributable to the standard upgrade.

## CHNTECMEMI03S000 - 高压三相笼型异步电动机能效限定值及能效等级

- Requested item: 高压三相笼型异步电动机能效限定值及能效等级 (GB 30254-2024).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Minimum Energy Performance Standards (MEPS) for electric motors.
- Rationale: GB 30254-2024 is a mandatory national standard setting minimum energy efficiency requirements for high-voltage three-phase cage asynchronous motors, replacing GB 30254-2013. The 2024 revision extends coverage to explosion-proof motors and raises the energy efficiency threshold. Mitigation relevance: direct — high-voltage motors are used in heavy industry with large unit capacities, so efficiency gains generate substantial absolute energy savings.
- Instrument boundary: one parent instrument; distinct from the general motor MEPS (GB 18613) and permanent magnet motor MEPS (GB 30253).
- ID: CHNTECMEMI03S000 = CHN + TEC + MEM + I03 + S000.
- Source decision: primary legal basis is GB 30254-2024《高压三相笼型异步电动机能效限定值及能效等级》(effective 2025-09-01). Replaces GB 30254-2013.
- Review flag: confirm the population and total capacity of high-voltage motors covered and energy savings from the raised threshold.

## CHNTECBFHI01S000 - 禁止新建和逐步淘汰燃煤锅炉

- Requested item: 禁止新建和逐步淘汰燃煤锅炉 (Ban on new coal-fired boilers and phase-out of existing units).
- Decision: include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Technology standard / Bans and phase-outs of fossil fuel heating systems.
- Rationale: China's Air Pollution Prevention and Control Law (2015) and subsidiary action plans establish a comprehensive regulatory regime banning new coal-fired boilers and phasing out existing ones. The policy is classified as a Technology standard (ban/phase-out of fossil fuel heating systems) rather than a Performance standard because it prohibits specific equipment types rather than setting emission performance thresholds. Mitigation relevance: indirect — the primary objective is air quality improvement through SO2, NOx and PM reduction; CO2 reduction is a co-benefit of coal displacement.
- Instrument boundary: one parent instrument covering the national coal boiler ban/phase-out framework; provincial implementation variations are captured as implementing details, not separate instruments or subschemes.
- ID: CHNTECBFHI01S000 = CHN + TEC + BFH + I01 + S000.
- Source decision: primary legal basis is 《中华人民共和国大气污染防治法》(revised 2015-08-29, effective 2016-01-01). Key supporting: 《空气质量持续改善行动计划》(国发〔2023〕24号); 《锅炉绿色低碳高质量发展行动方案》(发改环资〔2023〕1638号).
- Review flag: confirm number of coal-fired boilers eliminated nationally and remaining stock by size category; confirm CO2 emission reduction attributable to coal boiler phase-out programme.

## 企业温室气体排放核算与报告指南 — EXCLUDE (supporting reference)

- Requested item: 企业温室气体排放核算与报告指南 (Enterprise GHG emission accounting and reporting guidelines — the sectoral 核算方法与报告指南 series).
- Decision: exclude as a standalone instrument; retain as the technical basis of an existing instrument.
- Reason: The accounting/reporting guidelines are the calculation methodology operationalised by the existing reporting-and-verification instrument CHNREPGRVI01S000 (重点行业企业温室气体排放报告与核查制度, Group 报告与披露要求 / Approach 温室气体排放报告). They define *how* covered entities compute emissions once obligated to report; their mitigation effect flows through the reporting/verification obligation and the ETS, not independently. CHNREPGRVI01S000 already documents them as its technical basis in four fields (描述, 要求说明 item 1, 工具联动 "与碳排放标准（核算指南）联动", and 信息采集责任方). Coding them separately would double-count the same reporting effect.
- Existing row it relates to: CHNREPGRVI01S000. No edit required — the guidelines remain a supporting reference within that instrument.
- Re-evaluate if: the guidelines come to function as the economy-wide national carbon-accounting standard with reach independent of the mandatory ETS reporting scheme (e.g., product carbon footprint, corporate ESG/voluntary disclosure, or GHG inventory use); in that case code standalone as a Regulatory / Standards instrument (a measurement/methodology standard), not an Information instrument.

## 工业重点行业领域设备更新和技术改造指南 — EXCLUDE (supporting reference)

- Requested item: 工业重点行业领域设备更新和技术改造指南 (MIIT 工信厅规〔2024〕33号, 23/05/2024, advisory).
- Decision: exclude as a standalone instrument; retain as a supporting reference.
- Reason: This guide operationalises the large-scale equipment renewal (大规模设备更新) action plan already captured by the equipment-renewal loan subsidy (CHNSUBCLGI03S000) and trade-in / vehicle subsidies (CHNSUBTISI01S000-TISI06S000, CHNSUBVSSI01S000, CHNSUBVPSI03S000, CHNSUBVPSI05S000). The guide tells firms HOW to implement equipment renewal; its behavioural effect flows through those subsidy instruments, not independently. Coding it separately would double-count the same equipment-renewal effect.
- Existing rows it relates to: CHNSUBCLGI03S000, CHNSUBTISI01S000-TISI06S000, CHNSUBVSSI01S000, CHNSUBVPSI03S000, CHNSUBVPSI05S000.

## 绿色建造技术导则（试行） — EXCLUDE (supporting reference)

- Requested item: 绿色建造技术导则（试行）(MOHURD 建办质〔2021〕9号, 16/03/2021, advisory/trial).
- Decision: exclude as a standalone instrument.
- Reason: Generic construction-phase guidance (planning → design → construction → delivery) with no specific quantitative thresholds. Its effect flows through green building procurement (CHNPPCGPPI04S000) and building energy efficiency standards; the guide provides soft technical detail but does not create independent behavioural incentives. The original MOHURD URL is now 404 (MOHURD site restructured in 2022). No discrete, attributable mitigation effect beyond what the green-building framework already captures.

## 制造企业绿色供应链管理实施指南 — EXCLUDE (wrong instrument type; a national standard)

- Requested item: 制造企业绿色供应链管理实施指南.
- Decision: exclude from Information/CBA consideration.
- Reason: This is a recommended national standard (GB/T 43902-2024) issued by SAMR/SAC (effective 01/08/2024), NOT a ministry-issued technical guidance document. It falls under the IFCMA Regulatory instruments / Framework standard category. If coded at all, it belongs under Regulatory, not Information instruments. The GB/T is recommended (推荐性) not mandatory, so its standalone regulatory effect is weak; it would need its own Regulatory approach.
- Re-evaluate if: the user wishes to code GB/T standards systematically.

## 农业绿色发展技术导则（2018-2030年） — EXCLUDE (too broad, attenuated)

- Requested item: 农业绿色发展技术导则（2018-2030年）(农业农村部 农科教发〔2018〕3号, 02/07/2018, advisory, 2018-2030 horizon).
- Decision: exclude.
- Reason: A strategic sectoral planning document covering 7 task areas across the entire agricultural chain (inputs, production, processing, breeding, villages, R&D, standards). Too diffuse to be a discrete policy instrument with attributable mitigation effect. Precedent: 农田建设补助 EXCLUDE — the same gate applies. Agricultural productivity/development instruments without a discrete, measurable climate pathway are excluded.

## 生态环境导向的开发（EOD）项目实施导则（试行） — EXCLUDE (too attenuated)

- Requested item: 生态环境导向的开发（EOD）项目实施导则（试行）(MEE/NDRC/PBOC/NFRA 环办科财〔2023〕22号, 27/12/2023, advisory/trial).
- Decision: exclude.
- Reason: The primary objectives are ecological restoration and project self-financing (bundling eco-governance with revenue-generating industries), not GHG mitigation. The climate pathway is too indirect — eco-environmental improvement may have some carbon co-benefits, but there is no discrete, attributable mitigation effect from the implementation methodology itself. Precedent: 农田建设补助 EXCLUDE (same gate — too attenuated).
- Re-evaluate if: the EOD model is later shown to generate material, quantifiable GHG reductions through, e.g., ecosystem carbon sequestration outcomes.

## 工业产品绿色设计指南（2026年版） — EXCLUDE (soft advisory, borderline)

- Requested item: 工业产品绿色设计指南（2026年版）(MIIT/NDRC/MOE/MEE/SAMR 工信厅联节〔2026〕15号, 01/04/2026, advisory).
- Decision: exclude as a standalone instrument.
- Reason: This is a soft advisory guide defining 11 green-design directions and 126 solutions across 15 industries. Mitigation link is indirect (lifecycle environmental design philosophy) and the guide has no classification/eligibility function comparable to TPC or IGC. Its effect is too diffuse to credit as a discrete instrument. Comparable in form but weaker than the included TGC documents.
- Re-evaluate if: the guide gains a certification, procurement preference, or financial-incentive linkage that gives it harder behavioural effect.

## 村镇微能网建设试点 — EXCLUDE

- Requested item: 国家能源局综合司关于深入推进农村能源革命 开展村镇微能网建设试点工作的通知（国能综通新能〔2026〕75号，2026年7月14日制发）.
- Decision: exclude.
- Reason: Investment is by grid companies and third-party investors under government directive, not direct central fiscal expenditure. Falls short of IFCMA's "Public investment" definition (spending by a government unit toward fixed capital). The instrument is better characterised as government planning/guidance directing SOE investment rather than a discrete budgetary instrument. Also at very early stage — pilot applications not yet submitted.
- Re-evaluate if: central fiscal funds are later allocated to the pilot, or if the programme evolves into a direct government investment mechanism.

## PAE approach renamed — deviation from IFCMA Approaches Table naming

- Approach: Performance assessment and evaluation → Climate performance assessment and evaluation (CN: 绩效评估考核 → 气候绩效评估考核). Code PAE → CPA; PID CHNPARPAEI01S000 → CHNPARCPAI01S000.
- Decision: rename (14/08/2026). The IFCMA table name was judged too generic to distinguish the approach from Target responsibility system (TRS) and Green finance performance evaluation (GFE). Adding "Climate" retains the open agent scope (sub-national governments, public agencies, other designated entities). "Public institutions" (公共机构) was considered and rejected — the only instrument under CPA, 碳达峰碳中和综合评价考核办法, assesses provincial party committees and governments; public-institution carbon intensity is only one indicator among many.
- Affected instrument: CHNPARCPAI01S000 — Emission sector changed from the five-sector enumeration (Energy; Industry; Buildings; Transport; AFOLU) to Cross-sectoral (跨部门), consistent with other whole-economy instruments.
- Files updated: rules/schema.yaml, inputs/classification/approaches_cn.md, approaches_en.md, outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## PAR instruments: Emission sector → Cross-sectoral

- Decision (14/08/2026): CHNPARSEAI01S000 (战略环境评价), CHNPAREIAI01S000 (环境影响评价), CHNPARECRI01S000 (投资项目节能减排评价) — Emission sector changed from enumerated sector lists to Cross-sectoral (跨部门).
- Rationale: statutory coverage of all three is economy-wide (SEA: "一地、两域、十专项"; EIA: all construction projects under classified management; ECR: all fixed-asset investment projects meeting energy thresholds). The enumerations were incomplete (omitting waste, and AFOLU/waste respectively) and implied sector limits that do not exist in law. Consistent with CHNPARCPAI01S000 (CPA) which was set to Cross-sectoral as a whole-economy instrument. Contrast: CHNPARECAI01S000 (环境合规审计) remains 工业 — its statutory scope is limited to industrial facilities.
- Files updated: outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## Emission sector: whole-economy adjustments (second round)

- Decision (14/08/2026), extending the PAR Cross-sectoral change:
  - CHNREPSIDI01S000 (企业环境信息依法披露制度): 工业 → Cross-sectoral (跨部门) — five mandatory disclosure categories include all listed companies and bond issuers regardless of sector; consistent with CHNREPSIDI02S000.
  - CHNPIVGIFI01S000 (国家绿色发展基金) and CHNSUBCLGI04S000 (中国清洁发展机制基金): five-sector enumeration → Cross-sectoral — investment scope covers pollution control (incl. waste), ecological restoration, green transport and clean energy, i.e. all sectors; CLGI01-03 already Cross-sectoral.
  - CHNREPGRVI01S000 (重点行业企业温室气体排放报告与核查): 工业；交通 → 能源；工业；交通 — statutory coverage of the eight key industries includes power generation (能源).
  - CHNVTSVCMI01S000 (CCER parent): kept enumeration per user decision; fixed errors — normalised ASCII semicolons to full-width and added the missing 建筑 to the EN row (CN/EN previously inconsistent). Sectors: AFOLU；能源；交通；工业；建筑.
  - CHNTAXEPTI01S000 (环境保护税): kept 能源；工业；废弃物 scope, normalised ASCII semicolons only.
  - Checked, no change: 低碳技术目录 (statutory scope = five listed sectors, waste not covered), 公共机构能源统计 (建筑；交通 = buildings + official vehicles), 绿色制造标准体系/绿色工厂 (manufacturing only), 排污许可 (industrial-dominated).
- Files updated: outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## Emission sector: CHNCBATPCI05S000 工业领域电力需求侧管理产品（技术）参考目录

- Decision (14/08/2026): 工业；能源 → 工业 (EN: Industry; Energy → Industry).
- Rationale: statutory scope is explicitly 工业领域 — the catalogue targets industrial enterprises' demand-side management. The energy sector (generation/supply) is not covered; electricity is the medium of industrial indirect emissions, not a covered sector. Consistent with sibling rows (电动机MEPS = 工业; TBPCI01 = 工业).
- Files updated: outputs CSVs (CN+EN), generate_english_from_chinese.py. No evidence-log emission row exists for this instrument.

## CHNPPCGPPI02S000 环境标志产品政府采购 — asset evidence enrichment

- Decision (14/08/2026): emission sector 工业；建筑；交通 verified correct and kept (财库〔2019〕18号品目清单 includes vehicle categories 载货汽车/乘用车/客车/专用车辆 per HJ2532); enriched the 受规制资产 and 受规制资产（详情） fields to include the vehicle categories, with the MOF original URL (gks.mof.gov.cn 20190329) as source.
- Cross-sectoral was considered and rejected: the catalogue is a finite 50-item product list covering three sectors only (no energy, AFOLU or waste products); consistent with the sibling GPP instruments' sector enumerations.
- Files updated: outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## Emission sector: CHNCBATPCI02S000 国家重点推广的低碳技术目录 → Cross-sectoral

- Decision (14/08/2026): 能源；工业；建筑；交通；AFOLU → 跨部门 (EN: Cross-sectoral).
- Rationale: the fourth batch (环办气候函〔2022〕484号) includes municipal solid waste treatment technology (生活垃圾生态化前处理和水泥窑协同后处置技术), so all six emission sectors are covered across the catalogue's batches. The catalogue's stated purpose is to guide all industries (引导各行业). Consistent with CHNCBATPCI03S000 绿色技术推广目录, already Cross-sectoral. Description updated to mention 废弃物处理.
- Files updated: outputs CSVs (CN+EN), generate_english_from_chinese.py. No evidence-log rows exist for this instrument.

## Emission sector: CHNTAXEPTI01S000 环境保护税 → Cross-sectoral

- Decision (14/08/2026): 能源；工业；废弃物 → 跨部门 (EN: Cross-sectoral).
- Rationale: the taxpayer definition is universal — all enterprises, institutions and other producers/operators directly discharging taxable pollutants, regardless of sector. The statutory exemptions are partial carve-outs within sectors, not sector exclusions: large-scale livestock farming remains taxable (AFOLU), fixed transport facilities remain taxable (transport), and directly discharging buildings remain taxable (buildings). All six sectors have statutory tax situations; the emission-sector field cannot express "all sectors with carve-outs", so Cross-sectoral plus a documented exemption clause is the faithful representation. Consistent with the universal-base precedent (EIA, CPA, 重点用能单位). Description updated with the exemption clause (agricultural production excluding large-scale livestock; mobile sources).
- Files updated: outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## Emission sector: CHNFRMEPRI03S000 新能源汽车废旧动力电池回收和综合利用管理 → 工业；废弃物

- Decision (14/08/2026): 工业 → 工业；废弃物 (EN: Industry; Waste).
- Rationale: the 规章 regulates two lifecycle phases, unlike WEEE which regulates only the waste phase: (1) production phase (工业) — battery enterprises must code and label batteries, establish digital IDs and upload production information to the national traceability platform; (2) end-of-life phase (废弃物) — collection, testing, dismantling and regeneration of waste batteries, plus the ban on non-design-purpose use. The old value 工业 captured only the traceability requirements and missed the waste phase, which is the instrument's core. Parent 生产者责任延伸制度 (跨部门) and WEEE (废弃物) reviewed and kept as-is: the parent framework spans six product categories used economy-wide; the WEEE 条例 regulates only the waste phase.
- Files updated: outputs CSVs (CN+EN), outputs/evidence_log.csv, generate_english_from_chinese.py.

## Approach rename: 行为规范 → 公民行为规范 (Code of conduct → Citizen code of conduct)

- Decision (14/08/2026): renamed the approach display name; code COC and instrument ID CHNCBACOCI01S000 unchanged.
- Rationale: the approach definition is already citizen-scoped (guiding citizens' ecological and environmental behaviour); the sole instrument under it is 公民生态环境行为规范十条; the generic 行为规范 was ambiguous with corporate codes of conduct. Consistent with the Public awareness campaign (公众宣传教育活动) precedent of naming the target audience. English name mirrors: Citizen code of conduct.
- Files updated: rules/schema.yaml, inputs/classification/approaches_cn.md, approaches_en.md, outputs CN/EN information instruments CSVs (Approach cell only), generate_english_from_chinese.py structural map, scripts/_add_inf_coc.py.

## Approach rename (CN): 自愿信息披露 → 自愿性信息披露

- Decision (14/08/2026): renamed the Chinese display name of the VID approach; English name "Voluntary information disclosure" and code VID unchanged.
- Rationale: 自愿性信息披露 is the established Chinese term for voluntary disclosure (contrasting 强制性信息披露); the DB's other voluntary approaches already use the 性 form where the fixed term exists (自愿性采购指南 VPG, 自愿性认证标识 VLB, 自愿性目标 VTS).
- Files updated: inputs/classification/approaches_cn.md, outputs/CCPID_cn_voluntary_approaches.csv (2 VID rows, 路径 cell), generate_english_from_chinese.py structural map, scripts/_add_vol_vid.py.

## Category rename: 政府投资与采购 → 政府投资与消费 (Government investment and procurement → Government investment and consumption)

- Decision (14/08/2026): renamed the Government I&C category to align with the IFCMA source typology (inputs/methodology/IFCMA_typology.md uses "Government investment and consumption"). Template key "Government I&C" unchanged; CSV data rows unaffected (Group column stores group names, not the category name).
- Rationale: procurement names only one of the three groups (public investment, public procurement, public appraisal rules); the IFCMA category definition covers shaping government expenditure choices and decision-making processes, which 消费/consumption captures. I&C already abbreviates Investment & Consumption.
- Files updated: rules/schema.yaml, inputs/classification/approaches_cn.md, approaches_en.md, inputs/fields/field_dictionary.md, scripts/fill_instrument.py, validate_dataset.py, export_workbooks.py, generate_english_from_chinese.py. Historical decision entries keep the old name as a record.

## Terminology unification: 管制价格 → 行政定价 (Administered price)

- Decision (14/08/2026): unified the Chinese group name for Administered price on 行政定价; removed the last remaining 管制价格 (a static label cell B14 in the summary sheet of inputs/template_cn.xlsx that leaked into the exported workbook).
- Rationale: all live data (CSVs, classification files, fill/export scripts, other workbook sheets) already use 行政定价, which also renders IFCMA's "Administered price" more precisely (行政定价 vs 市场定价); 管制价格 is associated with general price controls and was a leftover.
- Files updated: inputs/template_cn.xlsx (zip-level cell text edit). No CSV/schema/script changes needed.

## CCNT 双周检测轮（2026-09-09 报告）落实 — 2026-09-10

用户审核确认检测报告（review/ccnt/reports/2026-09-09.md）中的三项建议，正式落实：

### 1. 碳效领跑者拆分为子方案（报告第 4 项）

- Decision (10/09/2026): CHNVIIVLBI04S000 能效领跑者制度更名为"能效、碳效领跑者制度"（EN: Energy Efficiency and Carbon Efficiency Top-Runner Programme），依据工信厅联节函〔2026〕372号更新描述（能效领跑者 43 个细分行业、新增绿色电力消费比例要求、申报门槛 1 万吨标准煤/2.6 万吨二氧化碳当量、每行业不超过 5 家）、最近修订（30/07/2026）与法律文件；新增子方案 CHNVIIVLBI04S001 重点行业碳效领跑者（电解铝、水泥熟料、合成氨、乙烯、甲醇 5 行业，依据产品碳足迹核算规则国家标准或团体标准对标）。
- Rationale: 用户决定拆分（指标从能效转为碳效、覆盖行业不同，符合 CCPID 子方案拆分规则）；能效领跑者内容保留在父行，碳效领跑者单独成子方案。
- Files updated: outputs/CCPID_cn_voluntary_approaches.csv, outputs/evidence_log.csv.

### 2. CHNFRMEPMI01S000 公共机构节能 — "十五五"目标更新（报告第 5 项）

- Decision (10/09/2026): 按国管节能〔2026〕161号《"十五五"公共机构节能降碳工作方案》更新描述（2030 年目标：单位建筑面积碳排放下降 8.5%、单位建筑面积能耗下降 5%、人均用水量下降 3%；煤炭消费占比 ≤5%；用电占比达到 65%；碳排放总量 2030 年前尽早达峰）与政策包、法律文件名称；最近修订保持不变（《公共机构节能条例》2017 年修订仍是现行法律文件）。
- Files updated: outputs/CCPID_cn_regulatory_instruments.csv, outputs/evidence_log.csv.

### 3. 零碳工厂纳入（报告第 11 项，方案 B + 拆分子方案）

- Decision (10/09/2026): 采用方案 B — 独立新工具 CHNVIIVLBI11S000 零碳工厂标识（Zero-Carbon Factory Label），自愿措施/自愿性信息工具/自愿性认证标识，与零碳园区标识 CHNVIIVLBI10S000 平行，依据工信厅节函〔2026〕334号及工信部联节〔2026〕13号。不并入绿色工厂梯度培育（CHNCBACBPI01S000）：虽申报以入选绿色工厂为前提，但本工具的评价对象（工厂/算力设施）、核心指标（碳指标两档）与认定程序独立，属标识类工具。
- 子方案拆分（用户确认）：CHNVIIVLBI11S001 零碳工厂（制造型企业）与 CHNVIIVLBI11S002 零碳算力设施。拆分理由：受规制资产不同（制造型企业 vs 算力设施）；门槛不同（制造型：年综合能耗 ≥1000 吨标准煤 + 国家绿色工厂名单 + 单位产品能耗 1 级/标杆；算力设施：≥3000 标准机架（智算中心豁免）+ PUE 达 GB 40879 2 级 + 国家绿色算力设施名单）；指标豁免不同（算力设施不设"非化石能源电力消费物理认定量占比"基本要求 ≥10%）。
- Files updated: outputs/CCPID_cn_voluntary_approaches.csv, outputs/evidence_log.csv.

## 中华人民共和国绿色主权债券框架 — EXCLUDE

- Requested item: 中华人民共和国绿色主权债券框架（财政部，2025 年 2 月发布；CCNT 双周检测轮 2026-09-09 检出，见 review/ccnt/tracking.csv）。
- Decision (17/09/2026): exclude.
- Reason: 框架为财政部针对中央人民政府自身绿色主权债券发行制定的内部治理文件（募集资金用途、项目评估与筛选、资金管理、报告、外部评审），仅约束发行人（政府自身），不向任何第三方施加义务、激励或信息要求，无受规制主体，不构成针对排放主体或其他市场主体的政策工具。其"项目评估与筛选"条款是发行人对自有项目获得绿色贴标资格的自我筛选（同类条款存在于所有企业绿色债券框架中），与公共评估规则相反——该组五项路径（战略环境评价、气候绩效评估考核、环境影响评价、投资项目节能减排评价、环境合规审计）均为政府向第三方（规划编制机关、建设单位、各级政府与公共机构、特定工业设施）施加评估/审计义务、并以审批或问责为条件的工具。主权绿色债券仅对既定预算支出进行融资与贴标，不改变绿色投资的规模与性质；其减缓效果经由政府投资传导，已由公共投资类工具（中央预算内投资专项、政府投资基金如国家绿色发展基金）覆盖，纳入将造成重复计算，并为纳入各类融资载体（超长期特别国债、专项债等）开先例。IFCMA 工具分类亦无对应类型。
- 若未来重新考虑纳入：最接近的槽位为 自愿措施/自愿性信息工具/自愿性信息披露（视作政府自愿承诺绿色信息披露标准），减缓相关性=间接，须设 review_flag；公共评估规则不适用（无第三方被评估），公共投资亦不宜（融资载体而非投资政策本身）。

## CHNFRMRPDI02S000 - 多用户绿电直连制度

- Requested item: 关于有序推动多用户绿电直连发展有关事项的通知（发改能源〔2026〕688号，2026-05-14 印发）及其前身《关于有序推动绿电直连发展有关事项的通知》（发改能源〔2025〕650号，2025-05-21 成文）。CCNT 检测轮 2026 年基线条目（见 review/ccnt/tracking.csv）。
- Decision (28/09/2026): include as one national-level policy instrument.
- Template: Regulatory instruments.
- Classification: Framework regulation / Renewable priority dispatch.
- Rationale: 绿电直连制度建立新能源发电（风电、太阳能、生物质等）不接入公共电网、通过专用线路向用户直接供电并实现供给电量清晰溯源和分配的电力市场治理规则体系，覆盖项目规划、投资建设、运行管理、交易与价格、绿电溯源全流程。与已纳入的 CHNFRMRPDI01S000（清洁能源优先发电、优先购电制度）同属"可再生能源优先调度"路径——该路径定义为"建立可再生能源发电优先调度和优先消纳的电力市场治理制度"，绿电直连正是就近优先消纳的制度安排。机制含约束性参数（年自发自用电量占总可用发电量比例不低于60%、占总用电量比例不低于30%且2030年前不低于35%、并网型年上网电量原则上不超过总可用发电量的20%），减排逻辑直接（绿电替代公共电网化石电力）。2025/2026 连续两年发文形成制度，非一次性试点。
- Classification review (28/09/2026): 复核组别与路径。组别"框架性规制"正确——IFCMA 分类学 Framework standards 官方示例含 "electricity market regulations such as priority grid access or dispatch for renewables"（inputs/methodology/IFCMA_typology.md）。路径"可再生能源优先调度"为方案内最接近的近似归类：RPD 定义五要素（优先调度规则、保障性收购、电网消纳义务、绿证制度、调度规程）中仅绿证制度完全匹配，绿电直连核心机制为直连并网与市场准入（豁免电力业务许可、以荷定源比例、现货参与、小时级溯源）而非调度顺序，IFCMA 原文概念含 grid access（优先并网）一侧而中文方案翻译时收敛为"优先调度"。已排除经济工具（无价格信号或证书交易本身，绿证已单列 CHNTRARECI01S000）、信息工具、自愿措施（IFCMA 自愿措施三类均不匹配，"自愿参与活动"不等于自愿措施类型）及框架性规制下其余 13 条路径。维持现归类，近似性记入年度报告更新记录文件备注。
- Instrument boundary: 一个父工具行。2025 年 650 号文建立单用户绿电直连制度；2026 年 688 号文扩展至多用户模式并细化运行/交易规则（并网型与离网型两类、整体参与电力现货市场、小时级溯源）。首版不拆分子方案（并网型/离网型差异记入详情字段，后续复核时评估拆分）。
- Legal-source decision: 法律文件名称并列两份通知；法律文件链接用 688 号文（ndrc.gov.cn），650 号文链接（gov.cn）放其他网页链接。
- Dates: 通过日期 21/05/2025（650 号文成文日）；生效日期 21/05/2025（暂按成文日，待核对 650 号文施行条款）；最近修订 14/05/2026（688 号文印发日）。
- Review flag: ①650 号文是否含明确施行日期条款；②并网型/离网型规则差异是否值得后续拆分子方案；③"优先支持算力设施、绿色氢氨醇"等产业导向条款是否影响减排效果标注（现行标正向/直接）。

## 企业可持续披露准则第1号——气候（试行）应用指南及9项行业应用指南（征求意见稿） — EXCLUDE（暂不收录，监控至正式印发）

- Requested item: 关于征求《〈企业可持续披露准则第1号——气候（试行）〉应用指南（征求意见稿）》及电力等9项行业应用指南（征求意见稿）意见的函（财办会〔2026〕34号，2026-09-28 成文，kjs.mof.gov.cn 2026-09-30 发布；征求意见截止 2026-10-26）。9 个行业：电力、钢铁、煤炭、石油、化肥、铝、氢、水泥、汽车。链接：http://kjs.mof.gov.cn/gongzuotongzhi/202609/t20260929_3998329.htm
- Decision (14/10/2026): exclude for now — 不新增行，监控至正式版应用指南印发后再更新。
- Reason: 征求意见稿尚未生效，不构成政策工具；数据集只收录已实施工具。准则体系已由 CHNVIIVIDI01S000 企业可持续披露准则覆盖：三级结构（基本准则/具体准则/应用指南）已记入描述，气候准则（财会〔2025〕34号）已记入最近修订（详情）。交叉引用行 CHNREPSIDI02S000（上市公司可持续发展报告指引）已在工具联动中衔接该体系，无需改动。
- 正式印发后的动作：最小更新 CHNVIIVIDI01S000 — 最近修订（详情）补充应用指南印发信息，其他网页链接增加正式文本链接；届时评估是否需将气候准则及应用指南拆分为子方案。

## CHNSUBTDRI03S000 - 制造业新型技术改造城市试点

- Requested item: 关于开展制造业新型技术改造城市试点工作的通知（财建〔2024〕16号，2024-03-21 印发，财政部、工业和信息化部）。用户指示：纳入；货运枢纽补链强链提升行动不纳入。
- Decision (17/11/2026): include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Technology deployment reward (技术应用推广奖励（以奖代补）).
- Rationale: 中央财政对入选城市给予定额奖励，每个城市不超过 3 亿元，试点实施期第一年拨付 50%、实施期满考核评价通过后拨付其余 50%（先预拨后清算）；城市自愿申报、省级推荐、竞争性评审择优确定；试点采用点线面结合方式（智能工厂/产业链供应链协同数字化改造/产业集群园区数字化绿色化改造），实施期内累计开展数字化技术改造的规上企业占比须达 80% 以上。与氢能综合应用试点（CHNSUBTDRI01S000）、县域充换电设施补短板试点（CHNSUBTDRI02S000）同为以奖代补机制，属 TDR 路径。首批 20 个市（区）（2024-04-29 公示）；2025-03-31 两部门印发通知启动第二批申报。
- Instrument boundary: one parent instrument covering the national pilot program; no subscheme split（首批/第二批作为阶段处理，最近修订记录第二批通知）。
- ID: CHNSUBTDRI03S000 = CHN + SUB + TDR + I03 + S000.
- Source decision: primary legal basis 财建〔2024〕16号（http://m.mof.gov.cn/czxw/202404/t20240402_3932086.htm）；政策包为 关于加快传统制造业转型升级的指导意见（工信部联规〔2023〕258号）。
- Review flag: ①证据引文与首批 20 市名单来源（2024-04-29 公示链接）待核验补充；②"英文工具名称"译名待人工确认。第二批通知（工信厅联规函〔2025〕108号，2025-03-25 成文）已核验并记入最近修订与其他网页链接。

## CHNPIVRDDI07S000 - 绿色低碳先进技术示范工程

- Requested item: 绿色低碳先进技术示范工程实施方案（发改环资〔2023〕1093号，2023-08-04 国家发展改革委等十部门印发；用户确认纳入）。
- Decision (17/11/2026): include as one national-level policy instrument.
- Template: Government I&C.
- Classification: Public investment / Government-funded RD&D programmes (政府资助研发与示范计划).
- Rationale: 建立绿色低碳先进技术示范项目遴选体系（源头减碳/过程降碳/末端固碳 3 大类；项目申报→地方审核推荐→第三方机构评审→部门及地方复核→公开征求意见），首批 47 个项目清单（源头减碳22个、过程降碳19个、末端固碳6个）于 2024-03-30 印发（发改办环资〔2024〕272号，2024-04-16 官网公布）；资金通过统筹中央预算内投资等现有渠道支持，另有地方政府专项债券、碳减排支持工具、首台套重大技术装备保险补偿、用能用地要素保障。符合 RDD 定义（政府计划通过竞争性资助支持技术的研发与示范，资金通过公开征集建议书分配，按技术和商业标准评审）。其本身不是预算专项，故不入中央预算内投资路径（与 CHNPIVCBII02S000 节能降碳中央预算内投资专项互补：前者为示范项目遴选与支持协调计划，后者为资金渠道）。
- Instrument boundary: one parent instrument covering the national demonstration programme; no subscheme split.
- ID: CHNPIVRDDI07S000 = CHN + PIV + RDD + I07 + S000.
- Source decision: primary legal basis 发改环资〔2023〕1093号（链接 https://www.gov.cn/zhengce/zhengceku/202308/content_6899582.htm）；第一批项目清单发改办环资〔2024〕272号（2024-03-30 成文，NDRC 官网链接 https://www.ndrc.gov.cn/xxgk/zcfb/tz/202404/t20240416_1365681.html）、第二批清单发改办环资〔2025〕396号（2025-04-16 成文，101 个项目，NDRC 官网链接 https://www.ndrc.gov.cn/xwdt/tzgg/202504/t20250428_1397462.html）记入最近修订与其他网页链接；最近修订=16/04/2025。
- Review flag: ①首批清单文号与官网链接——已核验（发改办环资〔2024〕272号，47 个项目）；②第二批清单——已核验（发改办环资〔2025〕396号，101 个项目，同时第一批第19项"电-氢-电"实证示范项目调整退出清单）；③排放部门——用户确认改为"能源；工业"（2026-11-17），已更新草稿；④2026-11-17 补充核查：第三批清单截至当日尚未发布（第三批申报已启动、清单未印发），最近修订维持 16/04/2025；⑤支持标准（不超过总投资30%、单个项目原则上不超过1亿元）经 2026 年度申报指南等公开信息再次确认；⑥中央预算内投资对示范项目的年度支出总额未公开披露，字段维持"未公开披露"。

## CHNSUBTDRI04S000 - 煤层气（煤矿瓦斯）开发利用中央财政奖补

- Requested item: 清洁能源发展专项资金管理办法（财建〔2025〕35号，财政部 2025-03-03 制定、2025-03-12 印发，实施期限 2025—2029）。用户确认纳入，并建议以财建〔2025〕35号为现行依据、保留 2016 年文件作为历史政策依据。经核查：数据库中并无以财建〔2016〕31号为唯一依据的既有行（该工具此前从未入库），本条目为新增。
- Decision (17/11/2026): include as one national-level policy instrument.
- Template: Economic instruments.
- Classification: Subsidy / Technology deployment reward (技术应用推广奖励（以奖代补）).
- Rationale: 现行机制为对煤层气（煤矿瓦斯）、页岩气、致密气等非常规天然气开采利用给予"多增多补"梯级奖补（较上年开采利用量增幅越大奖补比例越高、降幅扣减、取暖季增量"冬增多补"），煤层气权重系数由 1.2 提高至 1.5，采取"先预拨、后清算"，中央企业项目/地方项目两条申报通道；资金用于技术升级、安全生产及减排增效等环节。TDR 定义范围含"或燃料"，机制要素（按推广规模分档、先预拨后清算）吻合；与低排放燃料补贴相比，该奖励针对开采利用活动按增幅分档核算而非燃料单价定额，且政策文件自身称"奖补"。历史演变：2016 年定额 0.3 元/m³（财建〔2016〕31号）→ 2020 年浮动 0.3—0.6 元/m³（财建〔2020〕190号暂行办法）→ 2025 年梯级增量奖补（财建〔2025〕35号，"量补"转"效补"）。减缓相关性=直接（瓦斯抽采利用避免 CH4 直排）。
- Instrument boundary: one parent instrument covering the national reward programme; no subscheme split（中央项目/地方项目为拨付通道差异，非结构性拆分）。
- ID: CHNSUBTDRI04S000 = CHN + SUB + TDR + I04 + S000.
- Source decision: 法律文件名称取财建〔2025〕35号；财建〔2020〕190号、财建〔2016〕31号作为前身记入描述与最近修订（详情）；通过日期按最早前身日期惯例处理。
- Review flag（2026-11-17 全部核验完毕）：①财建〔2016〕31号——已核验：《关于"十三五"期间煤层气（瓦斯）开发利用补贴标准的通知》，财政部 2016-02-14 印发，官网链接 http://www.mof.gov.cn/zcsjtsgb/gfxwj/201602/t20160214_3583417.htm；②更早前身——已核验：财建〔2007〕114号《关于煤层气（瓦斯）开发利用补贴的实施意见》，财政部 2007-04-20 印发，通过日期 20/04/2007 成立；③梯级奖补——已核验（财政部文告 2025 年第 3 期刊载 35 号文全文 http://www.mof.gov.cn/gkml/caizhengwengao/wg2025/wg202503/202505/P020250513318507070749.pdf）：增幅 0—5%（含）分配系数 1.25、5—10%（含）1.5、10—20%（含）1.75、20% 以上 2，较上年减少按降幅扣减；另据第十三条，非常规天然气开采利用量=煤层气×1.5+页岩气+致密气×权重系数（致密气权重系数 2025 年 0.6、2026—2027 年 0.4、2028—2029 年 0.2），草稿原公式缺致密气权重系数，已同步修正 CN/EN 描述与合规计算方法II；④35号官网链接——已核验（https://m.mof.gov.cn/czxw/202503/t20250312_3959765.htm）；⑤年度预算——已核验：财建〔2025〕379号（2025-10-31）提前下达 2026 年度专项资金 30.27 亿元（17 个省份及新疆生产建设兵团），2025 年度总额 31.86 亿元，已更新补贴：年度预算/支出字段（替代原安徽省单项数据）。

## CHNFRMDPVI01S000 - 分布式光伏开发建设管理 — REMOVE（已删除）

- Requested item: 分布式光伏发电开发建设管理办法（国能发新能规〔2025〕7号，2025-01-17 印发、2025-01-23 生效、有效期5年）。用户指示（2026-11-26）：删去该路径与工具，并记录收录判断规则。
- Decision (26/11/2026): remove — 删除工具 CHNFRMDPVI01S000 与路径"分布式光伏开发建设管理"（DPV，框架性规制组）。证据日志中该 ID 的 4 行证据一并删除。
- Reason: 该办法仅用于规范分布式光伏项目的申报、备案、审批、开发建设、工程质量、安全管理、验收及日常行政管理，其项目管理功能本身不构成 IFCMA 所定义的气候减缓或减缓相关政策工具。此类文件虽然可能促进低碳项目开发，但不施加独立的气候政策机制。
- 收录判断规则（已写入 inputs/classification/classification structure.md 规则9）：不纳入仅用于规范绿色低碳项目申报、备案、审批、开发建设、工程质量、安全管理、验收及日常行政管理的政策文件。此类文件虽然可能促进低碳项目开发，但其项目管理功能本身并不构成 IFCMA 所定义的气候减缓或减缓相关政策工具。但如果文件包含符合本数据库收录标准的独立政策工具（例如环境许可要求、强制性技术或绩效标准、土地利用规制、可再生能源并网及调度规则、财政补贴等），应当识别并单独评估其是否纳入，避免将整份文件作为一个工具重复收录。

## CHNPIVRDDI07S000 - 绿色低碳先进技术示范工程 — REMOVE（已删除）

- Requested item: 绿色低碳先进技术示范工程（发改环资〔2023〕1093号，2023-08-04 印发）。路径与工具设置调整建议 S20：核实该工程是否具备独立工具地位，若资金依托既有渠道则移除工具地位。
- Decision (27/11/2026): remove — 删除工具 CHNPIVRDDI07S000（政府投资与消费模板，CN+EN 各 1 行）。证据日志中该 ID 的 46 行证据一并删除。
- Reason: 核实确认该工程是项目遴选+清单管理机制，无独立资金渠道。《节能降碳中央预算内投资专项管理办法》（发改环资规〔2024〕338号，后被〔2025〕1228号替代）方向（四）低碳零碳负碳示范明确将绿色低碳先进技术示范纳入该专项支持范围（列入国家清单的项目支持资金不超过项目总投资的30%，单个项目原则上不超过1亿元）。示范工程自身不构成独立于既有资金工具的机制，其项目遴选与支持职能已由节能降碳中央预算内投资专项（CHNPIVCBII02S000）涵盖，故移除独立工具地位。

## CHNVTGVCPI01S000 - 可再生能源发电企业自建或购买调峰能力增加并网规模 — ENDED（已终止）

- Requested item: 路径与工具设置调整建议 S29/S30：核实 2021 年机制（发改运行〔2021〕1138号）在 136 号文之后是否仍有效，倾向终止而非移入电网接入规则路径。
- Decision (27/11/2026): terminate — 状态改为已终止/ended，终止日期 09/02/2025（发改价格〔2025〕136号公布之日），整行从自愿措施模板移至新建的 outputs/CCPID_cn_voluntary_approaches_ended.csv 与 CCPID_en_voluntary_approaches_ended.csv（该模板首个 ended 行），描述与法律文件字段补充 136 号文依据。
- Reason: 国家发展改革委、国家能源局《关于深化新能源上网电价市场化改革 促进新能源高质量发展的通知》（发改价格〔2025〕136号，成文 2025-01-27，公布 2025-02-09）明确不得将配置储能作为新建新能源项目核准、并网、上网等的前置条件，原依托的保障性并网规模框架被新能源可持续发展价格结算机制取代，2021 年自愿调峰挂钩机制失去制度基础，故按终止处理。


## 路径与工具设置调整建议 — 重点优化批次（S1/S2/S10/S14/S16/S17/S18/S19/S21/S22/S23/S24/S28）实施记录

- Decision (27/11/2026): 按逐项裁决实施"路径与工具设置调整建议"重点优化批次。已完成的迁移与改名如下（S53/S54/S75 另见相关条目；S54 领跑者拆分、S11 GB 55015 拆分已执行，见下条）。
- S1 汽车置换更新补贴移入以旧换新补贴路径：CHNSUBVPSI03S000 → CHNSUBTISI07S000，路径由"低碳车辆购置补贴"改为"以旧换新补贴"（条件为转让旧车+购新车、不限新能源，机制属以旧换新）。CN/EN CSV、证据日志、生成脚本 ROW_TRANSLATIONS 已同步。
- S2 煤层气奖补移入低排放燃料补贴路径：CHNSUBTDRI04S000 → CHNSUBLFFI01S000，路径改为"低排放燃料补贴"（schema 已有 LFF 路径）。"技术应用推广奖励"路径仍保留 2 个工具。
- S10 数据中心能效标准新设路径：CHNPRFMEBI02S000（GB 40879-2021 数据中心能效限定值及能效等级）改 ID 为 CHNPRFDCMI01S000，路径由"建筑最低能源绩效标准（MEPS）"改为新设的"数据中心最低能源绩效标准（MEPS）"（DCM）。PUE 是数据中心整体指标，与建筑能效标准机制不同。schema.yaml known_codes/组别依赖/全局路径列表、validate_dataset.py 路径映射、export_workbooks.py 行高键、生成脚本路径映射及 ROW_TRANSLATIONS 已同步。
- S14 非电力消费比重路径改名与迁移：路径"非电力可再生能源消费比重义务"改为"非电力可再生能源消费配额"（与 IFCMA 配额路径对位），并随建议移入技术标准组（ID CHNPRFRCPI01S000 → CHNTECRCPI01S000）——对能源投入结构设定最低比例要求，与生物燃料掺混配额义务机制相同（后者已归技术标准组），按机制一致性归入技术标准。
- S16 绿电直连路径改名：路径"绿电直连交易规则"改为"可再生能源直接供电规则"（现工具 CHNFRMGPCI01S000 规制供电模式、接入、源荷匹配，不止交易）。
- S17/S18 中央预算内投资路径国际化：路径"中央预算内投资"改为"公共资本投资支持"，4 个专项（CHNPIVCBII02S000/03/04/05）保留中文实践名；县域充换电设施补短板试点 CHNPIVCBII06S000 系中央财政奖励资金而非预算内投资专项，一并移入该路径。
- S19 研发与示范拆分：路径"政府资助研发与示范计划"改为"政府资助研发计划"（Government-funded R&D programmes）；示范类内容随 S20 核实结果处理（绿色低碳先进技术示范工程已移除）。
- S21 CDM 基金区分资金机制（描述级微调）：CHNPIVGIFI02S000 描述已区分赠款（政策研究、国际合作、能力建设等）与有偿使用（债权投资/优惠贷款、股权投资、融资性担保）两类资金运用方式。
- S22 公共机构节能缩小定义：CHNPAREPMI01S000 描述收窄至节能目标责任制和考核评价、节能规划与年度实施方案、能源消耗定额管理、能源管理岗位设置；要求说明删除能源计量统计报告、能源审计、节能产品政府采购相关内容（政府采购已有 6 个工具、统计审计已有信息工具路径覆盖）。CN/EN CSV、生成脚本 ROW_TRANSLATIONS、证据日志 5 行已同步更新。
- S23 绿色金融评价移入框架性规制：CHNREPGFEI01S000 → CHNFRMGFEI01S000，由信息工具"公共评估规则/绿色金融业绩评价"移入规制工具"框架性规制/金融机构环境绩效评价"（机制是监管评价+结果运用、挂钩 MPA，非信息披露）。目标改为"绿色经济；绿色金融"（去掉信息披露）；新增合规监测/执行/促进详情字段（由原信息工具字段内容组成，无新增事实）。路径"绿色金融业绩评价"更名"金融机构环境绩效评价"（GFE 代码保留）。
- S24 清洁生产审核移入框架性规制：CHNREPEARI01S000 → CHNFRMEARI01S000，由信息工具"公共评估规则/环境审计要求"移入规制工具"框架性规制/强制性清洁生产审核"（涉及改进方案制定实施，超出审计范畴）。路径"环境审计要求"更名"强制性清洁生产审核"（EAR 代码保留）。CN 描述补充"审核结果作为环境管理的重要依据，与排污许可制度、企业环境信用评价制度衔接"；EN 描述修正为三类强制性情形并补充联动句；EN 要求说明按 CN 原文忠实重译（含 5 万—50 万元罚款区间，修正旧译"两类/10 万元"偏差）；状态统一为生效/in force。新增合规监测/执行/促进详情字段。证据日志 33 行随迁移更新（组别=框架性规制、方法→路径=强制性清洁生产审核、排放行业→排放部门、本国名称→本国工具名称、修订说明→最近修订（详情）、英文名称=Cleaner Production Audit System、目标=污染防治；循环经济、减缓协同效益=污染防治；资源节约；节能）。
- S28 自愿性目标路径改名：路径"自愿性目标"改为"自愿性回收目标"（与组别名"自愿性目标"重复是结构问题），生成脚本组别/路径映射修正。
- 分类文档同步：inputs/classification/approaches_en.md 与 approaches_cn.md 已删除信息工具组下原 GFE/EAR 定义行，在框架性规制组插入"金融机构环境绩效评价/强制性清洁生产审核"定义行（绿色金融治理框架定义中的参照表述同步更新），在绩效标准组插入"数据中心最低能源绩效标准（MEPS）"定义行，缩写表同步更新（GFE/EAR 代码保留，新增 DCM）。
- 附注：GFEI01/EARI01 移入规制工具后，信息工具"公共评估规则"组别不再有工具（公共评估规则组别名已在分类修订轮次更名，本批次未涉及组别结构变化）。

## S54 能效/碳效领跑者拆分 — 已执行

- Requested item: 路径与工具设置调整建议 S54：CHNVIIVBRI03S000（能效、碳效领跑者制度）拆为两个工具，原 ID 保留给能效领跑者。
- Decision (27/11/2026): adopt and implement — 母公司工具 CHNVIIVBRI03S000 更名为能效领跑者制度（Energy Efficiency Top-Runner Programme），保留子方案 S001（公共机构/重点行业能效领跑者）；碳效领跑者由原子方案 S002 独立为工具 CHNVIIVBRI06S000（重点行业碳效领跑者，Carbon Efficiency Top-Runner in Key Industries，工具/子方案=工具）。
- Reason: 碳效领跑者系 2026 年度新增的独立遴选机制（工信厅联节函〔2026〕372号首次建立，覆盖电解铝、水泥熟料、合成氨、乙烯、甲醇 5 个细分行业，按产品碳足迹核算规则对标），与能效领跑者机制、对象、对标基准均不同，符合工具级拆分标准；能效领跑者与碳效领跑者不再共享上位统一制度名。
- Implementation: CN/EN 自愿措施 CSV、生成脚本 ROW_TRANSLATIONS、证据日志已同步。母公司工具 12 个字段重写为仅含能效领跑者内容（目标=能源效率，减缓相关性=间接，管理机关删除市场监管总局计量司，受规制资产/代理方/受规制活动/要求说明/参与激励/监测等字段删除碳效内容，描述与最近修订（详情）删除碳效领跑者条款）；S001 描述与政策包中的制度名改为能效领跑者制度；S002 整行改为 CHNVIIVBRI06S000（Policy Instrument ID 与工具/子方案=工具），描述首句由"新列入能效、碳效领跑者制度"改为"能效领跑者制度下 2026 年度新增的碳效对标遴选机制"。法律文件名称与最近修订（详情）中引用的《关于组织开展2026年度重点行业能效、碳效领跑者企业推荐工作的通知》系正式文件名，保留原文。证据日志 57 行更新（VBRI03S002 49 行改名+制度名替换、VBRI03S000 6 个字段取值、S001 描述/政策包 2 行）。

## S11 GB 55015 通用规范拆分 — 已执行

- Requested item: 路径与工具设置调整建议 S11：CHNFRMCBCI01S000（GB 55015-2021 建筑节能与可再生能源利用通用规范）拆分为多个独立工具。
- Decision (27/11/2026): adopt and implement — GB 55015-2021 不再作为单一工具记录，改为政策包（建筑节能与可再生能源利用通用规范（GB 55015-2021）/ General Code for Energy Efficiency and Renewable Energy Application in Buildings (GB 55015-2021)），其下拆出 3 个工具：(1) CHNPRFMEBI01S000 建筑整体能源绩效标准（绩效标准/建筑最低能源绩效标准（MEPS）路径，沿用原 ID 号段 MEB 已随 S10 转给数据中心标准，故整体建筑工具使用新序号 MEB01）；(2) CHNPRFBETI01S000 建筑围护结构热工性能标准（绩效标准/新设路径 BET，CCPID 自设路径）；(3) CHNTECBRII01S000 建筑可再生能源系统配置要求（技术标准/新设路径 BRI，CCPID 自设路径）。
- Reason: 原工具把整体能耗限额、围护结构热工、可再生能源系统三类机制不同的强制要求合为一格，与工具=单一机制的行单位不符；建议书亦指出"建筑最低能源绩效标准路径下只有数据中心能效标准、却没有一般建筑整体能源绩效标准"的结构空缺。整体能耗/碳排放限额（新建居住/公共建筑设计能耗较 2016 年基准平均降低 30%/20%、碳强度平均降低≥7 kgCO₂/(m²·a)）符合 MEB 定义（建筑能源消耗不得超过某一最高水平）；围护结构传热系数/遮阳系数限值属绩效标准；可再生能源强制安装（新建建筑装太阳能系统，≥2 万 m² 公共建筑/≥10 万 m² 居住建筑装地源热泵或其他可再生能源）属技术标准。原拟另设的"建筑用能系统绩效标准"路径不设（与设备类 MEPS 重复，按裁决放弃）。
- Implementation: CN/EN 规制工具 CSV 各删除 CBC 行、插入 3 行（MEB01/BET01 插在 DCM01 后，BRI01 插在 RCP01 后）；GHG 覆盖量化数据（24.7 亿吨 CO₂/22.1%）保留在整体建筑工具上，BET/BRI 两工具注 N/A 并指向 MEB01；政策包字段=规范全名；3 个工具描述互引兄弟工具 ID。schema.yaml known_codes（BET/BRI）、绩效标准组与技术标准组依赖、全局路径列表各插入 2 项；approaches_en/cn.md 新增 BET/BRI 定义行（CCPID 自设路径标注）与缩写行；生成脚本删除 CBC ROW_TRANSLATIONS 条目、新增 3 条目及 3 个路径映射键；validate_dataset.py 路径映射新增 3 键；export_workbooks.py 行高键由 CBC 替换为 3 个新 ID。验证：validate_dataset.py 106 个问题全部为既有基线（102 个非官方 URL 警告、2 个空白模板格、2 个已终止表法律链接），无新增问题。

## S61-71 IFCMA 对应状态重核与新增对应列 — 已执行

- Requested item: 建议书第五节 S61-71——重新核定 107 条路径的 IFCMA 对应状态（直接对应/细分路径/新增路径三类）、修正与 IFCMA 参考数据集不一致的标记，并在路径汇总表新增"IFCMA对应路径或组别"列。
- Decision (27/11/2026): adopt and implement — (1) 三值状态体系替代原"直接对应/扩展路径/CCPID 特有路径"：直接对应（Direct match，IFCMA 已有对应路径且机制定义基本一致）、细分路径（Disaggregated approach，对 IFCMA 已有路径进一步细分）、新增路径（Additional approach，IFCMA 参考分类中尚未单独列出的政策路径）；原 60 条"扩展路径"不纯改名，逐条重审拆入细分/新增两类。经逐条重审，136 条在列路径最终为直接对应 55、细分路径 55、新增路径 26。(2) 新增列"IFCMA对应路径或组别"（EN: IFCMA reference approach or group）记录最接近的 IFCMA 路径名；无路径对应但机制落入 IFCMA 组别时记"组别名（group）"（如补贴（组别）、框架性规制（组别））；5 条行政定价路径及绿标体系/可持续金融分类/自愿碳中和方法记 N/A。(3) 按建议书修正：可再生电力 CfD 直接对应（IFCMA 已有 Renewable electricity contract for difference）；烹饪/照明/空间制冷/热水系统 MEPS 直接对应（MEPS for cooking systems / lighting systems / spatial cooling / water heating）；电动机 MEPS 路径直接对应但组别差异在对应列注明（IFCMA 参考 Excel 归 Technology standards，CCPID 归绩效标准，符合 IFCMA 2024 方法学定义，不机械照搬）；公共资本投资支持记新增路径、对应列记"Public investment（组别）"（IFCMA 只有组别无同名路径）；行政定价 5 条记新增路径（2024 方法学未单设组别）。
- Reason: 原"CCPID 特有路径"表述过强（IFCMA 未收录不等于他国无类似政策）；"扩展路径"混合了"对 IFCMA 路径的细分"与"IFCMA 未列出的新机制"两种性质，二者国际可比性含义不同，需分开标记。新对应列提高分类透明度，支持后续按 IFCMA 参考分类聚合的定量研究。
- Implementation: (1) inputs/classification/approaches_en.md 主表扩为 6 列（新增 IFCMA reference approach or group），136 行状态全部更新，删除 CBC 定义行与缩写行（该路径已随 S11 拆分退役）；CTR/VCP 定义内"CCPID-specific approach, not typical of the IFCMA typology"措辞改为"Additional approach not separately listed in the IFCMA reference classification"。(2) approaches_cn.md 定义表扩为 5 列（新增 IFCMA对应状态、IFCMA对应路径或组别），删除 CBC 行，中文措辞同步（CCPID新增路径，IFCMA参考分类中尚未单独列出）。(3) classification structure.md 规则 6 改为三值状态+对应路径或组别的记录要求。(4) export_workbooks.py：CN/EN 路径汇总表头各加一列（列宽 36）；图例改为三值状态定义（CN 取建议书原文）；IFCMA_STATUS_CN 三值映射；新增 IFCMA_REF_CN 词典与 ifcma_ref_cn()（自引用→中文路径名、组别引用→组别（组别）译文、N/A→N/A，EN 表为唯一权威源）；APPROACHES_DATA_ROW_HEIGHTS 由内容重新生成（旧 89 行位置列表在 2026-11-26 已与 108 行实际输出错位，改为按 EN 定义列 95 字符/行、CN 定义列 47 字符/行估算换行行数 × 14.25 磅）。(5) schema.yaml、generate_english_from_chinese.py、validate_dataset.py 删除 CBC 路径键（路径已退役）。(6) evidence_log.csv 同步 2 行 DRM 描述字段（与 CSV 现状一致，此前遗留旧措辞）。

## S72/S73 补贴定义拓宽与标签组改名 — 已执行

- Requested item: 建议书第六节 S72（"补贴"定义过窄，建议改为涵盖无偿支付、价格支持、优惠融资、风险缓释的广义定义）、S73（"比较性能效标签"组别改为"标签（Labels）"，为未来强制性碳足迹标签等预留）。
- Decision (27/11/2026): adopt and implement — 补贴定义采用建议书表述并在末句注明"实际编码需注意与公共投资的边界"；组别 CN 名改为"标签"（EN 保持 Labels，与 IFCMA 方法学一致），定义同步拓宽为环境绩效标签（如能效、碳排放），现有建筑能效标签、产品和电器能效标签、车辆能效标签三个路径不变。
- Reason: 现库已收录贴息、央行再贷款、CfD 等金融类工具，原"无偿支付"定义无法涵盖；标签组改名后与 2024 IFCMA 方法学的 Labels 组对齐，可容纳未来碳标签类工具。
- Implementation: inputs/template_cn.xlsx 类别与组别 D2（补贴定义）、C12（组别→标签）、D12（定义拓宽）；概览 C20/D20/H54-N54 共 9 个静态 COUNTIF(S) 公式组别名同步（display 标签此前已由人工改好，本次仅对齐公式）；inputs/template_en.xlsx Categories and groups D2/D12；CN 信息工具 CSV 3 行组别→标签；approaches_cn.md 组别标题改名（验证器 CN 组别白名单随之更新）；generate_english_from_chinese.py 组别映射键、export_workbooks.py 排序键与 SUMMARY_LAYOUT 两处组名元组、generate_webpage.py 过期映射同步。验证：validate 问题数仍为既有基线 106 项，无新增。

## S25-27/S33-43 信息与自愿路径合并、改名与工具迁移（可选优化批次）— 已执行

- Requested item: 建议书可选优化批次 S25（绿色标准体系路径与工具删除）、S26（企业绿色采购指南移入信息工具）、S27（绿色债券标识与可持续发展挂钩债券标识新设"可持续金融产品标准与标识"路径）、S33/34/S37-43（7 条路径改名与 2 组信息工具路径合并）。
- Decision (27/11/2026): adopt and implement — 全部采纳。(1) 路径改名（代码保留）：低排放机械购置补贴→低排放设备购置补贴（MPS01）；技术应用推广奖励（以奖代补）→技术应用绩效奖励（TDR01/03）；甲烷排放限值→甲烷排放标准（MTL01）；船舶碳强度管理→船舶碳强度标准（SCM01）；农业污染管控→畜禽养殖环境管理要求（APC01）；生态系统保护制度→生态系统保护与土地利用限制（ECM01/02/03）；自愿碳中和方法→自愿性温室气体管理标准（VCN01）。(2) 路径合并：技术推广目录（TPC）并入技术指南，新路径"技术指导与推广"（TGC 代码保留，TPC01-05→CHNCBATGCI07-11）；公众宣传教育活动（PAC）与公民行为规范（COC）合并为"公众意识与行为引导"（PAC 代码保留，COC01→CHNCBAPACI06）。(3) S26 企业绿色采购指南移入信息工具：CHNVIIVPGI01S000→CHNCBATGCI12S000（组别=能力建设与公众意识、路径=技术指导与推广；原参与激励并入能力建设详情，信息类字段按商流通函〔2014〕973号通知填写，无合规监测/执行）。(4) S27 绿色债券标识、可持续发展挂钩债券标识移入新设路径"可持续金融产品标准与标识"（SFP，新增路径，IFCMA对应列记 Voluntary information instruments (group)）：CHNVIIVLBI08/09S000→CHNVIISFPI01/02S000。(5) S25 删除绿色标准体系路径与工具 CHNCBAGSSI01S000。
- Reason: 技术推广目录与技术指南机制同质（均为发布、推广先进适用技术信息并引导采纳），合并减少路径碎片；公众宣传教育活动与公民行为规范同为面向公众的行为引导工具，合并后与 IFCMA 路径对位更清晰；企业绿色采购指南为政府部门发布的指导性文件（无奖励资金、无承诺机制），按机制应归信息工具而非自愿措施；绿色债券/可持续发展挂钩债券标识是金融产品层面的标准与标识工具，与面向实物产品、建筑、组织的自愿性认证标识性质不同，且机制已趋成熟，故单设路径；绿色标准体系在本库无独立机制工具（绿色工厂/园区已由标杆与认定类工具覆盖），路径与工具一并删除。改名使路径名称与规制对象更精确：设备不限于机械；"限值/管理"改为"标准"与绩效标准组对齐；畜禽养殖与生态系统保护路径名称点明环境管理与土地利用限制的实际规制内容。
- Implementation: CN/EN 六类 CSV 同步（经济 3 行、规制 6 行改名；自愿 VCN 改名 + VLB08/09 重键 + 删除 VPG01；信息 6 重键 + 15 路径改名 + 删除 GSS01 + 插入 TGC12）；SECI01 工具联动及船舶能耗数据报告路径定义中的船舶碳强度交叉引用同步改名。generate_english_from_chinese.py 路径映射删 7 键（技术推广目录/技术指南/公众宣传教育活动/公民行为规范/绿色标准体系/自愿碳中和方法/自愿性采购指南）增 4 键（技术指导与推广/公众意识与行为引导/自愿性温室气体管理标准/可持续金融产品标准与标识），ROW_TRANSLATIONS 7 键重命名、GSS01 条目删除、相关字段值更新。validate_dataset.py 4 个 VALUE_ALIASES 更新。schema.yaml known_codes 与组别依赖、全局路径列表同步（含 SFP 插入、TPC/COC/GSS/VPG 删除）。export_workbooks.py OVERVIEW_ROW_HEIGHTS 10 处键更新。approaches_en/cn.md 主表 6 行全行改写、3 行名称替换、4 行删除、SFP 定义行插入及交叉引用修正，缩写表 14 处同步。evidence_log.csv 8 行重键（TPC05×2、VPG01、VLB08×2、VLB09×3）、7 处陈旧字段值修正（MPS01/TDRI01×2/TDRI03/CBII06×2/LFF01）、8 行陈旧公共投资/采购字段删除，updated_at=2026-11-27。验证：validate_dataset.py 106 个问题全部为既有基线（102 个非官方 URL 警告、2 个空白模板格、2 个已终止表法律链接），无新增问题。

## 补贴类审查三（补充遗漏）：新增 FIT/CLG/EIS/ESP 四工具 + 4 项不纳入 — 已执行

- Requested item: 补贴类政策工具审查意见（裁决文件 review/subsidy_review_decisions_20261201.md）第三节：补充存量可再生能源电价补贴、CDM Fund 优惠贷款和担保、中央预算内投资企业投资补助、轮作休耕补助 4 个遗漏工具；耕地地力保护补贴、渔业资源养护补贴、渔民减船转产补贴、一般农业保险保费补贴不纳入。
- Decision (01/12/2026): adopt and implement — (1) 新增 CHNSUBFITI01S000 存量可再生能源电价补贴（补贴—可再生电力上网电价补贴 FiT，直接），范围限定存量项目（2021 年前纳入补贴目录、仍按电价附加结算），与 CHNSUBECDI01S000 新能源可持续发展价格结算机制（新机制）区分。(2) 新增 CHNSUBCLGI01S000 中国清洁发展机制基金优惠贷款和担保（补贴—优惠贷款、贷款担保和信用支持 CLG，直接）；基金股权投资已由 CHNPIVGIFI02S000（公共投资—政府投资基金）覆盖，不重复。(3) 新增 CHNSUBESPI07S000 耕地轮作休耕补助（补贴—生态系统服务付费 ESP，减缓相关性"间接"，needs_human_review=true）。(4) 中央预算内投资企业投资补助：原则采纳，经人工确认新增"企业投资补助"（Enterprise investment subsidy，EIS）路径（细分路径，IFCMA 参考组别：补贴），新增 CHNSUBEISI01S000。(5) 耕地地力保护补贴、渔业资源养护补贴、渔民减船转产补贴、一般农业保险保费补贴 4 项不纳入。
- Reason: 存量 FIT 为 IFCMA 定义的可再生电力上网电价补贴（2021 年新建项目平价上网后，存量项目补贴仍按电价附加结算，2026 年两批预算合计 500 亿元），运行机制独立于 CfD 型新机制；CDM 基金优惠贷款、融资性担保符合补贴—CLG 定义，与既有公共投资行不重复；轮作休耕为面向农户的生态系统服务付费，土壤碳汇/氮肥减投的减排途径方向为正但可归因证据尚待核实，故按裁决取"间接"+needs_human_review；4 项不纳入的农业/渔业补贴以生产支持、资源养护、风险保障为主要目的，无可信温室气体减排渠道，不纳入以减缓为范围的 CCPID。
- Implementation: CN/EN 经济工具 CSV 各插入 4 行（FIT01 插在 ECD01 后、CLG01 插在 CTR01 后、ESP07 插在 ESP06 后、EIS01 插在 LFF01 后）；证据日志新增 27 行（ESP07 相关 7 行 needs_human_review=true、EIS 相关 7 行），review_note=裁决依据：review/subsidy_review_decisions_20261201.md 三.2。取证核实：财综〔2011〕115号（2011-11-29 成文、2012-01-01 施行）、财税〔2016〕4号（2016-01-01 起附加 0.019 元/千瓦时）、财建〔2020〕4/5号（补贴清单与合理利用小时数）、发改价格〔2021〕833号（2021-08-01 起新建项目平价、不再补贴）、国家电网新能源云 2026 年度两批转付公告（合计 500 亿元）；中国清洁发展机制基金管理办法令第 59 号（2010-09-14 公布施行）、令第 111 号（2022-06-28 公布、2022-08-01 施行）；农农发〔2016〕6号（2016-06-24 成文）、农农发〔2019〕2号（试点扩至 3000 万亩、中央财政 63.1 亿元）。EIS 取证核实：发改环资规〔2025〕1228号（四类项目20%、基础能力东60/中70/西80/东北80）、发改农经〔2026〕713号（40%-100% 分档、储备林定额900/650元/亩且≤资本金50%、农业面源企业≤40%封顶8000万），与 CHNPIVCBII02S000/CHNPIVCBII05S000 政府投资部分交叉引用。配套：schema.yaml known_codes/组别依赖/全局路径列表新增 EIS；approaches_en/cn.md 新增定义与缩写行；validate_dataset.py 新增"企业投资补助"别名；export_workbooks.py APPROACHES_DATA_ROW_HEIGHTS 在 EIS 数据行位置插入 128.25。验证：validate_dataset.py 106 个问题全部为既有基线，无新增问题。

## 补贴类审查三（待人工确认事项）：新能源农机、轮作休耕补助减缓证据核实 — 已核实（2026-12-01）

- Requested item: 裁决文件 review/subsidy_review_decisions_20261201.md 待人工确认事项第二项：新能源农机（CHNSUBMPSI01S000）、轮作休耕补助（CHNSUBESPI07S000）的减缓证据核实（needs_human_review）。
- Decision (01/12/2026): 经公开信息检索核实，两项工具的温室气体减排途径均可信，维持减缓相关性"间接"（主目标非减缓），解除 needs_human_review。
- Reason: （1）轮作休耕——官方监测证实化肥减量途径：农业农村部耕地质量监测显示东北轮作区亩均化肥用量减少 6.3 公斤（减幅 24.5%，氮肥减 30.8%），降低 N2O 与化肥生产-运输环节排放；土壤有机质含量提高 2.4%（东北轮作区）至 6.5%（西南石漠化休耕区），形成土壤碳汇；黑土玉米大豆轮作固碳减排技术 2019—2024 年推广 418 万亩，温室气体排放量减少 10.5%—17.7%；太湖地区冬水田转稻麦轮作使 CH4 累积排放量降低 43%。主目标为藏粮于地、耕地质量保护，减排为协同效益，故维持"间接"。（2）新能源农机——基于生命周期评价的农机电能替代潜力研究（农业机械学报）显示电动农机替代柴油可大幅减少农业生产能耗与 CO2 排放（我国农用燃油年消耗约 2000 万吨、占成品油消耗约 10%）；国际 LCA 文献亦显示纯电动拖拉机使用阶段温室气体排放较柴油机低约 2/3 至 96%。主目标为农业装备现代化、产业发展，减排为协同效益，故维持"间接"。
- Implementation: 证据日志 8 行 pending 行（MPS01 减缓相关性 1 行、ESP07 描述/通过/生效/强度/预算/法律文件/限额 7 行）needs_human_review 由 true 改为 false，review_note 记录核实结论；新增 3 行核实证据（MPS01 减缓效果：农业机械学报 LCA 研究；ESP07 减缓效果×2：人民日报 2023-02-17 农业农村部监测数据、东北农业大学黑土轮作固碳减排技术）。CSV 数据无改动。裁决文件待人工确认事项全部处理完毕。

## 删除 IFCMA对应路径或组别 字段 — 已执行

- Requested item: 删去"IFCMA对应路径或组别"（IFCMA reference approach or group）字段及相应内容。
- Decision (01/12/2026): adopt and implement — 路径汇总/Approaches 表仅保留 IFCMA 对应状态（直接对应/细分路径/新增路径）一列；原参考路径/组别列全部删除。
- Reason: 该列与对应状态列信息冗余——状态列已标识路径与 IFCMA 分类的对应关系，参考路径/组别列仅补充未标准化的路径名，维护成本高且与 IFCMA 官方路径名称的对应关系易过时；保留状态列已足以支撑国际可比性。
- Implementation: approaches_en.md 主表 136 行、approaches_cn.md 主表 166 行删除末列（含 CN 第 226 行 6 格分隔符修正为 4 格），缩写表不受影响；classification structure.md 规则 6 删除参考路径/组别表述；export_workbooks.py 中英文表头删除末项、删除 IFCMA_REF_CN 字典与 ifcma_ref_cn() 函数、行组装与列宽同步。验证：路径汇总/Approaches 表 9 列（类别/组别/路径/缩写/定义/排放部门/减缓相关性/工具数量/IFCMA对应状态），对应状态列 42 直接/45 细分/23 新增无空值；validate_dataset.py 106 个问题全部为既有基线，无新增问题。

## CHNSUBTISI03S000 - 家电以旧换新、数码和智能产品购新补贴 — subscheme split（更新）

- Requested item: 2026-12-01 补贴类政策工具审核意见 四·TIS03：将家电以旧换新与数码和智能产品购新两类机制拆分为子方案（裁决见 review/subsidy_audit_opinions_decisions_20261201.md）。
- Decision (01/12/2026): adopt and implement — 父工具改名"家电以旧换新、数码和智能产品购新补贴"并按汇总口径改写；拆为 S001 家电以旧换新补贴 / S002 数码和智能产品购新补贴。取代本文件 2024 年条目"no subscheme split"的边界裁定。
- Rationale: 两类机制在交旧条件、产品范围、补贴上限上均不同：家电以旧换新要求交旧购新、6 类家电、按 15%（扣除各环节优惠后最终销售价格）补贴，上限 1500 元/件（2024—2025 年为 2000 元，2025 年空调最多 3 件），设能效门槛，减缓效果正向；数码和智能产品购新不要求交旧、4 类产品、上限 500 元/件，无交旧与能效门槛，旧设备去向不可归因，减缓效果未知。父行减缓相关性维持"间接"，减缓效果按子方案混合口径计为"未知"。
- IDs: CHNSUBTISI03S001/S002 = CHN + SUB + TIS + I03 + S001/S002。
- Source decision: S001 法律文件商办流通函〔2024〕397号（通过 24/08/2024）、商办流通函〔2025〕6号；S002 商办流通函〔2025〕7号（通过 13/01/2025，生效 20/01/2025）；最近修订 31/12/2025（商办流通函2025年第469号，2026 年全国统一标准）；终止 31/12/2026。
- Review flag: 无（拆分子方案时已按审核意见核对交旧条件、产品范围、上限与日期）。

## CHNSUBESPI08S000 - 国家重要湿地生态效益补偿

- Requested item: 2026-12-01 补贴类政策工具审核意见 三：国家重要湿地生态效益补偿（候选工具核验）。
- Decision (01/12/2026): include as one national-level policy instrument；减缓相关性"间接"；needs_human_review=true。
- Template: Economic instruments.
- Classification: Subsidy / Ecosystem service payments（生态系统服务付费）.
- Rationale: 财农〔2014〕9号建立中央财政湿地生态效益补偿试点（对因候鸟等野生动物保护造成的损失给予补偿），现行资金渠道为林业草原生态保护恢复资金（现行办法财资环〔2024〕159号，此前为财资环〔2022〕170号），湿地保护法第 36 条确立补偿制度；湿地（含泥炭地）碳汇路径可信（保护避免排干退化排放），但属间接（主目标为湿地保护与生物多样性）。与规制类 CHNFRMECMI03S000（湿地保护修复制度）不重复。
- Instrument boundary: one parent instrument; no subscheme split。
- ID: CHNSUBESPI08S000 = CHN + SUB + ESP + I08 + S000。
- Source decision: 财农〔2014〕9号（通过 30/04/2014，生效 01/06/2014）；财资环〔2022〕170号；财资环〔2024〕159号（最近修订 05/12/2024）；湿地保护法。
- Review flag: needs_human_review=true——现行资金办法湿地科目与年度资金规模待核验（2025 年中央财政安排林业草原生态保护恢复资金 665.71 亿元为总盘子，湿地分项未单独披露）；减缓证据为间接路径。
- 同轮核验不采纳的候选：地膜科学使用回收补助（减排路径遥远不可归因，继续观察）；农作物秸秆综合利用补助（仅政策清单不足建档，与既有工具重复风险）；非国有天然商品林停伐奖励（已整合入森林保护修复补助，由 ESP05 覆盖）；生态护林员补助（属政府购买劳务/就业扶贫，非以生态绩效为条件的补贴机制）；重点国有林区停伐相关贷款贴息（未发现独立中央财政贴息机制）。

## 2026-12-01 补贴类政策工具审核意见 — 字段修订（已实施）

- Decision (01/12/2026): adopt and implement，逐条判定见 review/subsidy_audit_opinions_decisions_20261201.md。
- CHNSUBCTRI01S000 碳减排支持工具：受规制主体 企业→金融机构（人民银行资金直接支持对象为金融机构，先贷后借；描述补充传导链与最终受益主体）。
- CHNSUBFITI01S000 存量可再生能源电价补贴：强度（数值）→N/A；强度（单位）→"元/千瓦时（上网电价与燃煤基准价差额）"；强度（详情）按差额核定口径改写，注明受项目类型、并网年份、补贴目录、合理利用小时数约束；0.019 元/千瓦时（电价附加征收标准）移入描述。限额字段维持差额口径。
- CHNSUBTISI01S000 老旧营运船舶报废更新补贴：父行减缓相关性 直接→间接（子方案混合，父行不跟随单一类别）。
- CHNSUBTISI07S002 汽车置换更新补贴——2.0升及以下燃油乘用车：预期减缓效果 正向→未知（置换不要求报废，旧车转售继续使用，净排放变化不可归因）。
- CHNSUBLFFI01S000 非常规天然气开发利用中央财政奖补：改名（原名"煤层气（煤矿瓦斯）开发利用中央财政奖补"与实际覆盖不符，财建〔2025〕35号覆盖煤层气、页岩气、致密气三类）；减缓相关性 直接→间接；预期减缓效果 正向→未知（煤矿瓦斯抽采甲烷减排为正，页岩气/致密气为化石增产，净效果不可归因）；"已享受其他电价补贴的上网发电部分不重复支持"写入描述。路径沿用"低排放燃料补贴"，通过日期维持最早建立日期 20/04/2007，2025 年修订记入最近修订。
- CHNSUBESPI05S000 天然林保护修复—森林保护修复补助：改名（原名"天然林保护工程"入沿革）；法律文件名称补充《林业草原生态保护恢复资金管理办法》；12.37 亿公顷等错误数据已清除，面积改亩口径，GHG 覆盖（绝对量）为 N/A。
- CHNSUBESPI02S000 森林生态保护修复补偿：补贴：年度预算/支出→N/A（公益林补偿与天然林保护修复补助整合后无法拆分单项口径），约 180 亿元/年历史口径移入描述。
- Files updated: outputs CSVs（CN+EN）、outputs/evidence_log.csv、generate_english_from_chinese.py（TIS03 子方案）；run_pipeline.py 6/6 通过，validate_dataset.py 106 个问题全部为既有基线，无新增问题。

## Approach rename: 需求响应市场参与规则 → 电力市场需求响应参与规则 / Electricity market participation rules → Electricity market demand response participation rules

- Decision (01/12/2026): 用户确认中英文双侧更名；code DRM 与工具 CHNFRMDRMI01S000 不变。
- Rationale: 中文原名缺"电力"限定且与其唯一工具名称不一致；英文原名 "Electricity market participation rules" 未体现"需求响应"，范围宽于该路径实际规制对象（需求侧资源参与批发市场交易），改后中英文逐词对应。IFCMA 对应关系不受影响——定义文本保留"directly corresponds to the electricity market regulations example under IFCMA Framework standards"表述，对应状态列仍为直接对应。GPC（可再生能源直接供电规则）与 GRM（绿色电力市场规则）经复核维持分设——前者规制专线直供的物理安排（发改能源〔2025〕650号/〔2026〕688号），后者规制组织化绿电交易（证随电走，发改能源规〔2025〕1656号），法律依据与规制行为均不同。
- Files updated: inputs/classification/approaches_cn.md（主表与定义）、approaches_en.md（主表与定义）、rules/schema.yaml（known_codes 与 allowed_values）、outputs/CCPID_cn_regulatory_instruments.csv 与 CCPID_en_regulatory_instruments.csv（路径单元格）、outputs/evidence_log.csv（方法/Approach 两行）、scripts/validate_dataset.py（CN-EN 路径对应表）、scripts/generate_english_from_chinese.py（DRM01 pin）。

## Group move: 能源计量要求 技术标准 → 框架性规制（工具 CHNTECEMRI01S000 → CHNFRMEMRI01S000）

- Decision (01/12/2026): 用户确认移入框架性规制；工具 ID 随组别代码调整为 CHNFRMEMRI01S000（TEC→FRM，沿用 S23/S24 迁移先例）；路径代码 EMR 与名称、IFCMA 对应状态（细分路径）不变。本裁定同时纠正 20261118 裁决（final_review_decisions_20261118.md 三）的执行偏差——原裁决即指定 CHNFRMEMRI01S000 / Framework standards，此前误实施为技术标准。
- Rationale: 按 IFCMA 定义，技术标准的核心判断标准是强制采用或禁止特定投入、技术或生产设计；框架性规制是对生产过程、管理流程或市场运行提出要求而不强制特定生产技术或绩效结果——IFCMA 框架性规制示例明确列举强制建立能源管理体系（如 ISO 50001）的要求。GB 17167-2025 的要求（按规定比例配备计量器具、建立能源计量管理制度、配备计量人员、保证数据准确可靠、检定校准）核心是建立计量管理和数据质量保障制度，为能源统计、能耗监测和节能监管提供基础，而非强制采用特定生产技术。计量器具是管理基础设施，不是生产投入或生产技术。与 EEM（企业能源管理义务）的边界维持：本工具规定计量基础设施与数据质量规则，EEM 规定完整的企业内部能源管理体系。
- Files updated: inputs/classification/approaches_cn.md 与 approaches_en.md（定义行改写为框架性规制表述并补充 IFCMA 依据）、rules/schema.yaml（组别依赖清单：从技术标准移除、加入框架性规制）、outputs CN/EN 规制 CSV（ID 与组别单元格）、scripts/generate_english_from_chinese.py（pin 键名与 Group/ID 值）、outputs/evidence_log.csv（原行 ID 更新 + 组别/ID 迁移两行）。

## Approach rename: 自愿性温室气体管理标准 → 自愿性碳中和框架 / Voluntary GHG management standards → Voluntary carbon neutrality frameworks

- Decision (01/12/2026): 用户确认中英文双侧更名；code VCN、组别（自愿性信息工具）、IFCMA 对应状态（新增路径）与工具 CHNVIIVCNI01S000（大型活动碳中和实施指南）均不变。
- Rationale: 该路径的唯一工具是大型活动碳中和实施指南——规制对象是以碳中和声明为目的的温室气体核算、减排与抵消方法论（先减排后抵消、合格碳抵消准则、第三方核查），而非一般性的温室气体管理披露。原名 "Voluntary GHG management standards" 范围过宽（覆盖管理、披露等一般性温室气体管理行为），"自愿性碳中和框架" 与工具名称、VCN 代码及定义文本（framework 表述、碳中和声明聚焦）更为一致；后续如收录 ISO 14068/PAS 2060 类通用碳中和标准，该名称亦具有容纳力。IFCMA 对应关系不受影响（原即新增路径）。
- Files updated: inputs/classification/approaches_cn.md（定义行与名称/代码表）、approaches_en.md（定义行与缩略表）、rules/schema.yaml（known_codes、组别依赖清单、全局列表）、outputs/CCPID_cn_voluntary_approaches.csv 与 CCPID_en_voluntary_approaches.csv（路径/Approach 单元格）、outputs/evidence_log.csv（方法/Approach 两行）、scripts/generate_english_from_chinese.py（路径映射与 VCN pin）、scripts/validate_dataset.py（CN-EN 路径对应表新增条目）。

## 森林工具边界校准：ESPI02/ESPI05 维持分立并按财资环〔2024〕159号校准（已实施）

- Decision (01/12/2026): 用户提出"森林生态保护修复补偿 与 天然林保护修复—森林保护修复补助 是否应为一个工具"。经原文复核（财资环〔2024〕159号，2024-12-05修订印发、废止财资环〔2024〕39号；黑龙江实施办法并轨条款）判定：**维持两个分立工具，不合并**。
- Rationale: 159号第七条（三）在同一支出科目"森林生态保护修复补偿支出"下明确保留两个分项且机制不同——森林保护修复补助（地方统筹，因素法：数量50%/质量10%/生态贡献5%/国有林区转型发展35%，国有林业单位民生兜底，对应ESPI05）与非国有林生态保护补偿补助（按非国有国家级公益林和已落实管护责任的非国有天然商品林面积和补助标准测算，对应ESPI02）。39号（2024-05）曾将科目整体挂靠天然林规划，159号修订反而将两分项明确分立——中央层面最新意图为区分管理。两工具法源（森林法第七条 vs 第三十二条+厅字〔2019〕39号）、沿革（2001/2004基金 vs 1998/2000工程）、机制（面积×标准直补 vs 任务统筹）、受益主体（非国有林权人 vs 国有林业单位）均不同，符合本库分立规则。
- 实施内容：
  - CHNSUBESPI02S000 改名：森林生态保护修复补偿 → **非国有林生态保护补偿补助**（EN: Non-state forest ecological protection compensation subsidy；原制度名森林生态效益补偿保留于描述与沿革）。行内按159号校准为非国有口径：强度 16 元/亩/年（国有10元/亩移入沿革，注明2024-12起并入森林保护修复补助统筹）；覆盖增加"已落实管护责任的非国有天然商品林停伐奖励"（159号第七条）；受规制主体 家庭；企业（移除政府）；补贴分配机制改按159号第十四条面积×标准测算；支持期限注明资金实施期限至2027年。
  - CHNSUBESPI05S000 天然林保护修复—森林保护修复补助：受规制主体 企业；政府（移除家庭）；受规制资产/活动明确国有林区线（国有林管护、社保、政社、抚育、停伐统筹）；非国有天然商品林停伐奖励归属修正为ESPI02线（更正 subsidy_audit_opinions_decisions_20261201.md 第36行既有归属）；补贴分配机制更新为159号第十四条因素法（50/10/5/35）；最近修订 23/07/2019 → 05/12/2024（159号，详情记录2019制度方案+159号+2025中长期规划三级沿革）。
  - 两行法律文件链接修正：ESPI02 由已废止的财资环〔2024〕39号公报页改为 159号官方页（forestry.gov.cn/c/www/lczc/599960.jhtml），39号公报页移入其他网页链接；ESPI05 其他网页链接补充159号官方页。
- Files updated: outputs/CCPID_cn_economic_instruments.csv 与 CCPID_en_economic_instruments.csv（ESPI02/ESPI05 两行）、outputs/evidence_log.csv、scripts/generate_english_from_chinese.py（FOREST_BOUNDARY_OVERRIDES）。



- Decision (02/12/2026): 一般性数码和智能产品购新补贴不纳入CCPID收录范围；已收录的数码和智能产品购新子方案（CHNSUBTISI03S002）删除，父工具改为只反映家电以旧换新补贴口径。
- Rationale: 数码购新补贴（商办流通函〔2025〕7号及2026年通知第469号中数码部分）不要求交旧、无能效门槛、主要目的为消费促进，无可信温室气体减缓路径，按CCPID收录口径（纳入要求存在可信的温室气体影响路径）应排除。家电以旧换新部分要求交旧购新、设能效门槛，减缓路径明确，保留。
- 实施内容：删除 CHNSUBTISI03S002 行及其证据条目；父工具 CHNSUBTISI03S000 更名为家电以旧换新补贴，描述、受规制资产、强度、补贴限额、管理机构、法律文件等字段同步只反映家电子方案口径，父行减缓效果 未知→正向。依据：review/economic_instruments_review_decisions_20261202.md 第六节。
- 实施补记（02/12/2026，管线验证）：数码子方案删除后，剩余子方案 CHNSUBTISI03S001（家电以旧换新补贴）与父工具范围完全一致（同名、同强度、同支持期限），不再承载拆分信息。为符合"父工具+子方案需承载差异化信息"的库口径，删除 S001 行及其证据条目；其独有的合规计算方法II细节（2024-2025年2级15%、1级另加5%、每件2000元）与行动方案网页链接（gov.cn 202403）并入父行 CHNSUBTISI03S000。TIS03 由此成为单行工具，与其同族工具 TIS02/TIS04/TIS06 结构一致。
## 排除记录：国家重点研发计划“碳达峰碳中和关键技术研究与示范”重点专项（2026-12-03）

- Decision (03/12/2026): 国家重点研发计划“碳达峰碳中和关键技术研究与示范”重点专项不纳入CCPID收录。
- Rationale: 该专项由科技部于“十四五”期间设立并组织实施，2022年后未再发布新的年度项目申报指南，已无持续有效的资助活动，不满足收录所需的现行有效依据；其延续安排不明。依据：review/government_ic_review_decisions_20261203.md 第五节。

## 收录：AFOLU/废弃物/大气政策工具建议第1批四项（2026-12-14）

- Decision (14/12/2026): 采纳外部建议文档（CCPID_AFOLU_Waste_Air_Pollution_Policy_Instrument_Recommendations.docx）中四项无争议新工具并录入；文档其余条目判定：地膜科学使用回收补助与农作物秸秆综合利用补助维持 2026-12-01 补贴审核否决（见 subsidy_audit_opinions_decisions_20261201.md）；垃圾焚烧发电价格不单独收录（已由存量可再生能源电价补贴 CHNSUBFITI01S000 覆盖）；中央财政大气污染防治资金不收录（与清洁取暖补贴重复、减缓路径不可归因）；生态保护修复中央预算内投资专项更新至2026办法已实施（CHNPIVCBII05S000）。四项全部 needs_human_review=true。

### 1. 生活垃圾填埋场污染控制标准（GB 16889-2024）→ CHNPRFMTLI02S000

- Template: Regulatory instruments；Classification: 绩效标准 / 甲烷排放标准；减缓相关性"直接"。
- Rationale: GB 16889-2024（生态环境部、市场监管总局2024-07-23联合发布，2024-09-01实施，代替GB 16889-2008）第5.4条首次设立填埋气甲烷收集与控制要求（导排系统；设计填埋量≥250万吨且填埋厚度>20米须建设填埋气利用或火炬燃烧设施；规模以下采用准好氧填埋或火炬燃烧、生物覆盖、生物滤池等），直接规制CH4排放；2024版为首次设立该要求，故最近修订取2024版日期，通过/生效取最早前身GB 16889-1997（1997-07-02发布/1998-01-01实施）。
- Source decision: MEE公告页 + openstd GB 16889-1997 页面（日期证据）。
- Review flag: 5.4条条文措辞请对照正式文本核验；合规执行依据为生态环境法典及固废污染防治规定，待正式施行后核验。

### 2. 污染治理中央预算内投资专项 → CHNPIVCBII08S000

- Template: Government I&C；Classification: 公共投资 / 公共资本投资支持；减缓相关性"间接"。
- Rationale: 发改环资规〔2024〕337号（2024-03-17印发，有效期5年，废止655号）以投资补助支持城镇环境基础设施（垃圾焚烧、厨余资源化、危废集中处置等）、水污染治理和节水、重点行业清洁生产改造等；CH4（焚烧替代填埋、厨余利用）与CO2（清洁生产节能）路径可信但间接。
- Review flag: 各区域支持比例（东40/中60/西和东北70、清洁生产15%、危废20%、单项目≤1亿元、全额补助地区）据检索摘要填写，请对照337号正式文本核验。

### 3. 重点生态保护修复治理资金 → CHNPIVCBII09S000

- Template: Government I&C；Classification: 公共投资 / 公共资本投资支持；减缓相关性"间接"；终止日期 31/12/2030。
- Rationale: 财资环〔2026〕7号（2026-01-07印发，替代财资环〔2024〕6号，实施期限至2030年底）为中央财政转移支付，支持山水林田湖草沙一体化保护修复与历史遗留废弃矿山生态修复；"十五五"按比例奖补加限额封顶（山水省内75%/≤20亿元、跨省80%/≤25亿元、矿山60%/≤3亿元）。与生态保护修复中央预算内投资专项（CHNPIVCBII05S000，中央预算内投资渠道）为不同资金渠道，负面清单明确排除双重支持。通过/生效日期取最早前身财建〔2016〕876号（2016-12-08成文/12-09印发，自印发之日起施行）。
- Source decision: MOF财资环〔2026〕7号页 + 财政部文告2017年第3期（财建〔2016〕876号日期证据）。
- Review flag: 奖补标准与负面清单请对照财资环〔2026〕7号正式文本核验。

### 4. 农业面源污染治理建设项目 → CHNPIVCBII10S000

- Template: Government I&C；Classification: 公共投资 / 公共资本投资支持；减缓相关性"间接"。
- Rationale: 沿革自2021-09-16农业绿色发展中央预算内投资专项管理办法（发改农经规〔2021〕1273号，确立长江经济带和黄河流域农业面源污染治理支持）；2024年整合入农业中央预算内投资专项（发改农经规〔2024〕744号，2024-05-31印发）。畜禽粪污资源化利用与化肥农药减量增效的CH4/N2O路径可信但间接。
- Review flag: 强度85%/40%及单县≤8000万元依据农业农村部2026年中央财政强农惠农富农政策清单，与2026年项目储备指南按区域分档口径（政府项目东70/中80/西和东北90%）不一致，需以正式管理办法核验；已实施过相关整县推进项目的县原则上不列入支持范围。

- Files updated: outputs/CCPID_cn_regulatory_instruments.csv（PRFMTL02）、outputs/CCPID_cn_government_i_c.csv（CBII08/09/10）、outputs/evidence_log.csv、scripts/generate_english_from_chinese.py（ROW_TRANSLATIONS 四项）。
