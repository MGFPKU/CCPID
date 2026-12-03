# Field Dictionary

Source: `inputs/attribute definitions.xlsx`

## Policy Instrument ID

- Field name: Policy Instrument ID
- Attribute type: Identification
- Definition: Indicates the policy instrument ID, following a pattern encoding country, type, approach, and a sequential number (e.g., `CHNTRAETSI01S000`)
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Instrument / subscheme

- Field name: Instrument / subscheme
- Attribute type: Identification
- Definition: Indicates whether the row corresponds to an Instrument or a subscheme or policy variation of a particular policy instrument
- Allowed values:
  - Instrument
  - Subscheme
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Group

- Field name: Group
- Attribute type: Classification
- Definition: Indicates the group to which the instrument is related
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - taxes, subsidies, technology standards, etc
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Approach

- Field name: Approach
- Attribute type: Classification
- Definition: Indicates the approach to which the instrument is related
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - carbon tax, EV purchase subsidy, Bans and phase-outs of fossil fuel heating systems, etc
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Emission sector

- Field name: Emission sector
- Attribute type: Classification
- Definition: Indicates the emission sector, determined by the assets and activities regulated by the instrument and their corresponding GHG emission sources (referencing IPCC emission source categories)
- Allowed values:
  - Energy, transport, buildings, industry, AFOLU, waste, cross-sectoral
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
  - End-use product energy-efficiency standards are assigned by the emission source at the use stage, not by the manufacturing industry of the producer.
  - Energy production, processing, conversion, transmission and distribution, and fossil fuel extraction are assigned to Energy (the energy supply and conversion stage).
  - Instruments covering multiple sectors may list multiple sectors.
  - Comprehensive instruments spanning all sectors are assigned to Cross-sectoral.
  - Building energy efficiency, building envelope thermal performance and building renewable energy configuration standards are assigned to Buildings; Industry applies only to instruments directly targeting industrial production processes and industrial energy consumption.
- Common mistakes:
  - Not specified in source workbook.

## Sub-sector

- Field name: Sub-sector
- Attribute type: Classification
- Definition: Specifies the sub-sector(s) under the "Emission sector" when applicable; otherwise, use the same designation as the "Emission sector".
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Coal, solar power, wind power, hydrogen, nuclear power, steel, cement, automobile, battery, etc.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Domestic name

- Field name: Domestic name
- Attribute type: Policy description
- Definition: Indicates the instrument name in its original language
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## English name

- Field name: English name
- Attribute type: Policy description
- Definition: Indicates the instrument name in English
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Policy package

- Field name: Policy package
- Attribute type: Policy description
- Definition: Indicates the name of the policy package that introduces the instrument, if applicable
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Description

- Field name: Description
- Attribute type: Policy description
- Definition: Provides a brief description of the instrument, its main operation mechanism and specific design features
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Objective

- Field name: Objective
- Attribute type: Policy description
- Definition: Indicates the instruments policy objective(s) as explicitly stated in the legislation
- Allowed values:
  - Climate change mitigation
  - Non-fossil energy
  - Energy efficiency
  - Green economy
  - Technological innovation
  - Energy security
  - Pollution control
  - Ecological protection
  - Biodiversity protection
  - Natural resource protection
  - Circular economy
  - Climate change adaptation
  - Green finance
  - Electrification
  - Industrial development
  - Green consumption
  - Information disclosure
  - Public awareness
  - Ozone layer protection
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice)
- Common mistakes:
  - Not specified in source workbook.

## Mitigation relevance

- Field name: Mitigation relevance
- Attribute type: Policy description
- Definition: Indicates whether the policy instrument is a climate change mitigation one or a mitigation-relevant one. "Direct" means it is a mitigation instrument which explicitly intends to reduce or remove GHG emissions. "Indirect" means it is a mitigation-relevant instrument which may induce changes in emissions (positive or negative) without necessarily having emission reductions or removals as a primary goal.
- Allowed values:
  - Direct
  - Indirect
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Jurisdiction level

