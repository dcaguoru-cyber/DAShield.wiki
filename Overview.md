# DAShield

## A Cross-Platform Consent and Identity Protection Layer for Generative AI

**Document type:** Product proposition and strategic concept report\
**Status:** Early-stage concept / proposed architecture\
**Project:** DAShield\
**Founder:** David Aguoru\
**Version:** 1.0\
**Date:** November 2026

------------------------------------------------------------------------

## Executive Summary

DAShield is a proposed privacy-focused consent and identity-protection
platform designed to help prevent the unauthorised use of identifiable
real people's likenesses in AI-generated or AI-manipulated media.

Its central proposition is to provide a **cross-platform
consent-verification layer** that can be integrated into generative AI
services, including image- and video-generation products such as
ChatGPT, Grok, Google Gemini, Microsoft Copilot, Midjourney, Adobe
Firefly and other current or future AI agents.

DAShield is not intended to become another image-generation model. It is
intended to work alongside participating AI providers. When a generation
request appears to involve an identifiable real person, an integrated
provider could call DAShield's verification service to determine whether
the relevant use has been authorised. Depending on the result, the
provider could allow the request, decline it, request additional
verification or route it for further review.

The proposed system combines:

-   Identity enrolment and verification.
-   Detection or assessment of identifiable real-person likenesses.
-   Consent preferences and purpose-specific permissions.
-   Real-time consent requests and notifications.
-   A secure, auditable record of consent decisions.
-   An API and software development kit (SDK) for integration by AI
    providers.
-   Revocation and dispute-handling processes.

The long-term ambition is to make consent verification an expected
component of responsible generative AI infrastructure. DAShield would
seek adoption through technical partnerships, standards development and
engagement with regulators, civil society and the wider AI industry.

This report describes the problem, product proposition, users, operating
model, proposed architecture, privacy and security principles, adoption
strategy, commercial model, risks, roadmap and measures of success. It
distinguishes the long-term vision from what can realistically be
delivered in an initial prototype.

**Important scope qualification:** DAShield cannot enforce consent
across every AI service merely by existing as a standalone application.
Strong enforcement requires cooperation and technical integration by
each provider, or adoption of a compatible industry standard. DAShield
can offer complementary user-side tools, but these cannot reliably
control generation inside closed third-party systems.

------------------------------------------------------------------------

## 1. Introduction and Background

Generative AI systems can create, transform and distribute realistic
images and videos at increasing speed and scale. These capabilities
support legitimate creativity, education, entertainment, accessibility
and commercial production. They also create risks when a person's face,
body, voice or other recognisable characteristics are used without their
knowledge or permission.

Examples of potential misuse include:

-   Non-consensual sexualised or intimate imagery.
-   Humiliating, degrading or abusive depictions.
-   False endorsements or fabricated statements.
-   Impersonation and identity fraud.
-   Political or reputational manipulation.
-   Unauthorised commercial use of a person's likeness.
-   Alterations of personal photographs that misrepresent the subject.

Existing safety controls, reporting tools and deepfake-detection systems
can help address some of these harms. However, detection and removal are
often reactive: the content may already have been generated, shared or
copied before action is taken. Detection tools can also make mistakes,
and no automated classifier can reliably determine every person's
identity, intent or consent in every context.

DAShield approaches the problem from a different direction. Instead of
relying only on identifying harmful content after creation, it proposes
a mechanism for checking permission before a participating service
generates or materially manipulates an identifiable real person's
likeness.

The proposition is not that every image of a real person is inherently
harmful or should be prohibited. People should be able to create images
of themselves, use fictional characters, make consensual edits and
engage in legitimate artistic expression. The objective is to
distinguish authorised use from use that lacks appropriate permission.

## 2. Problem Statement

There is no universally adopted, interoperable mechanism through which
an individual can express, manage and verify consent for the use of
their likeness across multiple generative AI platforms.

Consent is often fragmented across services. A person may have no
practical way to communicate their preferences to an unfamiliar AI
provider, while the provider may have no reliable means of checking
whether the person depicted has authorised a particular use.

This creates several connected problems:

