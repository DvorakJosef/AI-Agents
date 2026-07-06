# Client questionnaire (FAB) — draft answers to Q11–Q13

> Prepared: 2026-07-06 · Basis: **Finshape AI Policy v1.0** (valid, signed 12 June 2026, published in SharePoint Group directives as `02_Finshape AI Policy.pdf`)
> Status: **Draft for Josef's review.** Items marked `[TO CONFIRM — …]` cannot be substantiated from the AI Policy alone and must be confirmed (or deleted) before sending.

---

## Ready-to-paste email reply

Hello,

thank you for the questions — please find our answers below.

### 11Q — Cyber risk models, board reporting metrics and risk appetite vs. AI-accelerated threats

Finshape has incorporated AI-accelerated threats into its security and risk governance primarily through its group-wide **Finshape AI Policy** (effective June 2026) and the associated governance structure:

- **AI-specific threat controls have been added to our security baseline.** The AI Policy introduces explicit, binding controls for AI-era attack vectors: prompt-injection and AI-driven data-leakage defence (instructions embedded in external inputs must be ignored and reported), AI-generated phishing and social-engineering awareness, mandatory use of approved AI tools only, managed/compliant devices only, SSO + MFA, and logging/monitoring of AI tool usage with logs retained 6–12 months and auditable.
- **AI incidents are integrated into our regulatory-grade incident process.** Any suspected leakage of source code, secrets or customer data via an AI tool is classified as an ICT incident. Where the affected service is provided to a banking client, a dedicated DORA Coordinator escalates according to the DORA-derived timelines cascaded in the client contract: initial notification within 24 hours of classification as a major ICT incident, intermediate report within 72 hours, final report within 1 month. This reflects the compressed detection-to-notification timelines that AI-accelerated attacks demand.
- **Dedicated accountability.** An AI Center of Excellence led by a Chief AI Officer owns AI risk governance company-wide, and the AI Policy is reviewed at least annually — or immediately upon material changes in legislation, technology or incident experience — so the risk framework keeps pace with the evolving AI threat landscape rather than a fixed review cycle.
- `[TO CONFIRM — Josef/CISO: whether we can additionally state that enterprise cyber-risk models, board/management reporting metrics, or the formal risk appetite statement have been quantitatively updated for AI threat timelines (e.g. reduced time-to-exploit assumptions, patch-volume KPIs). If not yet done, suggest stating: "A broader refresh of enterprise cyber-risk metrics and risk appetite statements to reflect AI-accelerated threat timelines is planned as part of the next annual risk framework review."]`

As a B2B software provider (an ICT third-party service provider under DORA, not a financial entity), our board-level risk reporting is structured around the obligations cascaded by our banking clients; the measures above are how AI-accelerated threats are reflected in that framework.

### 12Q — EU AI Act preparedness (automated audit, incident reporting, AI-related cybersecurity obligations)

Finshape adopted its group-wide **AI Policy in June 2026, ahead of the 2 August 2026 EU AI Act enforcement date**, specifically to operationalise the AI Act alongside GDPR, DORA, NIS2, the Cyber Resilience Act and applicable EBA Guidelines. Concretely:

- **Role determination completed.** We have formally classified our roles: Deployer (Art. 26) for third-party AI tools used internally; Provider under Art. 3(3) for the AI systems we place on the market under our own brand (Financial Intelligence, Agentic DBOS); Downstream Provider of GPAI models under Art. 3(68); manufacturer under the Cyber Resilience Act Art. 3(12); and ICT third-party service provider under DORA for our banking clients.
- **Product risk classification completed.** Both AI-enabled product lines are classified as **limited-risk** AI systems (neither performs creditworthiness/credit-scoring under Annex III 5(b); no autonomous decisions affecting customers — every action is initiated and confirmed by the end-customer or the bank). Article 50 transparency obligations are implemented (clear disclosure of AI interaction in the chatbot; machine-readable marking of AI-generated content). Any change of intended purpose — in particular anything approaching an Annex III use case — triggers a mandatory re-assessment by our Chief AI Officer before release.
- **Auditability.** Every AI tool must pass a documented approval process including AI Act risk classification, GDPR/DPIA assessment, technical/security review and legal review; all approved tools are recorded in a central Inventory of Approved AI Tools. AI tool usage is logged and auditable; logs are retained a minimum of 6 months for high-risk systems (Art. 26(6)) and 12 months otherwise. For high-risk deployments we additionally require verified provider documentation, a human-oversight plan (Arts. 14, 26(2)) and in-use monitoring (Art. 26(5)).
- **Incident reporting.** Our incident framework maps all applicable regimes: AI Act Art. 73 serious-incident reporting (15 days; 2 days for the most severe cases), GDPR Art. 33 (72 hours to the supervisory authority), and DORA Arts. 17–19 timelines (24 h / 72 h / 1 month) owned by a designated DORA Coordinator who also maintains the register of AI sub-outsourcing (third-party LLM API providers) relevant to clients.
- **Supporting client obligations.** We maintain documentation sufficient to support the Fundamental Rights Impact Assessments (Art. 27) our banking clients may need to perform, including intended purpose, scope of automated processing, input data types, bias mitigations and human-in-the-loop design.
- **AI literacy (Art. 4).** Mandatory AI training at onboarding and at least annual refresher training for all users of AI tools.