- Field name: Jurisdiction level
- Attribute type: Administrative information
- Definition: Indicates at which jurisdiction level the instrument is applied.
- Allowed values:
  - National
  - Sub-national
  - Supra-national
  - Special economic zone (SEZ)
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Jurisdiction name

- Field name: Jurisdiction name
- Attribute type: Administrative information
- Definition: If subnational, special economic zone or supranational, indicates the name(s) of the jurisdiction(s) the instrument applies to
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Adoption date

- Field name: Adoption date
- Attribute type: Administrative information
- Definition: Indicates the date when the legislation is approved
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - in the format of dd/mm/yyyy
  - Precision convention: when the official source is precise only to the month, the first day of that month is used as the representative value (a precision convention, not a verified effective day); the evidence log records the source precision.
- Common mistakes:
  - Not specified in source workbook.

## Start date

- Field name: Start date
- Attribute type: Administrative information
- Definition: Indicates the date of entry into force/ when the instrument became or will become legally binding
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - in the format of dd/mm/yyyy
- Common mistakes:
  - Not specified in source workbook.

## End date

- Field name: End date
- Attribute type: Administrative information
- Definition: Indicates the last date on which the policy instrument remains in force, where applicable
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - in the format of dd/mm/yyyy
- Common mistakes:
  - Not specified in source workbook.

## Last revision

- Field name: Last revision
- Attribute type: Administrative information
- Definition: Indicates the date (dd/mm/yyyy) of the last change of the instrument and details of revisions, if applicable
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Last revision (Details)

- Field name: Last revision (Details)
- Attribute type: Administrative information
- Definition: Provides details on the last revision, if applicable
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Status

- Field name: Status
- Attribute type: Administrative information
- Definition: Indicates whether the instrument is in force, scheduled, ended, or non-existent
- Allowed values:
  - in force
  - scheduled
  - ended
  - non-existent
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Administrating authorities

- Field name: Administrating authorities
- Attribute type: Administrative information
- Definition: Indicates who oversees the implementation of the instrument
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Regulated asset

- Field name: Regulated asset
- Attribute type: Policy regulatory base and intensity
- Definition: Indcates the good(s) or asset(s) that the instrument regulates
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
  - refers to non-exhaustive list in [regulated asset]
- Common mistakes:
  - Not specified in source workbook.

## Regulated asset (Status)

- Field name: Regulated asset (Status)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates whether the regulated asset is newly sold or built or already existing
- Allowed values:
  - New
  - existing
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Regulated asset (Details)

- Field name: Regulated asset (Details)
- Attribute type: Policy regulatory base and intensity
- Definition: Asset type, which can take various forms depending on asset. Could include enginge types, or other technological specifications
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Regulated asset (Other)

- Field name: Regulated asset (Other)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates any other details that are relevant to define the regulated asset
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Regulated asset (Cut-off range)

- Field name: Regulated asset (Cut-off range)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates a cut-off range, when applicabl,e which defines the eligibility of the Asset. A unit is provided when necessary (kWh, g of CO2, Currency etc.)
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Regulated agent

- Field name: Regulated agent
- Attribute type: Policy regulatory base and intensity
- Definition: Provides information relative to the regulated agent affected by the policy instrument
- Allowed values:
  - Households
  - Firms
  - Governments
  - Non-governmental organisations
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Regulated agent (Details)

- Field name: Regulated agent (Details)
- Attribute type: Policy regulatory base and intensity
- Definition: Provides additional information about the regulated agent
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Regulated activity

- Field name: Regulated activity
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates the regulated activity in which the policy instrument intervenes
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
  - refers to non-exhaustive list in [regulated activity]
- Common mistakes:
  - Not specified in source workbook.

## Regulated activity (Details)

- Field name: Regulated activity (Details)
- Attribute type: Policy regulatory base and intensity
- Definition: Provides any other details that are relevant to describe the regulated activity
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Intensity (Value)