1.  **Fragmented permissions:** Consent given or refused in one service
    may not be recognised elsewhere.
2.  **Reactive protection:** Reporting and takedown mechanisms generally
    operate after content has been created or shared.
3.  **Identity uncertainty:** A platform may not know whether a
    submitted image depicts a real person, a fictional character, the
    requester or somebody else.
4.  **Consent ambiguity:** A general statement of permission may not
    cover every purpose, context, audience, platform or duration.
5.  **Limited individual control:** People may struggle to manage,
    review or revoke permissions across different services.
6.  **Inconsistent provider practices:** Different AI providers may
    implement different safeguards and consent workflows.

DAShield proposes a shared verification service and permission framework
that participating providers can consult during relevant generation
workflows.

## 3. Vision, Mission and Core Proposition

### 3.1 Vision

A generative AI ecosystem in which the use of an identifiable person's
likeness is subject to clear, meaningful and verifiable permission,
supported by interoperable consent infrastructure.

### 3.2 Mission

To develop accessible identity and consent-protection technology that
helps individuals control how their likenesses are used in AI-generated
and AI-manipulated media, while enabling AI providers to incorporate
consent checks into their products.

### 3.3 Core proposition

**DAShield is a cross-platform AI consent and identity-protection layer
that aims to make permission a verifiable part of generating or
manipulating identifiable real people's likenesses.**

Through identity verification, likeness assessment, configurable consent
preferences, real-time authorisation and provider integrations, DAShield
seeks to give individuals greater control and help AI providers make
more informed generation decisions.

### 3.4 Guiding principle

**AI should enable creativity without giving people unrestricted
permission to use somebody else's identity.**

DAShield is not intended to prohibit legitimate AI creativity. It is
intended to make consent more practical, transparent and enforceable
within participating services.

## 4. Product Scope and Intended Users

DAShield has two connected user groups.

### 4.1 Individuals

Individuals use DAShield to:

-   Establish and manage a verified identity profile.
-   Register consent preferences for use of their likeness.
-   Approve or decline specific requests.
-   Define permissions by purpose, platform, duration or other relevant
    conditions.
-   Receive notifications when a participating provider requests
    authorisation.
-   Review a history of consent decisions.
-   Revoke permissions where technically and contractually possible.
-   Report suspected misuse or incorrect identity matches.

Individual protection is intended to be free. Access to core consent and
permission-management functions should not depend on an individual's
ability to pay.

### 4.2 AI providers and organisations

AI providers, creative platforms, enterprise customers and developers
could integrate DAShield to:

-   Submit relevant generation requests for consent assessment.
-   Receive a standardised decision response.
-   Check existing permissions.
-   Initiate a real-time consent request.
-   Record a provider-side reference to the decision.
-   Demonstrate that a consent-checking process was followed.
-   Handle disputes and verification failures consistently.

DAShield would not certify that a provider's entire service is safe or
legally compliant. An integration would demonstrate use of a particular
consent workflow, not guarantee that all misuse has been prevented.

## 5. Proposed User Experience and Operating Workflow

The following workflow describes the intended experience for a
participating AI service.

### Step 1 --- A generation request is submitted

A user asks an AI service to generate or edit an image or video. The
request may include an uploaded photograph, a named individual or a
description that could refer to an identifiable person.

### Step 2 --- The provider assesses whether a consent check is relevant

The AI provider applies its own safety and identity-assessment controls.
If the request appears to involve an identifiable real person and falls
within the provider's DAShield integration policy, it submits a
consent-check request.

DAShield should not assume that every image contains a real person or
that every reference to a person requires the same process. Fictional
characters, public-domain artistic references, self-images and other
legitimate cases need carefully designed handling.

### Step 3 --- DAShield assesses the request

The request may contain a provider identifier, a secure reference to the
media or a privacy-preserving representation, the intended use, the
requesting account's relevant verification status and the subject's
claimed identity.

The system checks whether a suitable permission already exists. If
identity or consent cannot be established with sufficient confidence,
the outcome should be uncertain rather than automatically treated as
approval.

### Step 4 --- Existing permission or real-time consent

There are two main routes:

