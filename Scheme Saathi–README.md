# Scheme Saathi

## An Agentic Citizen Service Navigator

> **Project overview for the team**\
> Scheme Saathi is a proposed multilingual, voice-first AI assistant
> that helps citizens discover relevant government schemes, understand
> eligibility, prepare document checklists and application drafts, and
> follow application progress---with clear explanations, official-source
> references, and citizen approval at important steps.

------------------------------------------------------------------------

## 1. What is Scheme Saathi?

Government welfare schemes can be difficult to discover and understand.
Information may be spread across multiple portals, official guidelines,
PDFs and department websites. Citizens may struggle with complex
eligibility rules, document requirements, language barriers, and
uncertainty about what to do next.

**Scheme Saathi aims to make this process easier.** A citizen can
describe their situation in simple language or by voice. A coordinated
set of AI agents then helps them:

1.  Understand the citizen's request and collect only relevant
    information.
2.  Discover potentially relevant government schemes.
3.  Explain eligibility requirements and identify missing information.
4.  Prepare a personalised document checklist.
5.  Help the citizen review uploaded document information and prepare
    application drafts.
6.  Explain how to track an application and provide reminders where
    supported.

The system is an information and preparation assistant. **It does not
guarantee approval and must not claim to submit applications
autonomously to government portals.** The citizen remains in control of
document use, draft approval and final submission.

### One-line pitch

**Scheme Saathi turns complicated government-scheme information into a
guided, multilingual journey from discovery to application preparation
and tracking.**

------------------------------------------------------------------------

## 2. The problem we are addressing

Citizens can face several connected problems:

-   **Scheme discovery:** They may not know which schemes exist or where
    to find them.
-   **Eligibility confusion:** Rules can involve age, income, location,
    occupation, category, family status and other conditions.
-   **Complex language:** Official documents may use technical or
    administrative language.
-   **Document uncertainty:** Applicants may not know which documents
    are required or whether an alternative is accepted.
-   **Fragmented information:** Details can be spread across different
    government portals and department documents.
-   **Application anxiety:** Citizens may not understand the next step
    or how to check progress.
-   **Language and accessibility barriers:** A text-heavy portal may be
    difficult for people who prefer voice or a regional language.

Scheme Saathi is designed to reduce this friction by providing a guided
conversation, clear explanations, source references and a structured
checklist.

------------------------------------------------------------------------

## 3. Who is it for?

The intended users include:

-   Citizens exploring government welfare or public-benefit schemes.
-   People who are unsure which schemes they may qualify for.
-   First-time applicants who need help understanding application
    requirements.
-   Users who prefer voice interaction or simpler explanations.
-   Citizens who need a checklist and guidance before visiting an
    official portal or office.

The product should be designed for accessibility and clarity. It must
not assume that every user has a smartphone, high-speed internet, formal
digital skills or complete documentation.

------------------------------------------------------------------------

## 4. What the system does

### 4.1 Understands the citizen's needs

The Intake Agent gathers the minimum information needed to understand
the request. It can ask focused follow-up questions when essential
details are missing.

Examples of information that may be relevant include: - State or place
of residence. - Age range. - Occupation or beneficiary group. -
Household or income-related information, when required by a scheme. -
The type of support the citizen is looking for.

The system should explain why it needs a piece of information and avoid
collecting unrelated personal data.

### 4.2 Discovers relevant schemes

The Scheme Discovery Agent searches available scheme information and
returns potentially relevant schemes. It should explain why each scheme
may be relevant and link to the official source.

Discovery is not the same as an eligibility decision. A scheme appearing
in search results does not mean the citizen is eligible.

### 4.3 Checks eligibility transparently

The Eligibility Agent compares the citizen's confirmed information with
the scheme's published rules.

