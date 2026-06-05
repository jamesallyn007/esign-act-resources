# ESIGN Act Resources

A free, plain-English reference to the U.S. **Electronic Signatures in Global and National Commerce Act (ESIGN Act)** and related electronic signature law. Maintained by **[eSign Services](https://esignservices.app)**.

> Need to send a legally binding electronic signature? Try [eSign Services](https://esignservices.app) — no subscription, pay-per-use.

---

## What is the ESIGN Act?

The **ESIGN Act** (15 U.S.C. §§ 7001–7031), signed into law in 2000, gives electronic signatures and electronic records the same legal weight as handwritten signatures and paper documents across the United States.

In plain English: **if you sign a contract online, it's just as binding as signing it on paper** — provided certain conditions are met.

---

## The 4 ESIGN Act Requirements

For an electronic signature to be legally enforceable under the ESIGN Act, all four of these must be true:

### 1. Intent to Sign
The signer must clearly intend to sign the document. Typing your name into a signature box, drawing a signature, or clicking "I agree" all qualify.

### 2. Consent to Do Business Electronically
The signer must consent to conducting the transaction electronically. For consumer transactions, this consent must be **affirmative** and the signer must be told:
- They have the right to receive a paper copy
- They can withdraw consent
- What hardware/software they need to access electronic records

See [eSign Services' ESIGN consent disclosure](https://esignservices.app/esign-consent) for a working example.

### 3. Association of Signature with Record
The signature must be **logically associated** with the record being signed. This means the system must link the signature to the specific document (typically via cryptographic hash, audit trail, or both).

### 4. Record Retention
Both parties must be able to **retain and reproduce** the electronic record for later reference. Practically: signed PDFs must be downloadable and storable.

---

## ESIGN vs UETA

| | ESIGN Act | UETA |
|---|---|---|
| **Jurisdiction** | Federal (all 50 states) | State law (adopted by 49 states + DC; New York has its own equivalent) |
| **Year** | 2000 | 1999 |
| **Scope** | Interstate & foreign commerce | Intrastate transactions |
| **Preemption** | Preempts state law unless state adopts UETA | Defers to ESIGN where conflicting |

**Bottom line**: ESIGN + UETA together mean electronic signatures are legally binding in **every U.S. state**.

---

## What Documents *Can't* Be Signed Electronically?

ESIGN explicitly excludes:

- ❌ Wills, codicils, and testamentary trusts
- ❌ Documents relating to adoption, divorce, or family law
- ❌ Court orders, notices, and official court documents
- ❌ Notices of cancellation/termination of utility services
- ❌ Notices of default, foreclosure, eviction, or repossession of a primary residence
- ❌ Notices of cancellation of health/life insurance
- ❌ Product recall notices affecting health or safety
- ❌ Documents required to accompany hazardous materials in transport

For everything else — contracts, NDAs, employment agreements, leases, vendor agreements, consent forms, releases — electronic signatures are valid.

---

## What Makes an ESIGN-Compliant Signature?

A compliant electronic signature platform must capture and preserve:

- **Signer identity** — email, name, IP address
- **Intent** — explicit action to sign (click, draw, type)
- **Consent** — record of ESIGN consent disclosure acceptance
- **Audit trail** — timestamp, user agent, IP for every event (open, view, sign)
- **Document integrity** — cryptographic hash proving the document hasn't changed
- **Tamper-evident certificate** — appended to the final PDF, summarizing the audit trail

[eSign Services](https://esignservices.app) generates all of the above automatically with every signed document.

---

## Additional Resources

### Official Sources
- [ESIGN Act — Full Text (15 U.S.C. § 7001)](https://www.govinfo.gov/content/pkg/USCODE-2011-title15/html/USCODE-2011-title15-chap96.htm)
- [UETA — Uniform Law Commission](https://www.uniformlaws.org/committees/community-home?CommunityKey=2c04b76c-2b7d-4399-977e-d5876ba7e034)
- [FTC ESIGN Act overview](https://www.ftc.gov/legal-library/browse/statutes/electronic-signatures-global-national-commerce-act)

### International
- **EU**: [eIDAS Regulation](https://digital-strategy.ec.europa.eu/en/policies/eidas-regulation) (Simple, Advanced, Qualified Electronic Signatures)
- **UK**: Electronic Communications Act 2000
- **Canada**: PIPEDA Part 2

### Get Started Signing Documents
- 📄 Sign a PDF now: https://esignservices.app
- 📚 How it works: https://esignservices.app#how-it-works
- 💰 Pricing (no subscription): https://esignservices.app#pricing

---

## About This Repository

This is a **reference repository** maintained by [eSign Services](https://esignservices.app), a no-subscription electronic signature platform. We publish these resources to help individuals and small businesses understand their rights and obligations when signing documents electronically.

**Not legal advice.** This content is for informational purposes only. For specific legal questions about your situation, consult a licensed attorney.

---

## Contributing

Found an error or want to add a resource? Open an issue or pull request.

---

© eSign Services. Released under the MIT License — see [LICENSE](./LICENSE).

🌐 **[esignservices.app](https://esignservices.app)** · ✉️ support@esignservices.app

### 📚 Further Reading & Legal Context
*   **[ESIGN Act vs. UETA: What Is the Difference in Document Legality?](https://esignservices.app/blog/esign-act-vs-ueta-difference)** — A structural breakdown of the federal and state-level legal frameworks governing electronic transactions, compliance protocols, and audit trail requirements.
*   **[How to Sign a PDF Without DocuSign](https://esignservices.app/blog/how-to-sign-pdf-without-docusign)** — An operational guide to executing legally binding contracts using zero-subscription, pay-per-document infrastructure.