**Pre-authorised consent:** The individual has previously set a
permission that covers the proposed use and the participating provider.

**Real-time consent:** The individual receives a request explaining what
is proposed. The request should identify the requesting service,
intended use, relevant media, scope and duration. The individual can
approve, decline or request clarification.

Consent should be specific, informed, freely given and recorded.
Silence, non-response or inability to contact the individual must not be
interpreted as consent.

### Step 5 --- A decision is returned

DAShield returns a standardised response to the provider, for example:

-   `APPROVED` --- a valid permission matching the request was found.
-   `DENIED` --- permission was explicitly declined or is not available
    under the applicable policy.
-   `PENDING` --- a real-time request is awaiting a response.
-   `UNVERIFIED` --- the relevant identity or permission could not be
    established.
-   `REVIEW_REQUIRED` --- a dispute, ambiguity or risk requires further
    assessment.
-   `EXPIRED` --- a previously valid permission is no longer current.

The provider remains responsible for applying the response within its
own generation and safety systems.

### Step 6 --- The provider applies its generation policy

A participating service can proceed only where its own policies and
applicable law permit it and the required DAShield consent condition is
satisfied. An approval from DAShield must never override other safety
restrictions, intellectual-property obligations or legal requirements.

### Step 7 --- The decision is recorded

DAShield and the provider retain proportionate records sufficient to
support auditing, dispute resolution and security. Records should avoid
retaining the underlying image or unnecessary personal data whenever a
less intrusive reference or cryptographic proof is sufficient.

------------------------------------------------------------------------

## 6. Consent Model

A central design requirement is that consent must not be treated as a
single, unlimited yes-or-no permission.

### 6.1 Granular permissions

The individual should be able to define permissions according to
relevant dimensions, such as:

-   **Purpose:** personal, artistic, educational, commercial,
    promotional or other specified use.
-   **Media type:** still image, video, animation or other supported
    media.
-   **Platform:** a named participating service or an agreed class of
    services.
-   **Duration:** one-time, time-limited or ongoing until revoked.
-   **Context:** a description of the intended depiction or
    transformation.
-   **Distribution:** private use, public posting or commercial
    distribution, where this can be meaningfully controlled.

The interface should explain the consequences of each permission in
accessible language.

### 6.2 Consent revocation

Individuals should be able to withdraw future permission. A revocation
event should update the consent record and be communicated to
participating providers where appropriate.

Revocation cannot guarantee that already generated content, screenshots,
downloads or copies have been erased. DAShield must communicate this
limitation clearly. Providers may have separate obligations and
processes for removing or restricting existing content.

### 6.3 Multiple people in one image

Where an image contains several identifiable people, consent should be
assessed for each relevant individual. One person's permission should
not be treated as permission on behalf of everyone else unless there is
a valid legal basis and appropriate authority.

### 6.4 Minors and vulnerable individuals

The product must have a heightened-protection approach for minors and
vulnerable individuals. Age assurance, parental or guardian authority,
safeguarding and applicable legal requirements need specialist legal and
child-safety review. A simple self-declaration should not be treated as
sufficient in high-risk situations.

### 6.5 Public figures and public-interest contexts

DAShield must not assume that public visibility removes a person's
interests in their likeness. At the same time, consent workflows must be
designed carefully around journalism, satire, commentary,
public-interest expression, historical material and other contexts where
consent may not be the only relevant consideration.

DAShield should provide configurable policy and review mechanisms rather
than claim that every use of a public figure requires consent in every
jurisdiction.

------------------------------------------------------------------------

## 7. Identity Verification and Likeness Assessment

Identity verification is one of the most technically and ethically
challenging aspects of DAShield.

### 7.1 Identity enrolment

An individual may create a DAShield account and complete an appropriate
identity-verification process. Depending on the use case and risk level,
this could involve a trusted identity-verification provider, document
checks, liveness checks or other proportionate methods.

DAShield should avoid collecting more identity information than
necessary. Where possible, it should retain a verification result or
token rather than copies of identity documents.

### 7.2 Liveness and self-verification

The product may offer a live verification flow to help an individual
demonstrate that they control the account and correspond to a submitted
reference image. Facial liveness or interactive challenges may be
considered, but they are not infallible and should not be presented as
definitive proof on their own.