Use these four outcome labels:

  -----------------------------------------------------------------------
  Outcome                             Meaning
  ----------------------------------- -----------------------------------
  **Eligible**                        The available, confirmed
                                      information appears to satisfy the
                                      stated conditions.

  **Likely Eligible**                 The information suggests a possible
                                      match, but one or more details
                                      still need confirmation.

  **Not Eligible**                    At least one required condition
                                      appears not to be satisfied, based
                                      on the available evidence.

  **Need More Information**           The system cannot responsibly reach
                                      a conclusion because required
                                      details or reliable sources are
                                      missing.
  -----------------------------------------------------------------------

For each outcome, show: - The relevant rule or condition. - The citizen
information used to assess it. - What is missing or does not match. -
The official source link. - The source's published update date, if
available. - The date Scheme Saathi last checked or verified the
information.

Never turn uncertainty into a confident yes/no answer. If sources
conflict, are outdated or cannot be verified, clearly flag the issue and
direct the citizen to the official department or helpline.

### 4.4 Prepares document checklists

The Document Agent creates a scheme-specific checklist based on official
requirements.

For every item, the interface should ideally show: - Document name. -
Why it is required. - Whether it is mandatory or conditional. - Any
officially permitted alternative, with its source. - A note if the
requirement could not be verified.

Do not invent alternative documents. If the official guideline does not
confirm an alternative, say so.

### 4.5 Supports document review and application preparation

If a citizen chooses to upload a document: 1. Explain what information
the system intends to extract and why. 2. Ask for explicit consent
before processing or using the extracted information. 3. Show the
extracted information to the citizen. 4. Let the citizen correct or
reject it. 5. Use the information only after the citizen confirms it. 6.
Do not treat an uploaded document as proof of eligibility unless the
relevant official process says it is acceptable.

The system may prepare a draft or help fill a form for the citizen to
review. The citizen must approve the draft and complete the final
submission through the appropriate official channel.

### 4.6 Helps with tracking and reminders

The Tracking and Alert Agent can explain the next steps, record a
citizen-provided status, or provide reminders when a supported mechanism
exists.

**Hackathon/demo boundary:** Any application tracker or DigiLocker
connection that is not connected to a real authorised service must be
labelled **SIMULATED**. Do not display simulated statuses as actual
government application updates.

------------------------------------------------------------------------

## 5. Proposed agent architecture

Scheme Saathi is designed around a central orchestrator and specialised
agents.

``` text
Citizen (voice or text)
        |
        v
   Intake Agent
        |
        v
 LangGraph Orchestrator
        |
        +--------------------+
        |                    |
        v                    v
 Scheme Discovery       Eligibility Agent
      Agent                   |
        |                     |
        +----------+----------+
                   |
                   v
             RAG / Knowledge Base
                   ^
                   |
       Government Data Integration
                   |
       +-----------+------------+
       |           |            |
       v           v            v
    myScheme   data.gov.in   API Setu*
       |
       +---- Official ministry websites
             and scheme documents
                   |
                   v
          Source verification
                   |
                   v
        Document Preparation Agent
                   |
                   v
          Citizen review & consent
                   |
                   v
       Tracking & Alert Agent
                   |
                   v
        Status / next-step guidance
```

`* API Setu integrations depend on the specific API, eligibility to access it, and publisher approval.`

### Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  **Intake Agent**                    Understands the request, gathers
                                      necessary details and asks
                                      clarifying questions.

  **Scheme Discovery Agent**          Finds relevant schemes using
                                      approved data sources.

  **Eligibility Agent**               Applies published scheme conditions
                                      and explains the evidence behind
                                      the result.

  **Document Agent**                  Creates checklists, supports
                                      consent-based document review and
                                      prepares drafts.

  **Tracking & Alert Agent**          Explains next steps and manages
                                      supported reminders or clearly
                                      labelled demo tracking.

  **LangGraph Orchestrator**          Routes tasks between agents,
                                      maintains workflow state and
                                      manages re-planning or
                                      clarification.

  **RAG Knowledge Base**              Retrieves relevant scheme documents
                                      and source passages to ground
                                      answers.

  **Verification layer**              Checks source identity, dates,
                                      relevance and conflicts before
                                      information is used.

  **Shared memory / action log**      Holds only necessary session or
                                      user-approved context and records
                                      important actions.
  -----------------------------------------------------------------------

