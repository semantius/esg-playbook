---
name: esg-playbook
description: >-
  Build a free ESG Management (ESG) module on Semantius. Use for requests to
  build an ESG, sustainability reporting, carbon accounting or emissions
  tracking system, in any wording. Typical entities: ESG Metric, ESG Metric
  Value, Department, ESG Topic, Location, Reporting Period, ESG Target,
  Emission Activity Data, Emission Factor, Emission Source, GHG Inventory,
  Disclosure Requirement, Disclosure Response, ESG Report, Reporting
  Framework, ESG Initiative, ESG Data Request, Metric Assignment, ESG
  Questionnaire, Questionnaire Question, Customer, ESG Topic Rating,
  Materiality Assessment, Utility Bill, Utility Meter, ESG Policy. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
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

- ESG data collection. Entities: ESG Metric, ESG Metric Value, Department,
  ESG Topic, Location, Reporting Period. Enums: ESG Category, Unit of Measure.
- ESG targets. Entities: ESG Target, ESG Metric, ESG Metric Value.
- Scope 1 and 2 carbon footprint. Entities: Emission Activity Data, Emission
  Factor, Emission Source, GHG Inventory, Location, Reporting Period. Enums:
  Emission Scope, Emission Source Type, Fuel Type, Unit of Measure.

**Common:**

- ESG framework disclosures. Entities: Disclosure Requirement, Disclosure
  Response, ESG Report, Reporting Framework, ESG Metric, ESG Metric Value,
  Reporting Period.
- ESG initiatives. Entities: ESG Initiative, ESG Target. Enums: Initiative
  Category.
- Data collection assignments. Entities: ESG Data Request, Metric
  Assignment, Department, ESG Metric, Location, Reporting Period.
- ESG questionnaires. Entities: ESG Questionnaire, Questionnaire Question,
  Customer.
- Materiality assessment. Entities: ESG Topic Rating, Materiality
  Assessment, ESG Topic. Enums: ESG Category.
- Utility bill tracking. Entities: Utility Bill, Utility Meter, Location.
  Enums: Unit of Measure, Utility Type.
- ESG policies. Entities: ESG Policy.

**Also available:**

- ESG risks and opportunities. Entities: ESG Risk. Enums: ESG Risk Type.
- Supplier ESG assessments. Entities: Supplier ESG Assessment, Supplier.
- Metric breakdowns. Entities: Metric Dimension, Metric Value Breakdown, ESG
  Metric, ESG Metric Value, Metric Dimension Value.
- Scope 3 emissions. Entities: Scope 3 Category, Emission Activity Data,
  Emission Factor, GHG Inventory, Reporting Period.
- Sustainability certifications. Entities: Sustainability Certification,
  Location.
- Data review and approval. Entities: Data Review, ESG Metric Value.
- ESG answer library. Entities: Standard ESG Answer, Customer, ESG
  Questionnaire, Questionnaire Question.
- Interim targets. Entities: Interim Target, ESG Target.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- ESG data collection: integration, bring in workforce, safety, finance
  and energy figures from the systems that hold them.
- Scope 1 and 2 carbon footprint: automation, when an activity record is
  saved, calculate its emissions with the matching emission factor.
- Data collection assignments: automation, when a reporting period opens,
  create a data request for every metric assignment.
- Utility bill tracking: integration, bring in bills and meter readings
  from the utilities or a utility data service.
- Supplier ESG assessments: integration, keep the supplier list in sync
  with the purchasing or accounting system.
- Metric breakdowns: integration, bring in workforce figures by group from
  the HR system.
- Scope 3 emissions: integration, bring in spend, travel and freight
  records from the accounting and travel systems.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- ESG ratings. Entities: ESG Rating, ESG Rating Agency.
- ESG regulation tracking. Entities: ESG Regulation, Regulatory Filing.
- Waste tracking. Entities: Location, Waste Pickup.
- ESG committee. Entities: ESG Committee, ESG Committee Meeting, ESG
  Committee Member.
- Renewable energy certificates. Entities: Certificate Allocation,
  Emission Activity Data, Renewable Energy Certificate.
- Cross-framework mapping. Entities: Disclosure Requirement, ESG Metric,
  Metric Requirement Mapping, Reporting Framework.
- ESG target progress updates. Entities: ESG Target, ESG Target Progress
  Update.
- Sustainability report drafting. Entities: ESG Report, Report Section,
  Reporting Framework.
- Materiality surveys. Entities: ESG Topic, Materiality Assessment,
  Materiality Survey, Materiality Survey Response, Stakeholder Group.