Eye-based interaction may be explored as one possible liveness signal,
but it must not be treated as a standalone identity test. Accessibility,
spoofing, device quality, bias and false-rejection risks require
evaluation.

### 7.3 Likeness matching

A participating provider may use its own systems to assess whether an
image appears to depict a real person. DAShield could support matching
against enrolled profiles where there is a lawful basis, a clear purpose
and appropriate safeguards.

A likeness match is not proof of identity or consent. False matches,
lookalikes, low-quality images, twins, age changes, image alterations
and synthetic media can all create uncertainty.

### 7.4 Confidence and uncertainty

DAShield should use confidence thresholds and an explicit uncertainty
state. Low-confidence results should not silently become approvals. The
system should support additional verification, manual review or a safe
refusal to authorise the request.

### 7.5 No universal identity recognition claim

DAShield should not claim that it can identify every person in every
image. Its first versions should focus on a controlled enrolment and
consent workflow, with limited, testable matching capabilities.

------------------------------------------------------------------------

## 8. Proposed Technical Architecture

DAShield is intended to operate as a central service with integration
points for external providers.

### 8.1 Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Individual application              Account, verification journey,
                                      permissions, notifications and
                                      history

  Identity service                    Manages proportionate
                                      identity-verification outcomes

  Consent management service          Stores and evaluates permission
                                      rules

  Consent API                         Receives provider requests and
                                      returns standardised decisions

  Provider SDK                        Simplifies integration into
                                      participating services

  Notification service                Delivers consent requests and
                                      status updates

  Audit service                       Maintains tamper-evident records of
                                      important events

  Review and dispute service          Handles contested matches,
                                      complaints and appeals

  Administration console              Supports controlled operations,
                                      monitoring and support
  -----------------------------------------------------------------------

### 8.2 High-level integration flow

``` mermaid
flowchart TD
    A[User submits image-generation request] --> B[Participating AI provider]
    B --> C{Does request require a consent check?}
    C -->|No| D[Provider applies its normal safety policies]
    C -->|Yes| E[DAShield Consent API]
    E --> F[Identity and likeness assessment]
    F --> G[Consent management service]
    G --> H{Matching valid permission?}
    H -->|Yes| I[Return APPROVED]
    H -->|No| J[Request real-time consent or further review]
    J --> K{Decision}
    K -->|Approved| I
    K -->|Declined| L[Return DENIED]
    K -->|Uncertain or pending| M[Return UNVERIFIED / PENDING / REVIEW_REQUIRED]
    I --> N[Provider applies its own safety checks]
    L --> O[Provider blocks or changes request]
    M --> P[Provider pauses, limits or declines request]
    N --> Q[Generation proceeds if all requirements pass]
```

### 8.3 API design principles

The API should be:

-   Secure, authenticated and authorised for each provider.
-   Versioned and documented.
-   Designed for low latency and high availability.
-   Idempotent where repeated requests are possible.
-   Auditable without exposing unnecessary personal data.
-   Explicit about uncertainty, expiry and revocation.
-   Resilient to replay, tampering and unauthorised access.
-   Capable of returning a decision reference for later audit.

A conceptual request might include:

``` json
{
  "request_id": "provider-generated-unique-id",
  "provider_id": "participating-provider",
  "purpose": "image_generation",
  "media_type": "image",
  "subject_reference": "privacy-preserving-subject-reference",
  "requested_scope": {
    "use": "creative_edit",
    "distribution": "private"
  },
  "consent_policy_version": "1.0"
}
```

A conceptual response might include:

``` json
{
  "request_id": "provider-generated-unique-id",
  "decision": "PENDING",
  "reason_code": "SUBJECT_AUTHORISATION_REQUIRED",
  "decision_reference": "dtt-shield-decision-reference",
  "expires_at": "2026-11-28T12:00:00Z"
}
```

These are illustrative schemas, not a production API specification.
Production design must define authentication, data minimisation, subject
matching, error handling, retention, signatures, replay protection and
provider responsibilities.

### 8.4 Integration options