The architecture is a proposal until the corresponding components have
been implemented and tested.

------------------------------------------------------------------------

## 6. Government data and source strategy

The quality of Scheme Saathi depends on using trustworthy, current
information.

### 6.1 myScheme

**Intended use:** Scheme discovery and retrieval of scheme information
through the available myScheme APIs or authorised access route.

Official portal: https://www.myscheme.gov.in/\
API documentation:
https://docs.myscheme.in/category/search-versioned-api

The team must confirm the current API access process, permitted usage,
available fields, rate limits and any approval requirements before
claiming a live integration.

### 6.2 data.gov.in

**Intended use:** Access to relevant official open-government datasets
that can support discovery or provide contextual data.

Portal: https://www.data.gov.in/

API access may require registration and an API key. Dataset coverage and
update frequency vary. A dataset should only be used when it is relevant
to the question and its metadata and update date have been checked.

### 6.3 API Setu

**Intended use:** Connect to specific government APIs where the team has
permission and the API is suitable for the workflow.

Portal: https://apisetu.gov.in/

API Setu is an API marketplace, not blanket permission to use every
government API. Access may depend on the API publisher, registration,
subscription, approval and credentials. Do not claim an integration is
live until it has been authorised and tested.

### 6.4 Official ministry and department sources

**Intended use:** Verify scheme eligibility conditions, required
documents, application procedures, deadlines and official contact
information.

Official scheme guidelines, notifications and department pages should be
treated as the authority for eligibility. Search snippets or third-party
summaries must not override official documents.

### Source verification rules

For each important scheme fact, store or display: - Source title and
issuing department. - Official source URL. - Publication or update date,
when available. - Date last checked by Scheme Saathi. - Relevant passage
or section supporting the claim. - Any uncertainty, conflict or missing
information.

If the source does not show an update date, display **"Update date not
available"** rather than guessing. A last-verified date means the system
checked the source on that date; it does not mean the government has
recently updated the source.

------------------------------------------------------------------------

## 7. Proposed technology stack

The following is the team's **proposed stack**, not a statement that
every component is already implemented.

  -----------------------------------------------------------------------
  Layer                   Proposed technology     Purpose
  ----------------------- ----------------------- -----------------------
  LLM                     Gemini API              Natural-language
                                                  understanding,
                                                  explanations and agent
                                                  reasoning.

  Voice                   Bhashini                Indian-language speech
                                                  and language
                                                  capabilities, subject
                                                  to developer access and
                                                  supported services.

  Agent orchestration     LangGraph               Coordinates agents,
                                                  state, conditional
                                                  routing and human
                                                  approval steps.

  RAG / vector search     Embeddings + pgvector   Retrieves relevant
                                                  passages from scheme
                                                  documents.

  Database                PostgreSQL              Stores application
                                                  data, session state and
                                                  structured records as
                                                  permitted.

  Backend                 FastAPI                 API layer and business
                                                  logic.

  Frontend                Next.js PWA             Citizen-facing web
                                                  application with
                                                  responsive and
                                                  installable-web-app
                                                  capabilities.

  Notifications           Scheduled jobs + Web    Reminders and
                          Push                    notifications where
                                                  supported and consented
                                                  to.

  Monitoring              LangSmith / structured  Tracing, debugging and
                          logs                    evaluation of agent
                                                  workflows.

  Deployment              Vercel + cloud-hosted   Frontend hosting and
                          FastAPI                 backend hosting for a
                                                  demo or deployment.
  -----------------------------------------------------------------------

### Practical implementation notes

-   Keep API keys and secrets on the server. Never expose them in
    frontend code, public repositories or screenshots.
