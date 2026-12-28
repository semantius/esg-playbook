---
name: esg-playbook
description: >-
  Build a free ESG Management (ESG) module on Semantius. Use for requests to
  build an ESG, sustainability reporting, carbon accounting or emissions
  tracking system, in any wording. Typical entities: Metric Values, Metrics,
  ESG Topics, Locations, Reporting Periods, Activity Records, Emission
  Factors, Emission Sources, Targets, Disclosure Requirements, Disclosure
  Responses, Frameworks, Disclosures, Initiatives, Data Requests, Departments,
  Questionnaire Answers, Questionnaires, Customers, Materiality Assessments,
  Topic Ratings, Utility Bills, Utility Accounts, ESG Policies. Agent-first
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

- ESG metrics. Entities: Metric Values, Metrics, ESG Topics, Locations,
  Reporting Periods. Enums: ESG Pillar, Unit of Measure.
- Carbon accounting. Entities: Activity Records, Emission Factors, Emission
  Sources, Locations, Reporting Periods. Enums: Activity Type, Emission
  Category, Emission Scope, Unit of Measure.
- Targets. Entities: Targets, Metric Values, Metrics.

**Common:**

- Framework disclosures. Entities: Disclosure Requirements, Disclosure
  Responses, Frameworks, Disclosures, Metric Values, Metrics, Reporting
  Periods.
- Initiatives. Entities: Initiatives, Targets. Enums: Initiative Type.
- Data requests. Entities: Data Requests, Departments, Locations, Metric
  Values, Metrics, Reporting Periods.
- Customer questionnaires. Entities: Questionnaire Answers, Questionnaires,
  Customers.
- Materiality assessment. Entities: Materiality Assessments, Topic Ratings,
  ESG Topics.
- Utility bills. Entities: Utility Bills, Locations, Utility Accounts.
  Enums: Unit of Measure, Utility Type.
- ESG policies. Entities: ESG Policies.

**Also available:**

- ESG risks. Entities: ESG Risks, ESG Topics. Enums: Risk Type.
- Supplier assessments. Entities: Supplier Assessments, Suppliers.
- Certifications. Entities: Certifications, Locations.
- ESG ratings. Entities: ESG Ratings. Enums: Rating Agency.
- Metric breakdowns. Entities: Breakdown Categories, Dimensions, Breakdown
  Values, Metric Values, Metrics.
- Standard answers. Entities: Standard Answers, Customers, Questionnaire
  Answers, Questionnaires.
- Interim targets. Entities: Interim Targets, Metrics, Targets.
- Regulations. Entities: Regulations.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Waste tracking. Entities: Locations, Waste Records.
- Metric assignments. Entities: Departments, Locations, Metric
  Assignments, Metrics.
- Data review and approval. Entities: Data Reviews, Metric Values.
- Initiative updates. Entities: Initiative Updates, Initiatives.
- Legal entities. Entities: Legal Entities, Locations.
- Initiative savings. Entities: Initiative Savings, Initiatives, Metrics,
  Reporting Periods.
- Supplier questionnaires. Entities: Assessment Questions, Assessment
  Templates, Supplier Answers, Supplier Assessments, Suppliers.
- Donations. Entities: Donations, Nonprofits.
- Metric mapping to frameworks. Entities: Disclosure Metrics, Disclosure
  Requirements, Frameworks, Metrics.
- Renewable energy certificates. Entities: Activity Records, Renewable
  Energy Certificates.
- Stakeholder engagement. Entities: ESG Topics, Stakeholder Engagements,
  Stakeholder Groups, Stakeholders.
- ESG committee. Entities: Committee Decisions, Committee Meetings,
  Committee Members, Committees.
- Materiality surveys. Entities: ESG Topics, Materiality Assessments,
  Survey Answers, Survey Questions, Survey Responses, Surveys.
- External assurance. Entities: Assurance Engagements, Assurance Findings,
  Disclosures, Metric Values, Reporting Periods.
- Target check-ins. Entities: Target Check-ins, Targets.
- Employee volunteering. Entities: Nonprofits, Volunteer Events.
- Disclosure gap assessment. Entities: Disclosure Requirements,
  Frameworks, Gap Assessments, Gap Findings.
- Emission factor sets. Entities: Emission Factor Sets, Emission Factors,
  Reporting Periods.
- Initiative costs and savings. Entities: Initiative Costs, Initiatives.
- Requirement mapping. Entities: Disclosure Requirements, Disclosure
  Responses, Frameworks, Requirement Mappings.
- Supplier emissions. Entities: Reporting Periods, Supplier Emissions,
  Suppliers.
- Carbon credits. Entities: Carbon Credits.
- Environmental claims. Entities: Environmental Claims.
- Programs. Entities: Initiatives, Programs.
- Reduction scenarios. Entities: Initiatives, Reduction Scenarios,
  Scenario Initiatives, Targets.