DAShield should support more than one integration pattern:

1.  **Direct API integration:** A provider calls DAShield from its
    generation workflow.
2.  **SDK integration:** A provider uses a maintained software library
    to implement the consent workflow.
3.  **Industry-standard protocol:** Providers implement a published
    interoperable specification compatible with DAShield.
4.  **User-side assistance:** Browser extensions or companion tools help
    users access consent information, where technically possible. These
    are supplementary and cannot guarantee control over a provider's
    backend.

The most reliable enforcement point is inside the AI provider's own
generation pipeline, before the relevant output is created.

------------------------------------------------------------------------

## 9. Cross-Platform Adoption Strategy

DAShield's universal ambition depends on adoption by independent AI
providers. It cannot compel private services to integrate its technology
simply through an application launch.

### 9.1 Target ecosystem

Potential integration partners include:

-   OpenAI and ChatGPT.
-   xAI and Grok.
-   Google and Gemini.
-   Microsoft and Copilot.
-   Midjourney.
-   Adobe and Firefly.
-   Other image and video generation providers, model hosts, creative
    software companies and AI agent developers.

These are prospective targets, not existing partners or confirmed
adopters.

### 9.2 Why providers might integrate

DAShield should demonstrate practical value to providers:

-   A reusable consent workflow instead of each provider building every
    component independently.
-   Better user controls and transparency.
-   A consistent way to process permission requests.
-   Auditable decision records.
-   Potential support for responsible AI governance and risk management.
-   A way to respond to user and organisational demand for stronger
    identity protections.

DAShield must avoid promising that integration automatically guarantees
regulatory compliance or eliminates deepfakes.

### 9.3 Adoption pathway

**Phase 1 --- Demonstrate a working prototype**

Build an individual consent dashboard, permission engine, simulated
provider API and test workflow. Demonstrate approval, denial, pending,
expiry and revocation.

**Phase 2 --- Pilot with a controlled partner**

Work with a small AI developer, creative platform, university research
group or sandbox environment. Evaluate latency, accuracy, user
comprehension, false matches and operational costs.

**Phase 3 --- Publish an integration specification**

Release API documentation, SDK examples, security requirements and a
consent-decision vocabulary. Invite independent technical and legal
review.

**Phase 4 --- Approach major providers**

Present evidence from the pilot and propose integration discussions with
major AI platforms. Prioritise a narrow, practical use case rather than
asking providers to adopt an untested universal system immediately.

**Phase 5 --- Standards and ecosystem development**

Explore collaboration with standards bodies, technical consortia,
regulators, civil society and other relevant organisations. The
longer-term objective is interoperability and broad adoption, not
dependence on a single vendor.

------------------------------------------------------------------------

## 10. Privacy, Security, Ethics and Governance

DAShield would process highly sensitive identity and consent
information. Privacy and security must therefore be foundational design
requirements.

### 10.1 Data minimisation

DAShield should collect only information needed for a clearly defined
purpose. Where feasible:

-   Store verification outcomes instead of identity-document copies.
-   Use pseudonymous subject references.
-   Avoid retaining uploaded images after assessment unless retention is
    necessary and justified.
-   Avoid storing biometric templates centrally unless a robust
    necessity, legal basis and security case have been established.
-   Separate identity data, consent records and provider transaction
    data.
-   Define retention and deletion schedules.

### 10.2 Biometric and personal data safeguards

Facial templates, liveness information and identity records can create
significant privacy risks. Their use requires specialist legal advice, a
documented lawful basis, appropriate transparency, security controls and
assessment of whether the information falls within special-category
biometric data rules under applicable law.

DAShield should commission a Data Protection Impact Assessment (DPIA)
before processing high-risk personal or biometric data at scale. It
should obtain specialist advice on UK GDPR, the Data Protection Act 2018
and other relevant jurisdictions.

### 10.3 Security controls

Proposed controls include:

-   Encryption in transit and at rest.
-   Strong provider authentication and scoped authorisation.
-   Role-based access controls.
-   Multi-factor authentication for sensitive account actions.
-   Secure key management and rotation.
-   Tamper-evident audit records.
-   Rate limiting and abuse monitoring.
-   Secure software development and independent penetration testing.
-   Incident response and breach notification procedures.
-   Protection against account takeover, replay attacks and fraudulent
    consent requests.