-   Free tiers have limits and can change. Check current pricing,
    quotas, retention and acceptable-use terms before choosing a
    service.
-   Do not send sensitive identity, financial or document data to a
    model provider unless the team has reviewed the provider's data
    handling terms and has a suitable consent and security design.
-   Bhashini requires developer onboarding and credentials for the
    relevant services. Keep a text interaction fallback if voice access
    is unavailable.
-   A local or open-source speech option may be evaluated as a fallback,
    but only claim it is part of the working product after it has been
    integrated and tested.
-   A cloud-hosted backend may sleep or have usage limits on free/demo
    tiers. Test the demo environment before presentation day.
-   LangSmith is optional. Structured application logs can be used
    during early development if tracing is not configured.

------------------------------------------------------------------------

## 8. MVP scope

The MVP should demonstrate a small, credible end-to-end journey rather
than claim to automate every government service.

### Planned MVP capabilities

1.  **Guest mode** so a citizen can explore the service without creating
    an account.
2.  **Optional, skippable five-question survey** to collect basic
    context where useful.
3.  **Hindi and English interaction** as the initial language scope,
    with any additional language support clearly identified according to
    actual testing.
4.  **Scheme discovery** for a limited, curated set of approximately
    10--15 schemes.
5.  **Eligibility explanation** using the four verdicts and showing the
    conditions, missing information and official sources.
6.  **Personalised document checklist** based on verified scheme
    requirements.
7.  **Document upload with review and consent** before extracted
    information is used.
8.  **Form or application-draft preparation** for citizen review; no
    autonomous final submission.
9.  **Audit trail** showing important agent actions, source references
    and citizen approvals.
10. **Simulated DigiLocker and application tracking**, clearly marked as
    simulated if real authorised integrations are not available.
11. **Deadline or status reminders** only where the source and
    notification mechanism are reliable and the citizen has opted in.

### MVP boundaries

-   Start with a limited number of schemes and a clearly defined
    geography or beneficiary scope.
-   Prefer reliable official sources over broad but unverified coverage.
-   Demonstrate the full journey for one or two realistic test
    scenarios.
-   Do not claim all Indian schemes, all states or all languages are
    supported.
-   Do not claim live government API access unless credentials,
    permission and successful tests exist.
-   Do not claim actual application status unless it comes from an
    authorised, real source.
-   Do not claim guaranteed eligibility or approval.

### Out of scope for the initial MVP

These may be future enhancements, not MVP commitments: - Universal
integration with every state and central government portal. - Automatic
final submission of applications. - Guaranteed real-time status from
every department. - Full DigiLocker integration without authorised
access. - Support for every Indian language before quality testing. -
Automated decisions that replace government authorities.

------------------------------------------------------------------------

## 9. End-to-end citizen workflow

A typical journey should work as follows:

1.  **Start:** Citizen opens Scheme Saathi and chooses voice or text.
2.  **Guest or account path:** Citizen can continue in guest mode. An
    optional survey may be skipped.
3.  **Understand:** Intake Agent asks only the questions needed to
    understand the request.
4.  **Discover:** Scheme Discovery Agent searches the available verified
    scheme sources.
5.  **Explain:** The system presents relevant schemes in simple language
    and explains why each may fit.
6.  **Check:** Eligibility Agent compares confirmed citizen details with
    published conditions.
7.  **Clarify:** If information is missing or sources conflict, the
    system asks a focused question or flags uncertainty.
8.  **Checklist:** Document Agent prepares a source-backed checklist.
9.  **Upload (optional):** Citizen chooses whether to upload a document
    and gives explicit consent.
10. **Review:** Extracted details are shown to the citizen for
    correction and confirmation before use.
11. **Prepare:** The system creates a draft or guides the citizen to the
    official application channel.
12. **Approve:** Citizen reviews and approves any document use or draft.
    The citizen performs final submission.