- Field name: Intensity (Value)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicate the value of the instrument’s intensity as stated in the legislation. It can be a formula. The legal obligation imposed on, or the benefit provided for, the regulated agents. For many instrument types, this variable will capture a levels (e.g. tax rate, subsidy level, regulated thresholds etc.)
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Intensity (Unit)

- Field name: Intensity (Unit)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicate the unit (either currency or currency per unit) to complement the Intensity value
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Intensity (Year)

- Field name: Intensity (Year)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates the cut-off year at which point in time the rate collected was in force
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Intensity (Details)

- Field name: Intensity (Details)
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates additional information regarding the intensity, in case the intensity cannot entirely be captured in intensity value and intensity unit
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Requirement specification

- Field name: Requirement specification
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates whether there is a direct requirement tied to the intensity not captured in the regulated asset, agent or activity
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Compliance calculation methodology I

- Field name: Compliance calculation methodology I
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates whether the instrument applies to each regulated asset, or an aggregate of assets (e.g. their aggregate production, operation or sale)
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Compliance calculation methodology II

- Field name: Compliance calculation methodology II
- Attribute type: Policy regulatory base and intensity
- Definition: Indicates the approach/rules used to assess compliance with the instrument requirement
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Annual revenue

- Field name: Annual revenue
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the tax revenue of the recorded tax
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Earmarked revenue

- Field name: Earmarked revenue
- Attribute type: Economic instruments-specific attributes
- Definition: It indicates if a policy is financed by the revenue of the recorded tax, if applicable. It indicates the instrument or fund benefiting from this earmarking as well as the share in percentage of the revenue being earmarked to this instrument or fund. The absence of percentage figure indicates that the revenue is transferred to the general budget
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Annual revenue forgone

- Field name: Annual revenue forgone
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the estimated loss in tax revenue due to the recorded tax incentive
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Subsidy: annual budget/ expenditure

- Field name: Subsidy: annual budget/ expenditure
- Attribute type: Economic instruments-specific attributes
- Definition: Provides details on the financial allocation or budget earmarked in the year preceding the data collecting
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Subsidy: Limit

- Field name: Subsidy: Limit
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the overall financial allocation, budget earmarked over the entire duration of the instrument, the amount of assets subsidised (capacity limit), the time horizon of the subsidy or other limits on totals for the subsidy
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Subsidy: Floor or ceiling

- Field name: Subsidy: Floor or ceiling
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the minimum or maximum limits set for subsidies, indicating the lower and upper bounds within each subsidy amounts must fall
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Subsidy: distribution mechanism

- Field name: Subsidy: distribution mechanism
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the mechanism by which the subsidy is awarded
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Subsidy: Support duration

- Field name: Subsidy: Support duration
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the length of the subsidy over time
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: Type

- Field name: Trading System: Type
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the type of the recorded trading system, i.e., trading of permits or credits
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: cap

- Field name: Trading System: cap
- Attribute type: Economic instruments-specific attributes
- Definition: If a cap-and-trade system, the upper limit or cap imposed on the total greenhouse gas emissions allowed within a specific period under a GHG cap-and-trade or emissions trading system
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: allowance mechanism

- Field name: Trading System: allowance mechanism
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the system or method used to distribute or allocate emission allowances within the trading system, specifying how entities receive their allowances. For mix, lists several; for dynamic, explains in the Description Attribute
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: Free Allowance

- Field name: Trading System: Free Allowance
- Attribute type: Economic instruments-specific attributes
- Definition: Provides the share of free allowances, 0% if none.
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: Offset use allowed

- Field name: Trading System: Offset use allowed
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates rules of which offsets are allowed or reference to such rules; "No" if no offsets allowed. If yes, provides, if available, the quota of offset allowed, and specifies what type of offsets are allowed
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: Linkages