### 10.4 Consent integrity

DAShield must protect against coercion, impersonation and fraudulent
approvals. Consent screens should clearly explain what is being
authorised and who is requesting it. High-risk permissions may require
step-up verification.

A record that a button was clicked is not, by itself, proof that consent
was informed, freely given or legally valid.

### 10.5 Fairness and accessibility

Identity and likeness systems may perform differently across demographic
groups, ages, skin tones, disabilities, image quality and devices.
DAShield should test for disparate error rates, provide accessible
alternatives and avoid making a single biometric method mandatory.

### 10.6 Governance and accountability

DAShield should establish:

-   Clear controller and processor responsibilities.
-   A documented data-protection and retention policy.
-   A process for access, correction, deletion and complaints.
-   Independent security and privacy reviews.
-   A dispute and appeal process.
-   Transparency reporting as the service matures.
-   Clear limitations on how consent data may be used.

------------------------------------------------------------------------

## 11. Limitations and Key Risks

The proposition is ambitious and faces substantial technical, commercial
and legal challenges.

  -----------------------------------------------------------------------
  Risk                    Why it matters          Proposed mitigation
  ----------------------- ----------------------- -----------------------
  Provider non-adoption   DAShield cannot         Start with pilots,
                          directly control closed demonstrate value and
                          platforms without       publish an open
                          integration             protocol

  False identity matches  A lookalike could be    Confidence thresholds,
                          incorrectly associated  uncertainty states and
                          with an enrolled person appeals

  Missed matches          A real person may not   Provider-side safety
                          be recognised           checks and conservative
                                                  handling

  Fraudulent consent      An attacker could       Strong account security
                          impersonate the subject and proportionate
                                                  verification

  Privacy breach          Identity and consent    Data minimisation,
                          records are sensitive   encryption, separation
                                                  and audits

  Consent coercion        A person may be         Clear controls,
                          pressured to approve    revocation and
                          use                     safeguarding procedures

  Latency and             Consent checks could    Efficient API design,
  availability            slow or interrupt       resilience and clear
                          generation              timeout policies

  Cross-border legal      Consent and likeness    Jurisdiction-aware
  differences             rules vary by           policies and specialist
                          jurisdiction            legal advice

  Existing copies         Revocation cannot erase Explain limits and
                          all previously          support provider-side
                          distributed media       removal processes

  Circumvention           Users may use           Broader partnerships,
                          non-integrated tools or standards and
                          local models            complementary user
                                                  tools
  -----------------------------------------------------------------------

### 11.1 Fail-safe behaviour

A provider integration must define what happens if DAShield is
unavailable. For requests that require consent verification, the
provider should not treat a timeout as approval. It may pause, retry,
request another verification route or decline the request under its own
policy.

### 11.2 Avoiding overclaim

DAShield should not claim that it:

-   Prevents all deepfakes.
-   Identifies every person in every image.
-   Guarantees that an image cannot be generated elsewhere.
-   Guarantees removal of all existing copies.
-   Guarantees legal compliance for an integrated provider.
-   Proves consent solely through facial or eye verification.

Credibility depends on presenting the system as a practical
consent-verification mechanism with clearly defined boundaries.

------------------------------------------------------------------------

## 12. Business and Sustainability Model

The proposed model is **free core protection for individuals, with
commercial revenue from organisations and integrations**.

### 12.1 Individual offering

Core individual capabilities should be free:

-   Account and consent-profile management.
-   Permission preferences.
-   Approval and decline notifications.
-   Consent history.
-   Revocation controls.
-   Reporting and support pathways.

This aligns with the principle that individuals should not have to pay
to exercise meaningful control over their own likeness.

### 12.2 Organisation revenue

Potential revenue streams include:

-   Enterprise API subscriptions.
-   Usage-based API pricing.
-   Integration and implementation services.
-   Enterprise support and service-level agreements.
-   Custom deployment and governance tooling.
-   Licensing of SDKs or specialist modules, subject to the chosen
    open-standard strategy.