13. **Track:** The system explains how to track progress. Any simulated
    tracker is clearly labelled.
14. **Remind:** Opt-in reminders are provided only when supported by
    reliable dates or status information.
15. **Audit:** Important actions, sources and approvals are recorded in
    an appropriate audit trail.

------------------------------------------------------------------------

## 10. Safety, privacy and reliability

Trust is a core product requirement, not an optional feature.

### Human control

-   The citizen controls whether to upload a document.
-   The system asks for consent before using extracted document details.
-   The citizen can review, correct or reject extracted details.
-   The citizen reviews application drafts before using them.
-   The citizen completes final submission through the official channel.
-   No scheme approval is promised.

### Data minimisation

-   Ask only for information needed for the current task.
-   Explain why sensitive information is requested.
-   Avoid storing raw documents unless storage is necessary, approved
    and protected.
-   Define retention and deletion behaviour before collecting real user
    data.
-   Do not use personal data for unrelated purposes.

### Security

-   Use HTTPS for network communication.
-   Store secrets in server-side environment variables or a secrets
    manager.
-   Apply access controls to user data and uploaded documents.
-   Encrypt data in transit and at rest where supported by the selected
    infrastructure.
-   Restrict access to logs and avoid logging passwords, OTPs, full
    identity numbers or document contents.
-   Test file upload validation and access permissions.

### OTP and consent

If OTP is part of the prototype, clearly state what it verifies. An OTP
is not proof of government eligibility or document authenticity. Do not
claim a government identity verification unless a real authorised
service provides it.

### Audit trail

Record relevant events such as: - User consent granted or withdrawn. -
Document uploaded, reviewed or rejected. - Extracted information
confirmed or corrected. - Source retrieved and used. - Eligibility
result generated. - Draft prepared and approved. - Simulated action
performed.

The audit trail should avoid storing unnecessary sensitive content. It
should identify whether an action was performed by the citizen, an agent
or a simulated demo component.

### Handling uncertainty

When a source is missing, conflicting or outdated: - Say what could not
be verified. - Do not guess or fabricate a rule. - Show the available
official source and its date. - Ask for clarification where
appropriate. - Refer the citizen to the relevant official department or
helpline.

------------------------------------------------------------------------

## 11. Demo plan

A clear demo should show one complete citizen journey.

### Suggested demo scenario

Use a fictional test citizen and fictional or non-sensitive sample
details. Do not use a real person's identity documents in a public demo.

1.  Open Scheme Saathi in Hindi or English.
2.  Continue in guest mode.
3.  Skip or complete the optional survey.
4.  Ask for help finding a relevant government scheme.
5.  Show the discovery results and official source references.
6.  Open one scheme and demonstrate the eligibility explanation.
7.  Show one of the four eligibility outcomes and explain the evidence.
8.  Generate a personalised document checklist.
9.  Demonstrate a sample document upload only if the upload flow is
    implemented; show the consent and review screen.
10. Prepare a draft or show the next official application step.
11. Show the audit trail.
12. If demonstrating tracking or DigiLocker, display a clear **SIMULATED
    DEMO** label.

### Demo discipline

-   Prepare a backup recording or screenshots in case internet or API
    access fails.
-   Do not present mock data as live government data.
-   Do not claim an API call succeeded unless it actually did.
-   Do not show real personal information.
-   Make the implemented/planned/simulated status visible in the
    presentation and demo.

------------------------------------------------------------------------

## 12. Evaluation: how we will measure success

The team should evaluate the prototype with test cases and report actual
results. Targets are not results.