- Supplier corrective actions. Entities: Supplier Assessments, Supplier
  Corrective Actions, Suppliers.
- Employee commuting surveys. Entities: Commuting Responses, Commuting
  Surveys, Emission Factors.
- Supplier certifications. Entities: Supplier Certifications, Suppliers.
- Water tracking. Entities: Locations, Water Records, Water Source Types.
- Restatements. Entities: Metric Values, Metrics, Reporting Periods,
  Restatements.
- Meter readings. Entities: Locations, Meter Readings, Meters.
- Peer benchmarking. Entities: Metrics, Peer Companies, Peer Values.
- Risk assessments. Entities: ESG Risks, Risk Assessments.
- Product carbon footprints. Entities: Emission Factors, Footprint
  Components, Product Footprints, Products.
- Climate scenario analysis. Entities: Climate Scenarios, ESG Risks,
  Scenario Results.
- Filings. Entities: Filings, Regulations, Reporting Periods.
- Spend-based emissions. Entities: Emission Factors, Spend Categories,
  Spend Records, Suppliers.
- Volunteer hours. Entities: Employees, Volunteer Events, Volunteer Hours.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Environment, Health and Safety (Employees, Locations)
- Human Resources (Departments, Employees, Legal Entities, Locations)
- Accounting (Customers, Departments, Legal Entities, Locations, Products,
  Suppliers)
- Governance, Risk and Compliance (Legal Entities, Suppliers)
- Procurement (Departments, Legal Entities, Locations, Products,
  Suppliers)
- Facilities Management (Employees, Locations)
- Corporate Giving and Volunteering
- Product compliance
- Product Life Cycle Assessment

Similar products: Brightest, Persefoni, Workiva, Greenly, Agentforce Net
Zero, IBM Envizi ESG Suite, Microsoft Dynamics 365 Sustainability, Novisto,
Watershed.

**Notes (modeling facts the build applies):**

- An activity record carries its emission category, including the 15 Scope 3
  categories, and needs no emission source when the activity takes place
  outside the company.
- A disclosure is the report for one framework and reporting period; each
  disclosure response belongs to one disclosure and answers one disclosure
  requirement.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Emission factor updates (Emission Factors): Load the new yearly emission
  factors of publishers such as the EPA.
- Supplier portal (Supplier Answers, Supplier Assessments): Let suppliers
  answer a questionnaire on an outside page without a user account.
- Drafting answers with AI (Disclosure Responses, Questionnaire Answers):
  Write a first draft of a disclosure or questionnaire answer from earlier
  answers and documents.
- Spending and travel import (Activity Records): Take purchases, fuel and
  travel costs from the accounting or ERP system as activity data.
- Framework content updates (Disclosure Requirements, Frameworks): Load
  new versions of reporting frameworks and their requirements from the
  publishers.
- Reading figures from bill files (Activity Records, Utility Bills): Read
  quantities and dates from uploaded bills and invoices.
- Utility bill import (Utility Accounts, Utility Bills): Bring in
  electricity, gas and water usage directly from the utility companies.
- Matching to emission factors with AI (Activity Records, Emission
  Factors): Suggest the fitting emission factor for each line of an imported
  spending or activity file.
- Estimates for missing data (Activity Records, Utility Bills): Fill
  months without data with an estimate on a schedule and replace it when the
  real figure arrives.
- Workforce data import (Metric Values): Bring in headcount, diversity and
  training totals from the HR system.
- ENERGY STAR Portfolio Manager exchange (Locations, Utility Bills):
  Exchange building energy and water use with ENERGY STAR Portfolio Manager.
- Rating agency exchange (Disclosure Responses): Hand over answers and
  figures in the format of CDP or EcoVadis.
- Supplier emissions lookup (Supplier Emissions): Take emissions and
  climate targets that suppliers have published from an outside supplier
  database.
- Supplier ratings import (Supplier Assessments, Suppliers): Bring in the
  ESG ratings of suppliers from a rating agency such as EcoVadis.
- Cloud usage import (Activity Records): Take the use of cloud computing
  from the cloud provider and enter it as activity.
- Tagged report file (Disclosure Responses): Create the machine-readable
  XBRL file of a report.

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
   Waste tracking, Metric assignments, Data review and approval, Initiative
   updates, Legal entities and 33 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Framework disclosures,
   Initiatives, Data requests, Customer questionnaires, Materiality
   assessment, Utility bills, ESG policies), and apply any feature choices
   already named in the request. Also available features (ESG risks,
   Supplier assessments, Certifications, ESG ratings, Metric breakdowns,
   Standard answers, Interim targets, Regulations) are included only when
   the request or questionnaire chooses them.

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

   Before that response, write `esg-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