Pricing should be developed only after testing provider demand,
operating costs, infrastructure requirements and the procurement process
of prospective customers.

### 12.3 Commercial positioning

DAShield should position itself as a consent infrastructure provider
rather than a consumer-only deepfake detector. Its potential customers
are organisations that create, distribute, host or enable generative
media.

The free individual service creates the permission network and user
experience; organisational integrations provide the route to sustainable
revenue.

------------------------------------------------------------------------

## 13. Development Roadmap

The following roadmap is indicative. Dates and delivery commitments
should be revised after feasibility work and partner discussions.

### Phase 1 --- Research and specification

-   Define the initial threat model and intended use cases.
-   Review relevant law, privacy guidance and technical standards.
-   Interview individuals, AI developers and potential institutional
    partners.
-   Define consent states, permission scope and dispute handling.
-   Produce a privacy and security architecture.

**Deliverable:** Product requirements document and technical
specification.

### Phase 2 --- Minimum viable prototype

-   Build an individual consent dashboard.
-   Implement account and permission management.
-   Create a simulated AI-provider integration.
-   Build a consent API with standardised responses.
-   Demonstrate approval, denial, pending, expiry and revocation.
-   Record auditable decision references.

**Deliverable:** Demonstrable end-to-end prototype.

### Phase 3 --- Verification research

-   Evaluate identity-enrolment options.
-   Test liveness and likeness-assessment approaches in a controlled
    environment.
-   Measure false acceptance and false rejection.
-   Assess bias, accessibility and privacy implications.
-   Determine whether third-party verification services are appropriate.

**Deliverable:** Verification feasibility and risk report.

### Phase 4 --- Pilot integration

-   Select a willing partner or controlled test platform.
-   Integrate the API into a pre-generation workflow.
-   Test response times, availability and failure handling.
-   Conduct usability and security testing.
-   Gather feedback from participants.

**Deliverable:** Pilot evaluation report and revised integration
toolkit.

### Phase 5 --- Ecosystem expansion

-   Publish API and SDK documentation.
-   Establish partner onboarding processes.
-   Engage major AI providers.
-   Explore industry-standard protocol development.
-   Build a governance and assurance framework.

**Deliverable:** Partner-ready platform and interoperability programme.

### Phase 6 --- Broader media coverage

Subject to technical, legal and commercial validation, extend the system
from still images to video, animation, voice and other forms of
identifiable media.

**Deliverable:** Broader consent-verification infrastructure.

------------------------------------------------------------------------

## 14. Success Measures

DAShield should evaluate outcomes rather than relying only on downloads
or publicity.

### Product and technical measures

-   Number of completed individual consent profiles.
-   Number of participating provider integrations.
-   Percentage of consent requests receiving a clear decision.
-   API latency and availability.
-   Rate of false matches and missed matches in evaluated test sets.
-   Successful revocation propagation to integrated providers.
-   Security incidents and time to resolution.

### User protection measures

-   User understanding of permission scope.
-   Time required to respond to a consent request.
-   Number and type of disputed decisions.
-   Accessibility and verification completion rates.
-   User confidence in consent controls.
-   Evidence of reduced unauthorised generation in controlled pilots.

### Ecosystem measures

-   Number of active provider partners.
-   Number of generation workflows using the protocol.
-   Adoption of the API or compatible open specification.
-   Independent evaluations and standards participation.
-   Provider renewal and integration expansion.

Targets should be set after the first prototype and baseline testing.
DAShield should not publish impact claims without evidence.

------------------------------------------------------------------------

## 15. Research and Validation Questions

The proposition requires further investigation in several areas:

1.  How accurately can a system distinguish an identifiable real
    person's likeness from fictional, synthetic or ambiguous imagery?
2.  What verification methods provide sufficient assurance without
    creating disproportionate biometric privacy risks?
3.  How can consent be represented in a machine-readable format that is
    interoperable across providers?
4.  How should the system handle group photographs, minors, public
    figures, satire, journalism and public-interest uses?
5.  What response-time and availability requirements are acceptable
    within image-generation workflows?