Suggested metrics:

  ------------------------------------------------------------------------
  Metric                  What it measures         How to test
  ----------------------- ------------------------ -----------------------
  Scheme discovery time   Time needed to find      Compare a defined
                          relevant schemes         manual baseline with
                                                   the prototype using the
                                                   same test cases.

  Eligibility explanation Whether the explanation  Have test cases
  correctness             matches official rules   reviewed against
                                                   official scheme
                                                   guidelines.

  Checklist correctness   Whether required         Compare generated
                          documents and permitted  checklists with
                          alternatives are         official documents.
                          accurately represented   

  Voice recognition       Whether spoken requests  Test with varied
  quality                 are transcribed          speakers, accents and
                          correctly                realistic environments.

  Source coverage         Whether important claims Audit a sample of
                          have traceable official  scheme responses.
                          references               

  Uncertainty handling    Whether the system asks  Test missing,
                          or flags instead of      conflicting and
                          guessing                 outdated information.

  User task completion    Whether users can        Observe representative
                          complete the             users completing test
                          discovery-to-checklist   scenarios.
                          journey                  
  ------------------------------------------------------------------------

The presentation may include target values, but the team must label them
**targets** until measured. Report test size, method and limitations
alongside any measured result.

------------------------------------------------------------------------

## 13. Suggested team workstreams

Adapt these responsibilities to the actual team size and skills. These
are suggested workstreams, not assigned names.

  -----------------------------------------------------------------------
  Workstream                          Responsibilities
  ----------------------------------- -----------------------------------
  Product and research                Define user journeys, choose the
                                      initial schemes, verify official
                                      guidelines and maintain the scope.

  Frontend                            Build the Next.js PWA, conversation
                                      interface, guest mode, survey,
                                      consent screens and review screens.

  Backend and integrations            Build FastAPI endpoints, connect
                                      approved government data sources
                                      and manage credentials securely.

  AI and orchestration                Implement LangGraph workflows,
                                      agent routing, RAG retrieval and
                                      grounded explanations.

  Data and verification               Collect official scheme documents,
                                      structure metadata, track source
                                      dates and test retrieval quality.

  Testing and demo                    Create test scenarios, validate
                                      eligibility and checklists, test
                                      failure cases and prepare the demo.

  Security and privacy                Review consent, document handling,
                                      data minimisation, access controls
                                      and audit logging.
  -----------------------------------------------------------------------

One person may own multiple workstreams. Every feature should have a
named owner in the team's internal task tracker.

------------------------------------------------------------------------

## 14. Suggested development milestones

### Milestone 1 --- Scope and source collection

-   Select the initial 10--15 schemes.
-   Collect official guidelines and source links.
-   Record publication/update dates where available.
-   Define the test citizen scenarios and expected outcomes.

### Milestone 2 --- Basic citizen experience

-   Build the responsive frontend.
-   Add guest mode and optional survey.
-   Add a text-based intake flow.
-   Add a basic scheme discovery view.

### Milestone 3 --- Grounded answers

-   Prepare the scheme knowledge base.
-   Implement retrieval and source references.
-   Add eligibility outcomes and missing-information handling.
-   Test against official guideline examples.

### Milestone 4 --- Documents and approvals

-   Build the document checklist.
-   Add upload consent and review-before-use flow if in scope.
-   Add draft review and approval.
-   Add the audit trail.

### Milestone 5 --- Voice, tracking and notifications

-   Integrate Bhashini if access is approved and available.
-   Add text fallback.
-   Add reminders only when reliable dates and consent are available.
-   Keep simulated tracking clearly separated from live integrations.

### Milestone 6 --- Testing and presentation

-   Run end-to-end test cases.
-   Fix incorrect or unsupported answers.
-   Test API failures and missing data.
-   Prepare a backup demo.
-   Update the PPT to reflect the actual implementation status.

------------------------------------------------------------------------

