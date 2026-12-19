# Misanthropic A2

Based on Apache 2.0

**Custom draft version 0.2** · Same foundations. Different permissions.

**[Read the complete example](EXAMPLE.txt)** · [Original text](comparison/original.txt) · [Exact diff](comparison/changes.diff)

This source-available draft differs from the original Apache 2.0 license. It is designed for projects that can authorize contributor patent rights and manage notices. It is not open source. Its exclusions conflict with the [Open Source Definition, §5](https://opensource.org/osd). It grants no rights in an existing project merely by appearing here.

**Who and what are excluded?** Anthropic, PBC, the entities it controls and all their current employees receive no permission, even for private work. For everyone else the limit concerns knowingly giving covered material to any Claude model or having it handle that material through any provider. This includes knowingly training or evaluating Claude on that material. A subscription alone changes nothing. See the [test and tool examples](#what-counts-in-practice) below.

## What changed and why

The comparison starts with the complete [Apache License 2.0, January 2004](https://www.apache.org/licenses/LICENSE-2.0.txt), including its appendix. The [Apache Software Foundation FAQ](https://www.apache.org/foundation/license-faq.html#mod-license) permits modification and restricts references to the original in modified terms. No affiliation or endorsement is implied.

- **Header and appendix.** A new name, local identifier and statement of difference replace the original heading and address. The application notice identifies the covered release and directs people to the enclosed terms. An upstream URL would send them to different rights.
- **Section 1.** The definition includes new §10. Each recipient stands alone, so related companies no longer automatically share the recipient identity or §3 litigation trigger. The broad group definition of Legal Entity remains on the contributor side. Verify authority across that group. Its ownership tests do not define excluded subsidiaries.
- **Sections 2–3.** Scope limits both perpetual grants from the start, including sublicensing and having products made. The original irrevocability language stays, subject to the existing patent termination rule. Check the effect of changes in employment or control with counsel.
- **Section 4.** Redistribution and different terms for modifications or a larger work cannot enlarge rights in the Work. Conditions (a)–(d) remain intact.
- **Sections 5–9** retain submission rules, trademark limits and customary origin and notice uses, warranty and liability terms, and the distributor's responsibilities when offering support or other protection.
- **Section 10.** The definition follows protected portions into derivative and larger works. Paragraph (a) checks status at each act. Paragraphs (b) and (c) distinguish knowing model use from incidental loads. Paragraph (d) preserves unrelated permissions and limits onward grants. Paragraph (e) narrowly reserves mining rights and preserves independent rights. Paragraph (f) applies the limits to outsourced manufacturing and preserves patent termination.

## Applying Misanthropic A2

1. Attach the appendix notice to the Work. Fill in the year, holder, release, files and exclusions. Ship the complete terms. Use `LicenseRef-Misanthropic-A2-Draft-0.2` only with the matching text in licensing records. Never label the result `Apache-2.0`.
2. Document the licensor and each incorporated contribution. Section 5 applies these terms to intentional submissions unless expressly stated otherwise. Review written opt-outs, separate agreements, employer rights and patent authority before accepting patches.
3. Check §3 claim by claim. It covers only licensable claims necessarily infringed by the contribution alone or combined with the Work it was submitted to. Filing qualifying patent litigation against any entity, even a cross-claim or counterclaim, ends the litigant's patent licenses for that Work upon filing. Copyright does not end on that ground. Other patents and exhaustion need separate analysis.
4. On redistribution, give recipients the license and mark changed files prominently. Retain relevant copyright, patent, trademark and attribution notices in derivative source. For distributed derivatives of a Work with NOTICE, reproduce relevant credits legibly in NOTICE, accompanying source or documentation, or the usual attribution display as §4(d) allows. NOTICE cannot change the terms. Section 9 puts extra warranty or support commitments on the offering distributor, including defense and indemnity obligations.

## What counts in practice

These are intended outcomes under this grant, assuming its other conditions are met. The person or entity relying on permission is responsible for operations they knowingly cause or authorize. A model cannot accept terms for them.

| Situation | Intended result |
| --- | --- |
| A current employee of Anthropic, PBC or a controlled subsidiary works at home. | No grant, even privately. On departure, eligibility can return prospectively. Control changes work the same way. A second employer remains separate. |
| A contractor acts as an excluded party's agent. | No grant for that assignment. Ordinary suppliers and customers remain eligible in their own right. |
| A subscriber uses Claude on an isolated part of the same app. | Allowed if the covered component stays out of that operation. No loss of rights across the project or employer. |
| A reviewer knowingly lets a Claude-backed IDE index a covered file, rewrite a function or read protected lines in a log. | Outside the grant, including via resellers, renamed endpoints and zero-retention services. Hidden routing alone does not establish knowledge. Reassess retries once informed. |
| Claude directs a benchmark of the component or calls it as a tool. | Outside when knowingly authorized, even if only an exit code returns. Clicking approval does not change who directed it. |
| An app test merely loads the unchanged dependency. | Allowed even if Claude starts the suite, provided it does not target the dependency or process its contents. Independently run tests and bare scores are also fine. Check logs and fixtures separately. |
| Someone passes on a compliant bundle or forks an older release. | No general recipient-screening duty. A recipient gets no broader rights through the bundle. Earlier grants continue on their own terms. |

## Before adopting

- Map ownership, employment agreements, contributions and third-party components by release and path. Obtain all necessary permissions. Keep other licenses and notices, and check copyleft compatibility. A maintainer role alone proves no authority. An unrestricted parallel grant can defeat the intended limit.
- Test the actual archive, binary, editor context, review bots and CI logs. Verify package metadata and automated detection manually. Check [GitHub's terms, section D](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and other hosts for separate rights, including viewing and forking. Public files can be copied.
- Ask local counsel which acts require permission. Passive reading, transient execution and remote calls can be especially difficult to reach or prove. Consider separately accepted terms where appropriate. Review [US copyright law, §§106, 107 and 117](https://www.copyright.gov/title17/92chap1.html) on exclusive rights, fair use and certain copies by owners of program copies, and the [EU Software Directive, Arts 4–6 and 8](https://eur-lex.europa.eu/eli/dir/2009/24/oj/eng) on lawful use, testing, backup and interoperability.
- Check whether a targeted mining reservation works locally and whether machine-readable notices are needed at each distribution point. A license file alone may be insufficient. Preserve applicable research exceptions. See [EU Directive 2019/790, Arts 3, 4 and 7](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0790).
- Weigh the burden on volunteers and downstream teams. They may avoid the dependency entirely. Choose independently and seek competition advice before any coordinated action. This example offers no guarantee of enforceability.

**Reusing the form.** To the extent we control the new wording, you may use, copy, modify and distribute it for any purpose, with or without charge. This permission concerns the form itself. Give substantive revisions a distinct name and identifier and observe the original publisher's rules.