- Field name: Trading System: Linkages
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates linkages with other ETS
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Enter the instrument IDs of relevant instruments (N/A if no link)
- Common mistakes:
  - Not specified in source workbook.

## Trading System: market stabilisation mechanism

- Field name: Trading System: market stabilisation mechanism
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the existence of any mechanism or provision within the trading system designed to stabilize the market, prevent extreme price fluctuations, or address imbalances in supply and demand. E.g., secondary markets/ offsets and credits
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Trading System: Volume

- Field name: Trading System: Volume
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates the quantity of credits, allowances, certificates generated each year on the market for Year N-1
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Carry forward or backward

- Field name: Carry forward or backward
- Attribute type: Economic instruments-specific attributes
- Definition: Indicates any forward or backward movement of credits or such as banking, refundability or borrowing
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Compliance monitoring

- Field name: Compliance monitoring
- Attribute type: Regulatory instrument-specific attributes
- Definition: Indicates how compliance with the instrument’s regulatory requirements is monitored
- Allowed values:
  - No compliance monitoring
  - Self-monitoring and reporting
  - Inspections or audits conducted by government authorities or third parties
  - Other
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Compliance enforcement

- Field name: Compliance enforcement
- Attribute type: Regulatory instrument-specific attributes
- Definition: Indicates the type of enforcement applied in case of non-compliance
- Allowed values:
  - No compliance enforcement
  - Monetary penalties
  - Prohibitions
  - Compliance order
  - Other
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Monetary penalties and Clawbacks (All, if Clawback or Monetary fines are selected)

- Field name: Monetary penalties and Clawbacks (All, if Clawback or Monetary fines are selected)
- Attribute type: Regulatory instrument-specific attributes
- Definition: Indicates the amount of the penalty or clawback applied in case of non-compliance with the recorded instrument’s rules, requirements or eligibility criteria
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Compliance incentives

- Field name: Compliance incentives
- Attribute type: Regulatory instrument-specific attributes
- Definition: Indicates the type(s) of compliance promotion that are associated with this instrument
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Public investment: Co-financing

- Field name: Public investment: Co-financing
- Attribute type: Government investment and consumption
- Definition: Indicates whether the government is financing the project/technology completely or is co-financing it
- Allowed values:
  - Yes
  - No
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice)
- Common mistakes:
  - Not specified in source workbook.

## Public investment: Selection process

- Field name: Public investment: Selection process
- Attribute type: Government investment and consumption
- Definition: Details regarding how the project or investment is chosen as an investment target. If there's a structured selection process, it indicates the criteria for selection
- Allowed values:
  - Yes, No
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free
for details
- Common mistakes:
  - Not specified in source workbook.

## Public procurement: Tender process

- Field name: Public procurement: Tender process
- Attribute type: Government investment and consumption
- Definition: Indicates the type of tender/ purchase process
- Allowed values:
  - Open tender
  - Direct purchase
  - Negotiated purchase
  - Accelerated public tender
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free
for details
- Common mistakes:
  - Not specified in source workbook.

## Public procurement: Award criteria tender process

- Field name: Public procurement: Award criteria tender process
- Attribute type: Government investment and consumption
- Definition: Indicates if there is a premium given to bidders that comply with specific requirements in the tender process
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Public procurement: Compliance monitoring

- Field name: Public procurement: Compliance monitoring
- Attribute type: Government investment and consumption
- Definition: The methods, processes, or systems in place to monitor and ensure compliance with the regulatory aspects of the climate change mitigation policy
- Allowed values:
  - No compliance monitoring
  - Self-monitoring and reporting
  - Inspections or audits conducted by government authorities or third parties
  - Other
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free
for details
- Common mistakes:
  - Not specified in source workbook.

## Public procurement: Compliance enforcement

