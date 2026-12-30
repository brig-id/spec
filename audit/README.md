# Funding the audit — brig·id

> How a third-party security audit is to be paid for, and the rules of the requests.
> What an auditor is asked to check is in [`audit-checklist.md`](../audit-checklist.md).
> Statuses are explained in the [README](../README.md).

---

## 1. The plan

**Status:** open for NLnet, decided for the rest. Nothing is sent yet.

brig·id has had internal reviews only. An audit of an identity provider costs tens of
thousands of euros, and the project has no revenue.

1. **NLnet: open.** Read on 2026-12-30: the NGI Zero Commons Fund is closed (its last call
   closed on 2026-06-01). NLnet's open calls are Restack and CodeSupply, with a deadline on
   **2027-01-03, 12:00 CET**, then one every two months while the budget lasts (expected to
   be allocated in the first half of 2027).
   - **Restack** is the fund that fits: "full stack security", "alternatives to closed online
     technologies". EUR 5,000 to 50,000 for a first proposal, paid by milestone once each is
     delivered, never for work done before the grant; results under a recognised free
     licence.
   - Its support services for funded projects include a security audit and an accessibility
     audit; which services apply "can differ from programme to programme".
   - **Whether brig·id asks is not decided**, because of NLnet's rules on generative AI
     (§2): they forbid, in a funded project, the way brig·id is written today.
2. **OSTIF, second.** It scopes an audit with the project, selects the auditors, manages the
   engagement and publishes the report; it helps find sponsors. It gives USD 30,000 to
   200,000 as the range of a first audit. A pre-1.0 project with one deployment is a weak
   candidate for a sponsored audit; the first contact is still worth making for the
   preparation it brings.
   - Draft: [`applications/ostif.md`](applications/ostif.md).
3. **A public call for audit**, after v1 and after the funded paths have answered.

## 2. Rules for the requests

- **NLnet's policy on generative AI** (version 2.0, 2026-10-20,
  <https://nlnet.nl/foundation/policies/generativeAI/2.0/>) decides what a request to
  NLnet may be:
  - **The proposal is written by a person, without generative AI**: not for finding the
    ideas, not for restructuring, shortening or translating. A proposal that breaks the rule
    may be rejected. No draft of it is kept here.
  - **Code, design and documentation paid by the grant are written by a person.**
    Generative AI may read (review the code, point at a flaw, suggest a missing test); the
    person writes the change. This covers anyone working on the project.
  - **An existing codebase written with generative AI stays eligible, and says so**: in the
    form, and as a short description in the README files and on the website. Most of
    brig·id's code, tests and documentation were written with an AI coding assistant under
    its author's direction, and most of those commits carry a `Co-Authored-By` line.
- **The other requests are sent by the project's author, in their own words.** The OSTIF
  draft here was produced with an AI model: it is working material to rewrite.
- **The licence stays free.** NLnet and OSTIF fund free software only
  ([`editions.md`](../editions.md) §7).
- **Nothing is promised that is not built.** Each request separates what exists, what is
  decided and what is planned.

## 3. Scope and readiness

Scope: the cryptography library (encryption at rest, key derivation, hybrid primitives), the
core (passkey ceremonies, sessions, the sign-in of applications, the encrypted store,
end-to-end encryption), and the shipped servers.

An audit is requested at step 3 of v1 ([`editions.md`](../editions.md) §1): features frozen,
and these documents re-read against the code.

## References

- NLnet: <https://nlnet.nl/restack/>, <https://nlnet.nl/restack/eligibility/>,
  <https://nlnet.nl/restack/faq/>, <https://nlnet.nl/propose/>,
  <https://nlnet.nl/NGI0/services/>,
  <https://nlnet.nl/foundation/policies/generativeAI/faq/>
- OSTIF: <https://ostif.org/get-an-audit/>