## 15. Risks and mitigations

  -----------------------------------------------------------------------
  Risk                                Mitigation
  ----------------------------------- -----------------------------------
  Government API access is delayed or Use a clearly labelled curated demo
  unavailable                         dataset sourced from official
                                      documents; do not call it a live
                                      integration.

  Scheme information becomes outdated Track source dates and
                                      last-verified dates; re-check
                                      before presenting important
                                      eligibility information.

  Conflicting official sources        Flag the conflict and refer to the
                                      responsible department rather than
                                      choosing silently.

  LLM invents a rule or document      Ground responses in retrieved
                                      official passages and require
                                      source-backed outputs.

  Voice recognition performs poorly   Keep text input available and test
                                      language/accent coverage.

  Sensitive documents are mishandled  Use explicit consent,
                                      review-before-use, restricted
                                      access and minimal retention.

  Free hosting or API quotas are      Test limits early and prepare a
  exceeded                            local or recorded fallback demo.

  Simulated features are mistaken for Use persistent, visible SIMULATED
  live integrations                   labels in the UI and presentation.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 16. What we must never claim

Unless it has been implemented, authorised and tested, do not claim
that:

-   Scheme Saathi is connected to every government scheme or portal.
-   API Setu access is automatically available.
-   All APIs are free or unlimited.
-   DigiLocker is live-integrated.
-   Application tracking is receiving real government status updates.
-   The system submits applications autonomously.
-   The system guarantees eligibility, benefits or approval.
-   Every Indian language is fully supported.
-   Every extracted document detail is accurate without citizen review.
-   A target metric has already been achieved.

Use precise labels: - **Implemented:** Built and successfully tested in
the current version. - **Proposed / Planned:** Intended design or future
work, not yet working end-to-end. - **Simulated:** Demonstration
behaviour using mock data or a non-live connector.

------------------------------------------------------------------------

## 17. Useful official links

-   myScheme portal: https://www.myscheme.gov.in/
-   myScheme API documentation:
    https://docs.myscheme.in/category/search-versioned-api
-   data.gov.in: https://www.data.gov.in/
-   API Setu: https://apisetu.gov.in/
-   Bhashini: https://bhashini.gov.in/
-   LangGraph documentation: https://langchain-ai.github.io/langgraph/
-   pgvector: https://github.com/pgvector/pgvector
-   FastAPI documentation: https://fastapi.tiangolo.com/
-   Next.js documentation: https://nextjs.org/docs
-   PostgreSQL documentation: https://www.postgresql.org/docs/
-   Vercel documentation: https://vercel.com/docs

Always check the current official documentation, access requirements and
pricing before implementation.

------------------------------------------------------------------------

## 18. Team checklist before submission or demo

-   [ ] The initial schemes are selected and their official sources are
    recorded.
-   [ ] Eligibility explanations are checked against the official
    guidelines.
-   [ ] Every important scheme claim has a source reference.
-   [ ] Source update dates and Scheme Saathi last-verified dates are
    distinguished.
-   [ ] Guest mode works if described as implemented.
-   [ ] The optional survey can actually be skipped if described as
    implemented.
-   [ ] Document upload requires consent and shows extracted details for
    review before use.
-   [ ] The audit trail records the relevant actions without exposing
    unnecessary sensitive data.
-   [ ] Simulated DigiLocker and tracking are visibly labelled.
-   [ ] No live API integration is claimed without credentials,
    permission and successful tests.
-   [ ] The citizen remains responsible for final application
    submission.
-   [ ] The demo uses fictional or non-sensitive sample data.
-   [ ] The team can explain which features are implemented, planned and
    simulated.
-   [ ] All team names, institute details and presentation claims are
    accurate.

------------------------------------------------------------------------

## 19. Final summary

Scheme Saathi is intended to make government-scheme discovery and
application preparation simpler, more understandable and more
accessible. Its value comes from combining specialised AI agents with
official-source retrieval, transparent eligibility explanations,
personalised checklists, consent-based document review and clear human
approval.

The project's credibility depends on three principles:

1.  **Ground every important scheme claim in an official source.**
2.  **Keep the citizen in control of personal data, documents and final
    submission.**
3.  **Be honest about what is implemented, what is planned and what is
    simulated.**

Build a small journey that works reliably, demonstrate it transparently,
and expand only when the sources, permissions and safeguards are ready.