- Field name: Public procurement: Compliance enforcement
- Attribute type: Government investment and consumption
- Definition: The consequences imposed on agents that do not adhere to the regulatory requirements of the climate change mitigation policy
- Allowed values:
  - No compliance enforcement
  - Monetary penalties
  - Prohibitions
  - Compliance order
  - Other
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free
for details
- Common mistakes:
  - Not specified in source workbook.

## Public procurement: Life-cycle costing

- Field name: Public procurement: Life-cycle costing
- Attribute type: Government investment and consumption
- Definition: Evaluating the financial proposals while considering the total costs over the life cycle of a product, service or works including (i) purchase price and all associated costs (delivery, installation, insurance, etc.); (ii) operating costs, including energy, fuel and water use, spares, and maintenance (iii) end-of-life costs, such as decommissioning or disposal; and (iv) costs imputed to environmental externalities.
- Allowed values:
  - Yes
  - No
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice)
- Common mistakes:
  - Not specified in source workbook.

## Public investment/procurement: Annual expenditure

- Field name: Public investment/procurement: Annual expenditure
- Attribute type: Government investment and consumption
- Definition: The financial allocation or budget earmarked in the year preceding the data collecting
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Numerical
- Common mistakes:
  - Not specified in source workbook.

## Instrument linkage

- Field name: Instrument linkage
- Attribute type: Information
- Definition: Captures whether the information instrument is directly linked to other instruments
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Free
- Common mistakes:
  - Not specified in source workbook.

## Responsibility information capturing

- Field name: Responsibility information capturing
- Attribute type: Information
- Definition: Details on who is responsible for capturing the required information.
- Allowed values:
  - Government authorities (inspections or audits)
  - Third parties (inspections or audits)
  - The regulated agents (self-reporting)
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice)
- Common mistakes:
  - Not specified in source workbook.

## Information transmission

- Field name: Information transmission
- Attribute type: Information
- Definition: Indicates how the information is transmitted to the government.
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Frequency of information provision

- Field name: Frequency of information provision
- Attribute type: Information
- Definition: Indicates how often the information has to be provided.
- Allowed values:
  - In real-time
  - Quarterly
  - Annually
  - Other, details:__
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Public availability of information

- Field name: Public availability of information
- Attribute type: Information
- Definition: Details about whether the information is publicly available and, if so, where it can be accessed.
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## For labels: Type

- Field name: For labels: Type
- Attribute type: Information
- Definition: Indicates how labels are assigned and designed.
- Allowed values:
  - Binary (based on a single threshold value)
  - Categorical
  - Continuously
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Compliance monitoring

- Field name: Compliance monitoring
- Attribute type: Information
- Definition: The methods, processes, or systems in place to monitor and ensure compliance with the regulatory aspects of the climate change mitigation policy.
- Allowed values:
  - No compliance monitoring Random
  - Targeted, according to a criteria:__
  - Regular temporal intervals:__
  - Irregular temporal intervals
  - Inspections/audits with prior notice
  - Inspections/audits without prior notice
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Compliance enforcement

- Field name: Compliance enforcement
- Attribute type: Information
- Definition: The consequences imposed on agents that do not adhere to the regulatory requirements of the climate change mitigation policy.
- Allowed values:
  - No compliance enforcement
  - Monetary penalties
  - Prohibitions
  - Compliance order
  - Other
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Compliance promotion

- Field name: Compliance promotion
- Attribute type: Information
- Definition: Initiatives or activities aimed at encouraging and facilitating compliance with the regulatory measures of the climate change mitigation policy.
- Allowed values:
  - No compliance promotion
  - Information and direct assistance
  - Financial support
  - Other incentives or support
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (multiple choice), free for details
- Common mistakes:
  - Not specified in source workbook.

## Details on capacity building, training/education, information campaigns and award schemes

- Field name: Details on capacity building, training/education, information campaigns and award schemes
- Attribute type: Information
- Definition: Indicates details on the frequency, the target group and the annual budget allocated
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Incentives for Participation