- External assurance. Entities: Assurance Engagement, Assurance Finding,
  ESG Metric Value, ESG Report, Reporting Period.
- Legal entities and ownership shares. Entities: Legal Entity, Location,
  Ownership Interest.
- Initiative status updates. Entities: ESG Initiative, Initiative Status
  Update.
- Stakeholder engagement log. Entities: ESG Topic, Stakeholder Engagement,
  Stakeholder Group.
- Carbon credits. Entities: Carbon Credit Project, Carbon Credit Purchase.
- Charitable donations. Entities: Donation, Nonprofit.
- Disclosure sign-off. Entities: Disclosure Approval, Disclosure Response,
  ESG Report.
- Environmental claims. Entities: Environmental Claim.
- Initiative savings tracking. Entities: ESG Initiative, Initiative
  Result, Reporting Period.
- Location groups. Entities: Location, Location Group, Location Group
  Member.
- Peer benchmarking. Entities: Peer Company, Peer Metric Value.
- Supplier emissions data. Entities: Emission Activity Data, Scope 3
  Category, Supplier, Supplier Emissions Report.
- Supplier ESG questionnaires. Entities: Supplier, Supplier ESG Answer,
  Supplier ESG Assessment, Supplier ESG Question, Supplier ESG
  Questionnaire.
- Building energy benchmarking. Entities: Building Energy Score, Location.
- Emission reduction scenarios. Entities: ESG Target, Emission Reduction
  Scenario, Scenario Initiative.
- Employee commuting survey. Entities: Commuting Survey, Commuting Survey
  Response, Emission Activity Data, Emission Factor.
- Water use tracking. Entities: Location, Water Source, Water Use Record.
- Employee volunteering. Entities: Nonprofit, Volunteer Event, Volunteer
  Hours.
- Estimates for missing data. Entities: ESG Metric Value, Estimation
  Factor, Location.
- Initiative programs. Entities: ESG Initiative, ESG Program.
- Periodic ESG risk reviews. Entities: ESG Risk, ESG Risk Review.
- Public ESG commitments. Entities: ESG Commitment.
- Site targets. Entities: ESG Metric, ESG Metric Value, ESG Target,
  Location, Site Target.
- Supplier corrective actions. Entities: Supplier, Supplier Corrective
  Action, Supplier ESG Assessment.
- Emissions restatements. Entities: Emissions Restatement, GHG Inventory.
- Product carbon footprints. Entities: Emission Factor, Footprint
  Component, Product, Product Carbon Footprint.
- Climate scenario analysis. Entities: Climate Scenario, Climate Scenario
  Impact, ESG Risk.
- Financed emissions. Entities: Investment Emissions, Portfolio
  Investment.
- Supplier emission targets. Entities: Supplier, Supplier Emission Target.
- Assurance providers. Entities: Assurance Engagement, Assurance Provider.
- Carbon credit allocations. Entities: Carbon Credit Allocation, Carbon
  Credit Purchase, GHG Inventory.
- Emission factor sets. Entities: Emission Factor, Emission Factor Set.
- ESG committee decisions. Entities: ESG Committee, ESG Committee
  Decision, ESG Committee Meeting.
- Grid regions. Entities: Emission Factor, Grid Region, Location.
- Materiality survey questions. Entities: Materiality Survey, Materiality
  Survey Question, Materiality Survey Response.
- Stakeholder directory. Entities: Stakeholder, Stakeholder Group.
- Unit conversions. Entities: Emission Activity Data, Emission Factor,
  Unit Conversion.
- Utility accounts. Entities: Location, Utility Account, Utility Bill,
  Utility Meter.
- Waste streams. Entities: Location, Waste Pickup, Waste Stream.
- Yearly Scope 3 screening. Entities: GHG Inventory, Scope 3 Category,
  Scope 3 Screening.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Environmental Health and Safety (Location)
- Human Resources (Department, Legal Entity, Location)
- Procurement and Supplier Management (Department, Supplier)
- Enterprise Risk Management
- Financial Management (Customer, Department, Legal Entity, Location,
  Supplier)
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
   ESG ratings, ESG regulation tracking, Waste tracking, ESG committee,
   Renewable energy certificates and 44 more. Just ask if you want to see
   the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (ESG framework disclosures, ESG
   initiatives, Data collection assignments, ESG questionnaires, Materiality
   assessment, Utility bill tracking, ESG policies), and apply any feature
   choices already named in the request. Also available features (ESG risks
   and opportunities, Supplier ESG assessments, Metric breakdowns, Scope 3
   emissions, Sustainability certifications, Data review and approval, ESG
   answer library, Interim targets) are included only when the request or
   questionnaire chooses them.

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
