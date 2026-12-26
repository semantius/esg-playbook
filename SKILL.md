---
name: esg-playbook
description: >-
  Build a free ESG Management (ESG) module on Semantius. Use for requests to
  build an ESG, sustainability reporting, carbon accounting or emissions
  tracking system, in any wording. Typical entities: ESG Metric, ESG Metric
  Value, Department, ESG Topic, Location, Reporting Period, Activity Record,
  Emission Factor, Emission Source, GHG Inventory, ESG Target, Utility Bill,
  Utility Meter, Disclosure Requirement, Disclosure Response, ESG Report,
  Reporting Framework. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
---

# ESG Playbook

Build an ESG Management (ESG) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core feature is always included. Common features are included
in the common setup. Also available features are included only when the user
chooses them in the questionnaire. Every entity and enum belongs to every
feature that needs it and is built once, when at least one of its features
is included, adjusted only by naming rules and by deduplication against the
user's instance.

**Core:**

- ESG data collection. Entities: ESG Metric, ESG Metric Value, Department,
  ESG Topic, Location, Reporting Period. Enums: ESG Pillar, Unit of Measure.

**Common:**

- Carbon footprint. Entities: Activity Record, Emission Factor, Emission
  Source, GHG Inventory, Location, Reporting Period. Enums: Emission Scope,
  Emission Source Type, Fuel Type, Unit of Measure.
- ESG targets. Entities: ESG Target, ESG Metric, ESG Metric Value.
- Utility bill tracking. Entities: Utility Bill, Utility Meter, Location.
  Enums: Utility Type.
- Framework disclosures. Entities: Disclosure Requirement, Disclosure
  Response, ESG Report, Reporting Framework, ESG Metric, ESG Metric Value,
  Reporting Period.

**Also available:**

- ESG initiatives. Entities: ESG Initiative, ESG Target. Enums: Initiative
  Category.
- ESG questionnaires. Entities: ESG Questionnaire, Questionnaire Question,
  Customer.
- Data requests. Entities: Data Request, Metric Assignment, Department, ESG
  Metric, Location, Reporting Period.
- Metric breakdowns. Entities: Metric Dimension, Metric Value Breakdown,
  Dimension Value, ESG Metric, ESG Metric Value.
- Scope 3 emissions. Entities: Scope 3 Category, Activity Record, Emission
  Factor, GHG Inventory. Enums: Unit of Measure.
- Data review and approval. Entities: Data Review, ESG Metric Value.
- Materiality assessment. Entities: Materiality Assessment, Topic Rating,
  ESG Topic. Enums: ESG Pillar.
- ESG policies. Entities: ESG Policy.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- ESG data collection: integration, bring in workforce, safety, finance
  and energy figures from the systems that hold them.
- Carbon footprint: automation, when an activity record is saved,
  calculate its emissions with the matching emission factor.
- Utility bill tracking: integration, bring in bills and meter readings
  from the utilities or a utility data service.
- Data requests: automation, when a reporting period opens, create a data
  request for every metric assignment.
- Metric breakdowns: integration, bring in workforce figures by group from
  the HR system.
- Scope 3 emissions: integration, bring in spend, travel and freight
  records from the accounting and travel systems. When an activity record is
  saved, calculate its emissions with the matching emission factor.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Electricity grid regions. Entities: Activity Record, Emission Factor,
  Grid Region, Location.
- Fuel and energy unit conversions. Entities: Activity Record, Emission
  Factor, Unit Conversion.
- Cross-framework mapping. Entities: Disclosure Requirement, ESG Metric,
  Metric Requirement Mapping, Reporting Framework.
- Emission factor sets. Entities: Emission Factor, Emission Factor Set.
- ESG risks and opportunities. Entities: ESG Risk.
- Waste tracking. Entities: Location, Waste Pickup.
- Emissions by individual gas. Entities: Activity Record, Calculated
  Emission, Emission Factor, Greenhouse Gas.
- Estimates for missing data. Entities: ESG Metric Value, Estimation
  Factor.
- Goal progress updates. Entities: ESG Target, Goal Progress Update.
- Sustainability certifications. Entities: Location, Sustainability
  Certification.
- ESG answer library. Entities: ESG Questionnaire, Questionnaire Question,
  Standard Answer.
- ESG ratings. Entities: ESG Rating, Rating Agency.
- Initiative status updates. Entities: ESG Initiative, Initiative Status
  Update.
