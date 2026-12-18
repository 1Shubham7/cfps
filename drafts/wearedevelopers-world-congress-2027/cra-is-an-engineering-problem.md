---
title: "The CRA Is an Engineering Problem, and Most Engineers Have Not Heard of It"
outcome: draft
conferences: [WeAreDevelopers World Congress 2027 Europe]
format: Session (30 min, incl. Q&A)
field: compliance
speaker: I
---

Draft, not submitted. Written for the WeAreDevelopers World Congress 2027 Europe form (description 200 to 2,000 characters). First-person angle: what I saw doing CRA compliance for my own company and building compliance services for others. Different from "The Clock Is Already Running", which is about what the CRA requires; this one is about engineers not knowing it is their job.

## Description

I have spent the last year working on Cyber Resilience Act compliance, first for my own company and then building compliance services for other companies that ship software into the EU. In every one of them, I started by asking the engineers what they knew about the CRA. Most had never heard of it. The rest had heard the name and assumed it was something for the legal team.

That assumption is the problem. The CRA is written by lawyers, but almost everything it asks for has to be built by engineers. Somebody has to produce an SBOM for every release. Somebody has to know which shipped versions contain a vulnerable dependency, and get a fix out without waiting for the next feature release. Somebody has to make the product secure by default. And since September 2026, somebody has to be able to report an actively exploited vulnerability within 24 hours. None of that is a document a lawyer can write. All of it is pipeline, release and on-call work.

In this talk I will translate the CRA into engineering terms, using what I saw in real teams:

- What the regulation asks for, as a list of things your build and release process must produce.
- Why "we are not in scope" and "it is open source, so upstream handles it" are usually wrong.
- Where teams go wrong once they start: the SBOM made once for an audit, the vulnerability process that exists only on paper, the support period nobody planned for.
- What we changed in a real Kubernetes release pipeline to fix these, with open source tools.

You do not need any legal background. You will leave knowing whether the CRA applies to what you build, which parts of it are your job, and what to start on first, before someone from legal walks over and asks you for it.

## Benefits to the ecosystem

Most of what is written about the CRA is written for lawyers and compliance officers. The people who have to produce the SBOMs, ship the security updates and answer the 24 hour reporting clock are engineers, and in every team I worked with they were the last to hear about it. That gap is where companies lose time: legal believes engineering is on it, and engineering does not know there is anything to be on.

This talk closes that gap from the engineering side. It turns the regulation into a list of things a build and release process has to produce, shows the mistakes real teams made on the way, and shows the fixes with open source tools, so an engineer can go back and check their own pipeline the next day.

## Form fields (WeAreDevelopers World Congress 2027 Europe)

- Category: Security, Privacy & Compliance
- Session format: Session (30 min, incl. Q&A)
- Tags: Compliance, Security, Open Source
- Audience level: Intermediate
- Target audience: Developers, platform, DevOps and release engineers, and engineering leads at companies that ship software or connected products to the EU. No legal background needed.

### Key learnings

- Why the CRA is engineering work: almost everything it asks for comes out of the build, release and on-call process, not out of a legal document
- How to tell whether the CRA applies to what you build, and why "we are not in scope" and "upstream handles it" are usually wrong
- The mistakes real teams made: the SBOM made once for an audit, the vulnerability process that exists only on paper, the support period nobody planned for
- What to change in a release pipeline first, shown on a real Kubernetes setup with open source tools

## To verify before the talk

- CRA dates and numbers were written from memory: reporting obligations from 11 September 2026, 24 hour early warning for actively exploited vulnerabilities, full application 11 December 2027.
- "the last year" and "I started by asking the engineers what they knew" are a wording of my experience; adjust if the timeline differs.