**Identified gaps and remediation:** our gap analysis confirmed that we do not develop, train, fine-tune or self-host AI models today (we consume foundation models via third-party APIs), so the GPAI provider obligations of Chapter V do not currently apply to us beyond our downstream-provider duties; our policy contains an explicit trigger to adopt the full provider-obligation package before any future self-hosting. Remaining items on the remediation plan are `[TO CONFIRM — Josef: e.g. full rollout of machine-readable AI-content marking across products, completion of the DORA gap assessment for AI tooling, formal EU AI Act legal review of newly adopted models — with target dates]`. The AI Policy itself is reviewed at least annually and sooner upon material regulatory change (we are actively tracking the EU Digital Omnibus proposal).

### 13Q — Governance for rapid onboarding of new AI-based (defensive) technologies

Onboarding of any new AI technology at Finshape is governed by a single, risk-tiered approval process defined in the Finshape AI Policy:

- **Structured but fast by design.** Requests are bundled by team leaders, approved by the divisional director, and processed through a defined 8-step workflow (ICT ticket → risk assessment → provisioning → 3-month trial with monthly check-ins → final evaluation → knowledge sharing). Standard requests are decided within **10 business days** of a complete submission.
- **Fast track for urgent needs.** Time-sensitive requests are handled ad hoc with a **5-business-day** decision SLA, and tools provided under established enterprise licences (e.g. ChatGPT Enterprise, Microsoft Copilot) follow a minimal expedited process. This is how we balance speed of adoption against control: urgency compresses the timeline, but never removes the mandatory review gates.
- **Non-negotiable review gates.** Every tool — regardless of urgency — undergoes four parallel assessments before approval: AI Act risk classification by the Chief AI Officer (prohibited practices are rejected outright; high-risk triggers a full Chapter III assessment), GDPR/data-protection review incl. DPIA and cross-border transfer analysis, ICT technical and security assessment (compatibility, provider security posture, integration and access management), and legal/contract review (DPA, sub-processors, IP, liability, data location). Procurement compliance is embedded in the same workflow (licensing terms, costs and payment method are captured in the request and the central Inventory).
- **Controlled adoption, not open-ended.** Approval can be conditional (limited scope, additional training, data-input restrictions); only tools listed in the central Inventory of Approved AI Tools may be used; new integrations (including MCP servers connected to AI assistants) require the same approval process; and a 3-month evaluated trial with monthly check-ins ensures rapid feedback before company-wide rollout or discontinuation.

`[OPTIONAL — TO CONFIRM: if we want to speak specifically to AI-based *defensive/security* technologies (e.g. AI-powered detection tooling in our SOC), add a sentence from the CISO side, as security tooling procurement may run through the ICT security function rather than the AI tool process alone.]`

### Re: sharing the Finshape AI Policy with the Client / FAB team

Yes — we can share the signed, valid version of the Finshape AI Policy (v1.0, June 2026) with the client team as evidence, on the condition that it is shared **under the confidentiality/NDA terms of the existing client relationship** (it is an internal company directive). `[TO CONFIRM — Josef as policy owner, ideally with a quick nod from the Legal Lead. Alternative if full sharing is not desired: provide a compliance summary/attestation letter extracting the relevant sections instead of the full document.]`

Best regards,
Josef

---

## Internal note — where each claim comes from (for quick verification)

| Claim in the draft | AI Policy section |
|---|---|
| Prompt injection, AI phishing, approved tools only, SSO/MFA, managed devices, logging 6–12 months | §4.4.1–4.4.9 |
| AI leakage = ICT incident; DORA 24 h / 72 h / 1 month; DORA Coordinator; sub-outsourcing register | §1.6.7, §5.2, §6.2.8 |
| AI CoE / Chief AI Officer ownership; annual or event-driven policy review | §1.6.5, §7.1 |
| Roles: Deployer / Provider Art. 3(3) / Downstream Provider Art. 3(68) / CRA manufacturer / DORA ICT TPP | §1.2 |
| Financial Intelligence & Agentic DBOS = limited risk, Art. 50 transparency, re-assessment trigger | §1.3 |
| Approval process with AI Act / GDPR / security / legal assessments; Inventory | §2.1–2.6 |
| High-risk extras: provider docs, human oversight, monitoring, Art. 26(6) logs, FRIA | §2.3.5, §3.5 |
| Incident timelines: AI Act Art. 73 (15 d / 2 d), GDPR Art. 33 (72 h) | §5.2 |
| FRIA support to clients (Art. 27) | §1.3, §1.5 |
| AI literacy: onboarding + annual refresher | §5.1 |
| No training/fine-tuning/self-hosting of models; revision trigger if that changes | §1.2, §4.3.3, §6.2.6 |
| SLAs: 10 business days standard / 5 business days ad hoc; enterprise-tool fast track | §2.1, §2.4 |
| 8-step workflow, 3-month trial, monthly check-ins, conditional approvals | §2.2, §2.5 |
| MCP servers need same approval | §6.2.7 |
| Digital Omnibus tracking | §7.1 |

**Not covered by the policy (hence placeholders):** quantitative updates to enterprise cyber-risk models, board reporting metrics and risk appetite statements (Q11); specific remediation dates for remaining AI Act gap items (Q12); procurement path for AI-based *defensive/SOC* tooling specifically (Q13); final decision + legal sign-off on sharing the policy externally.