- Interim targets. Entities: ESG Target, Interim Target.
- Location groups. Entities: Location, Location Group, Location Group
  Member.
- Renewable energy certificates. Entities: Activity Record, Certificate
  Allocation, Renewable Energy Certificate.
- Supplier ESG assessments. Entities: Supplier, Supplier ESG Assessment.
- Supplier questionnaires. Entities: Supplier, Supplier Answer, Supplier
  ESG Assessment, Supplier Question, Supplier Questionnaire.
- Sustainability report drafting. Entities: ESG Report, Report Section.
- Water tracking. Entities: Location, Water Source, Water Use Record.
- Stakeholder materiality surveys. Entities: ESG Topic, Materiality
  Assessment, Materiality Survey, Materiality Survey Response, Stakeholder
  Group.
- Employee commuting surveys. Entities: Activity Record, Commuting Survey,
  Commuting Survey Response, Emission Factor.
- ESG committee. Entities: Committee Meeting, Committee Member, ESG
  Committee.
- ESG regulation tracking. Entities: ESG Regulation, Regulatory Filing.
- Initiative savings and costs. Entities: ESG Initiative, Initiative
  Result.
- Stakeholder engagement. Entities: ESG Topic, Stakeholder Engagement,
  Stakeholder Group.
- Utility accounts. Entities: Utility Account, Utility Bill, Utility
  Meter.
- Legal entity consolidation. Entities: Legal Entity, Location, Ownership
  Interest.
- Building energy ratings. Entities: Building Energy Rating, Location.
- Carbon credits. Entities: Carbon Credit Project, Carbon Credit Purchase.
- Climate scenario analysis. Entities: Climate Scenario, Climate Scenario
  Result, ESG Risk.
- Emission reduction scenarios. Entities: ESG Target, Reduction Measure,
  Reduction Scenario.
- Environmental claims. Entities: Environmental Claim.
- External assurance. Entities: Assurance Engagement, Assurance Finding,
  ESG Metric Value, ESG Report, Reporting Period.
- Peer benchmarking. Entities: ESG Metric, Peer Company, Peer Metric
  Value.
- Product carbon footprints. Entities: Emission Factor, Footprint
  Component, Product, Product Carbon Footprint.
- Restatements. Entities: ESG Metric Value, GHG Inventory, Restatement.
- Stakeholder contacts. Entities: Stakeholder, Stakeholder Engagement,
  Stakeholder Group.
- Supplier corrective actions. Entities: Supplier, Supplier Corrective
  Action, Supplier ESG Assessment.
- Supplier emissions data. Entities: Activity Record, Scope 3 Category,
  Supplier, Supplier Emissions Report.
- Waste streams. Entities: Location, Waste Pickup, Waste Stream.
- Committee decision tracking. Entities: Committee Decision, Committee
  Meeting, ESG Committee.
- Financed emissions. Entities: Financed Emissions Record, Portfolio
  Investment.
- Partial carbon credit retirement. Entities: Carbon Credit Purchase,
  Carbon Credit Retirement.
- Supplier emission targets. Entities: Supplier, Supplier Emission Target.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Environmental Health and Safety (Location)
- Human Resources (Department, Legal Entity, Location)
- Procurement and Supplier Management (Department, Supplier)
- Enterprise Risk Management
- Accounting and Financial Reporting (Customer, Department, Legal Entity,
  Location, Supplier)
- Corporate Giving and Volunteering
- Facility Management (Location)
- Ethics and Compliance

Similar products: Persefoni, Workiva, Salesforce Net Zero Cloud, Watershed,
Brightest, Greenly, Novisto, IBM Envizi, Microsoft Dynamics 365
Sustainability.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `esg` ("ESG Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Electricity grid regions, Fuel and energy unit conversions,
   Cross-framework mapping, Emission factor sets, ESG risks and
   opportunities and 40 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core feature and the common features (Carbon footprint, ESG targets,
   Utility bill tracking, Framework disclosures), and apply any feature
   choices already named in the request. Also available features (ESG
   initiatives, ESG questionnaires, Data requests, Metric breakdowns, Scope
   3 emissions, Data review and approval, Materiality assessment, ESG
   policies) are included only when the request or questionnaire chooses
   them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core feature is always included and is not listed. List
   the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "ESG Management" with slug `esg`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `esg-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