- Field name: Incentives for Participation
- Attribute type: Voluntary approaches
- Definition: The rewards, benefits, or positive inducements offered to encourage voluntary participation in climate change mitigation activities or programs
- Allowed values:
  - Financial
  - Regulatory
  - Reputational
  - None
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical (single choice)
- Common mistakes:
  - Not specified in source workbook.

## Monitoring

- Field name: Monitoring
- Attribute type: Voluntary approaches
- Definition: The processes and systems in place to track and assess voluntary actions or initiatives related to climate change mitigation.
- Allowed values:
  - Yes/no, free for detail
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Dichotomous, free for details
- Common mistakes:
  - Not specified in source workbook.

## Sanctions for non-compliance

- Field name: Sanctions for non-compliance
- Attribute type: Voluntary approaches
- Definition: The consequences or penalties imposed on agents or individuals who fail to fulfill their voluntary commitments or obligations related to climate change mitigation.
- Allowed values:
  - Yes/no, free for detail
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Dichotomous, free for details
- Common mistakes:
  - Not specified in source workbook.

## GHG emission coverage (absolute)

- Field name: GHG emission coverage (absolute)
- Attribute type: GHG emission base
- Definition: Quantification of the instrument's emission base, in absolute terms
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Numerical
  - in KtCO2eq
- Common mistakes:
  - Not specified in source workbook.

## GHG emission base (% domestic emissions)

- Field name: GHG emission base (% domestic emissions)
- Attribute type: GHG emission base
- Definition: Quantification of the instrument's emission base, relative to total domestic emissions
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Numerical
  - in % [over domestic emissions]
- Common mistakes:
  - Not specified in source workbook.

## Economic sector

- Field name: Economic sector
- Attribute type: Classification & Indicators
- Definition: Specifies the economic sector ISIC code, with 2 digits after the letter
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## GHGs affected

- Field name: GHGs affected
- Attribute type: Classification & Indicators
- Definition: GHGs that are regulated (where directly regulated); otherwise GHG that are likely to be affected by the instrument.
- Allowed values:
  - CO2
  - CH4
  - N2O
  - SF6
  - HFCs
  - PFCs
  - NF3
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Mitigation effect

- Field name: Mitigation effect
- Attribute type: Classification & Indicators
- Definition: Describes whether effect on GHG emissions/sinks is likely to be positive, negative, or unknown
- Allowed values:
  - positive, negative, neutral, unknown
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Mitigation co-benefits

- Field name: Mitigation co-benefits
- Attribute type: Classification & Indicators
- Definition: Additional, non-mitigation positive outcomes or advantages that result from the implementation of climate change mitigating measures, identified by the IFCMA Secretariat.
- Allowed values:
  - Energy conservation
  - Technological innovation
  - Energy security
  - Pollution control
  - Ecological protection
  - Resource conservation
  - Circular economy
  - Renewable energy development
  - Public health
  - Climate change adaptation
  - Employment and poverty reduction
  - Industrial development
  - Biodiversity conservation
  - Desertification control
  - Green consumption
  - Food security
- Examples:
  - Not specified in source workbook.
- Notes:
  - Entry type: Categorical
- Common mistakes:
  - Not specified in source workbook.

## Legal statute

- Field name: Legal statute
- Attribute type: References to legislation
- Definition: Indicates the name of relevant legal document(s) and chapter(s) and/or article(s) which officially establish the instrument/subscheme
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Legal document

- Field name: Legal document
- Attribute type: References to legislation
- Definition: Indicates the weblink to the legal document
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Other relevant websites

- Field name: Other relevant websites
- Attribute type: References to legislation
- Definition: Indicates other relevant websites such as latest revisions
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.

## Country information

- Field name: Country information
- Attribute type: Country information
- Definition: Indicates whether the instrument is part of the current database's scope
- Allowed values:
  - Not specified in source workbook.
- Examples:
  - Not specified in source workbook.
- Notes:
  - Not specified in source workbook.
- Common mistakes:
  - Not specified in source workbook.
