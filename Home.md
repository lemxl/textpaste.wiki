## Slide 1 — Overview & Purpose

Script (30–40 sec):

“I want to spend a few minutes walking through DEEG and why we’re seeing it more and more as the standard solution for outbound API integrations.

At a high level, DEEG is the bank’s standard edge gateway for secure, system-to-system data exchange over APIs.

Starting in early 2023, GIS issued guidance around APIs hosted on AppProxy, mainly because AppProxy often runs in pass-through mode and in some cases relies on basic auth. That pattern doesn’t meet current GIS requirements, which is why we started seeing P2 findings.

As a result, DEEG is now the recommended solution for external outbound API integration.”

Pause. Don’t explain more here.

## Slide 2 — Outbound Integration Pattern

Script (20–30 sec):

“This diagram shows the standard outbound integration pattern using DEEG.

Internal applications don’t call vendor APIs directly. All outbound traffic goes through DEEG in the DMZ.

DEEG is the control point. It enforces authentication, routing, and audit, and only then forwards traffic to the external API.

This is the core model the bank is standardizing on.”

Stop. Let people look at it.

## Slide 3 — DEEG vs AppProxy vs Firewall

Script (30–45 sec):

“This slide usually answers most of the ‘why not just AppProxy’ questions.

Firewall whitelisting is just basic connectivity. It answers whether packets can flow, nothing more.

AppProxy controls access to applications, either for users or services, but it’s not designed for governed data exchange.

DEEG is API-aware. It’s built around service identity, OAuth2, routing, and audit. That’s why it’s the preferred pattern for system-to-system integrations.”

If someone nods, move on. If they look confused, repeat the last sentence only.

## Slide 4 — Impact to Existing Integrations

Script (45–60 sec):

“So what does this actually mean for existing integrations?

GIS has confirmed closure of the AppProxy security findings, and the strategic direction is to continue using DEEG as the default for outbound APIs.

There are still edge cases where DEEG doesn’t support a use case, and in those cases AppProxy may still be allowed.

But AppProxy remains pass-through and doesn’t support HSM integration, so the ownership and compliance responsibility stays with the application team.

The key takeaway is: new outbound API integrations should default to DEEG.”

This slide reassures people. Keep your tone calm.

## Slide 5 — Connectivity Demo

Script (30–45 sec):

“This is a very simple connectivity demo.

The script performs an OAuth2 client-credentials flow against DEEG to obtain an access token.

If this call returns a 200 and a token, it confirms firewall access, DEEG routing, authentication, and IAM integration are all working.

The code itself isn’t the point — the successful response is.”

Do not read code. Ever.

## Slide 6 — References and Documentation

Script (15–20 sec):

“These are the main references if you want to dig deeper.

The onboarding guide is the best place to start, and the Azure AD token example is useful if you’re testing connectivity locally.

Happy to share these links after the session.”