6.  How can revocation be communicated reliably, and what are its limits
    once media has been generated or distributed?
7.  What incentives would persuade major AI providers to integrate an
    independent consent service?
8.  Could an open protocol achieve broader adoption than a proprietary
    API?
9.  What governance model would make users and providers trust a central
    consent infrastructure?
10. How should the system operate when the provider, requester and
    subject are located in different legal jurisdictions?

These questions should guide product research, academic evaluation and
partnership discussions.

------------------------------------------------------------------------

## 16. Strategic Positioning

DAShield's differentiation is its focus on permission before generation
rather than detection after publication.

It is not intended to replace:

-   AI provider safety systems.
-   Deepfake-detection tools.
-   Content moderation.
-   Reporting and takedown processes.
-   Legal remedies for misuse.
-   Existing identity-verification providers.

Instead, it seeks to complement these mechanisms with an interoperable
consent workflow.

The most important strategic decision is to build DAShield for the wider
AI ecosystem rather than for one model or provider. A platform-neutral
design would allow different services to use a common permission
framework while retaining responsibility for their own generation
policies.

The universal ambition should be pursued through open technical
specifications, independent evaluation and provider partnerships. It
should not be represented as an existing universal capability or a
guaranteed outcome.

## 17. Conclusion

The rapid development of generative AI has made the creation and
alteration of realistic media more accessible. Alongside its benefits,
this creates a growing need for practical ways to respect the identities
and permissions of people depicted in AI-generated content.

DAShield proposes a cross-platform response: a consent and
identity-protection layer that participating AI services can consult
before generating or manipulating an identifiable person's likeness.

Its proposed infrastructure combines identity enrolment, likeness
assessment, granular permission management, real-time authorisation,
auditable decisions and developer integrations. Individuals would
receive free core consent-management capabilities, while AI providers
and organisations could pay for API access, integration and enterprise
services.

The largest opportunity is also the largest challenge. DAShield's
long-term impact depends on adoption by independent AI providers,
reliable identity and consent assessment, robust privacy safeguards and
a governance model trusted by individuals and organisations.

The immediate priority should therefore be a focused, testable
prototype---not an unsupported claim of universal protection. By proving
that a consent workflow can operate securely and effectively within one
controlled generation pipeline, DAShield can build the technical
evidence and partnerships needed to pursue broader adoption.

**Long-term proposition:** Make consent verification an integral part of
the generative AI ecosystem, so that the use of identifiable people's
likenesses is subject to clear, meaningful and verifiable permission
across participating image- and video-generation platforms.

------------------------------------------------------------------------

## Appendix A --- Suggested Repository Structure

A GitHub repository could use the following structure:

``` text
DAShield/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── DAShield_Proposition_Report.md
│   ├── product-requirements.md
│   ├── system-architecture.md
│   ├── consent-model.md
│   ├── privacy-and-security.md
│   ├── api-specification.md
│   └── roadmap.md
├── prototype/
│   └── README.md
├── api/
│   └── README.md
├── research/
│   └── README.md
└── assets/
    └── README.md
```

This report is suitable for placement at
`docs/DAShield_Proposition_Report.md`. The other files should be added
as their specifications or implementations are developed. Do not add
empty or misleading implementation claims.

## Appendix B --- Suggested Repository Description

**GitHub description:**

> DAShield is a proposed cross-platform AI consent and
> identity-protection layer designed to help verify permission before
> identifiable real people's likenesses are used in AI-generated images
> and media.

**Suggested repository topics:**

`ai-safety` `digital-identity` `consent-management` `privacy`
`generative-ai` `image-generation` `deepfake-prevention` `api`
`identity-protection`

## Appendix C --- Important Status and Claims

DAShield is an early-stage concept unless and until working components
are implemented and independently evaluated. References to ChatGPT,
Grok, Gemini, Copilot, Midjourney, Adobe Firefly and other services
identify potential integration targets only. They do not imply
endorsement, partnership, access or confirmed adoption.

The API examples and architecture in this report are conceptual. They
are not production-ready specifications. Legal, regulatory, biometric,
security and child-safety requirements must be assessed by qualified
specialists before deployment.

