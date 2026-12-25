---
name: esg-playbook
description: >-
  Build a free ESG Management (ESG) module on Semantius. Use for requests to
  build an ESG, sustainability reporting, carbon accounting or emissions
  tracking system, in any wording. Typical entities: ESG Metric, Metric Value,
  ESG Topic, Location, Reporting Period, Unit of Measure, Emission Activity,
  Emission Factor, Emission Source, ESG Target, ESG Initiative, ESG
  Questionnaire, Questionnaire Answer, ESG Certification, ESG Policy.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# ESG Playbook

Build an ESG Management (ESG) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- ESG data collection. Entities: ESG Metric, Metric Value, ESG Topic,
  Location, Reporting Period, Unit of Measure. Enums: ESG Pillar.
- Scope 1 and 2 emissions. Entities: Emission Activity, Emission Factor,
  Emission Source, Location, Reporting Period, Unit of Measure. Enums:
  Emission Scope, Emission Source Type.

**Common:**

- ESG targets. Entities: ESG Target.
- ESG initiatives. Entities: ESG Initiative.
- Scope 3 value chain emissions. Entities: Emission Activity, Emission
  Factor, Reporting Period, Unit of Measure. Enums: Scope 3 Category.
- Customer and rating questionnaires. Entities: ESG Questionnaire,
  Questionnaire Answer.
- ESG certifications. Entities: ESG Certification, Location. Enums:
  Certification Standard.
- ESG policies. Entities: ESG Policy.

**Also available:**

- Reporting frameworks. Entities: Disclosure Requirement, Reporting
  Framework, Requirement Mapping.
- Data requests to contributors. Entities: Data Request, Location, Reporting
  Period.
- Emissions by more than one method. Entities: Emission Activity, Emission
  Factor, Emission Source, GHG Emission, Location, Reporting Period, Unit of
  Measure.
- Framework disclosures. Entities: Disclosure Requirement, Disclosure
  Response, Reporting Framework, ESG Disclosure, Reporting Period, Requirement
  Mapping.
- Metric breakdowns. Entities: Breakdown Category, Metric Breakdown. Enums:
  Breakdown Dimension.
- Utility meters and bills. Entities: Utility Bill, Utility Meter, Location,
  Unit of Measure. Enums: Utility Type.
- Reporting obligations. Entities: Reporting Obligation.
- Standard answer library. Entities: Standard Answer.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point. Reuse the ones
the module already has.

- Waste tracking. Entities: Waste Record, Location, Reporting Period, Unit
  of Measure.
- Materiality assessment. Entities: Materiality Assessment, Topic Rating,
  ESG Topic.
- ESG risks and opportunities. Entities: ESG Risk.
- ESG ratings. Entities: ESG Rating.
- Multi-step data approval. Entities: Data Approval.
- Supplier ESG assessments. Entities: Supplier, Supplier ESG Assessment.
- Initiative savings and costs. Entities: ESG Initiative, Initiative
  Result, Reporting Period.
- Interim target milestones. Entities: ESG Target, Target Milestone.
- Renewable energy certificates. Entities: Emission Activity, Energy
  Certificate.
- Reporting by legal entity. Entities: Legal Entity, Location.
- Supplier questionnaires. Entities: Supplier, Supplier Answer, Supplier
  ESG Assessment, Supplier Question, Supplier Questionnaire.
- Water tracking. Entities: Location, Reporting Period, Unit of Measure,
  Water Record, Water Source.
- Employee commuting survey. Entities: Commuting Response, Commuting
  Survey, Emission Factor.
- Stakeholder engagement. Entities: Stakeholder Engagement, Stakeholder
  Group.
- Stakeholder surveys. Entities: ESG Topic, Stakeholder Group, Stakeholder
  Survey, Survey Answer, Survey Question.
- Base year recalculation. Entities: Base Year Recalculation, Emission
  Activity, Reporting Period.
- Carbon credits. Entities: Carbon Credit.
- Climate scenario analysis. Entities: Climate Scenario, ESG Risk,
  Scenario Result.
- Emission reduction scenarios. Entities: Reduction Scenario, Scenario
  Measure.
- Environmental claims. Entities: Environmental Claim.
- ESG committee decisions. Entities: Committee Decision, Committee
  Meeting.
- ESG committee membership. Entities: Committee Member, ESG Committee.
- External assurance. Entities: Assurance Engagement, Assurance Finding,
  Reporting Period.
- Impact register for double materiality. Entities: ESG Impact, ESG Topic,
  Materiality Assessment.
- Peer benchmarking. Entities: Peer Company, Peer Metric Value.
- Product carbon footprints. Entities: Emission Factor, Footprint
  Component, Product, Product Footprint, Unit of Measure.
- Supplier corrective actions. Entities: Supplier, Supplier Corrective
  Action, Supplier ESG Assessment.
- Supplier emissions data. Entities: Supplier, Supplier Emissions.
- Financed emissions. Entities: Portfolio Holding.
- Carbon credit projects. Entities: Carbon Credit, Carbon Credit Project.
- Ownership changes over time. Entities: Entity Ownership, Legal Entity,
  Location, Reporting Period.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Environment, Health and Safety (Location)
- Human Resources (Legal Entity, Location)
- Procurement and Supplier Management (Product, Supplier, Unit of Measure)
- Finance and Accounting (Legal Entity, Location, Product, Supplier)
- Governance, Risk and Compliance (Legal Entity, Supplier)
- Facilities and Energy Management (Location, Unit of Measure)
- Corporate Giving and Volunteering

Similar products: Brightest, Greenly, Persefoni, Workiva, Salesforce Net
Zero Cloud, Microsoft Dynamics 365 Sustainability, Novisto, IBM Envizi ESG
Suite, Watershed.

**Notes (modeling facts the build applies):**

- Emission Source has a field for its fuel or energy type.
- Emission Factor has a field for the source it was published by.
- Emission Activity keeps the document behind its quantity (California SB
  253 and EPA greenhouse gas reporting).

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
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now."

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (ESG targets, ESG initiatives,
   Scope 3 value chain emissions, Customer and rating questionnaires, ESG
   certifications, ESG policies), and apply any feature choices already
   named in the request. Also available features (Reporting frameworks, Data
   requests to contributors, Emissions by more than one method, Framework
   disclosures, Metric breakdowns, Utility meters and bills, Reporting
   obligations, Standard answer library) are included only when the request
   or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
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
