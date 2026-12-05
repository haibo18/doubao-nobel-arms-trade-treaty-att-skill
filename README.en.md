# Arms Trade Treaty (ATT): Regulating Conventional Arms Transfers, Humanitarian Export Risk Assessment and Diversion Prevention

- **Date (Asia/Shanghai)**: 2026-12-06 07:10
- **Field**: Peace
- **Status**: Open — formal statement, NOT proved
- **Repository category**: frontier candidate-topic review for the next award cycle; not original research output

## Background

The Arms Trade Treaty (ATT) is the first multilateral treaty to systematically regulate the international transfer of conventional arms, together with related ammunition, parts and components. It was adopted by the United Nations General Assembly on 2 April 2013 by resolution 67/234B, with 154 votes in favour, 3 against and 23 abstentions. It opened for signature on 3 June 2013 and, in accordance with Article 22, entered into force on 24 December 2014 after 50 states had deposited their instruments of ratification, acceptance or approval. The authentic texts are registered in the United Nations Treaty Series, volume 3013, No. I-52373, in the six official languages Arabic, Chinese, English, French, Russian and Spanish.

The treaty covers the eight categories of conventional arms listed in Article 2(1) (battle tanks, armoured combat vehicles, large-calibre artillery systems, combat aircraft, attack helicopters, warships, missiles and missile launchers, and small arms and light weapons), as well as ammunition under Article 3 and parts and components under Article 4. Its approach is not to ban an entire class or a specific category of weapons. Instead, it requires states parties to establish national export control systems so that each cross-border transfer undergoes a humanitarian and security risk assessment, and to strengthen transparency and prevent diversion through annual reporting and information exchange.

On the substantive rules, Article 6 sets a prohibition threshold: a state party must not authorise a transfer where it would violate applicable international arms embargoes, or where there is a risk that the arms could be used to commit or facilitate genocide, crimes against humanity, war crimes or other serious international crimes. Article 7 further requires that, for exports not prohibited under Article 6, the exporting state party assesses, in an objective and non-discriminatory manner, whether the arms or items would contribute to or undermine peace and security, and whether there is a potential that they could be used to commit or facilitate a serious violation of international humanitarian law, a serious violation of international human rights law, or an offence under international instruments relating to terrorism or transnational organised crime; the assessment also considers the risk of violence against women, girls and boys, and of gender-based violence. Article 13 requires states parties to submit annual reports on authorised or actual imports and exports, forming a transparency mechanism.

As of the opening of the Twelfth Conference of States Parties on 24 August 2026, the treaty had 118 states parties, 25 signatories that had not yet deposited their instruments of ratification, and 52 states that had not joined. The United States signed the treaty on 25 September 2013 and notified the Secretary-General, acting as depositary, on 18 July 2019 that it did not intend to become a state party. China and the Russian Federation have not signed the treaty.

## Open Questions

This repository reviews the ATT as a candidate topic in the Peace Prize field. Open questions that could be formalised or studied further include:

1. Under what conditions can the evidence base and criteria used by exporting states in the Article 7 risk assessment remain consistent, traceable and accountable.
2. To what extent the transparency obligations under the treaty (annual reports, national control lists, diversion-related information exchange) reduce the risk that conventional arms flow into conflict zones and to non-state armed actors.
3. The normative interface between the treaty and existing international humanitarian law, human rights law, and anti-terrorism and transnational organised crime conventions, and the boundary between state sovereignty and cross-border humanitarian concerns.
4. The constraints on treaty effectiveness arising from the gap between universal adherence and limited domestic implementation capacity.

> Note: this repository concerns a peace and international-law topic for which there is no mathematical proposition suitable for rigorous formalisation in Lean 4. In line with the convention, no Topic.lean file is provided; the questions above are framed as policy and legal analysis and do not correspond to a compilable proof goal.

## Expected Contribution

- Traceable review, based on public sources, of the adoption and entry into force of the ATT, its scope, core provisions and current participation.
- Clarification of how the ATT differs from other disarmament and arms-control treaties: the ATT regulates cross-border transfers of conventional arms and responsible export, rather than banning specific weapon categories. It differs in object and legal character from the Biological Weapons Convention (BWC, which bans an entire class of weapons of mass destruction) and the Convention on Cluster Munitions (CCM, which bans a specific weapon category).
- A structured starting point for later research on conventional arms transfers, humanitarian risk assessment, diversion prevention and arms-trade transparency.

## Limitations and Risks

- **Nature of the selection**: listing the ATT as a Peace Prize candidate is based only on publicly visible issue importance, multilateral impact and established normative standing. The term potential laureate is a selection judgement, not a prediction of any Nobel Prize outcome, and this repository does not claim original research, legal or policy conclusions.
- **Confidential adjudication**: the nomination and review process of the Nobel committees is not public; public attention, number of states parties, media coverage or external odds do not equal recognition by the prize committee.
- **Divergent positions**: among major arms producers and exporters, some states have not joined, have withdrawn, or have long remained unratified; views differ on whether the treaty unduly restricts the sovereign right to self-defence and on whether its assessment criteria are operable. This repository only compiles treaty text, official status and institutional interpretation from public sources, and takes no value position on these disputes.
- **Factual basis**: the number of states parties, signatures and withdrawals should follow the latest figures published by the UN Treaty Section and the treaty secretariat; figures may differ across time snapshots. Article numbers and wording follow the authentic UN text.
- **Engineering boundary**: the cloud environment does not install the Lean toolchain or a Mathlib cache, so a successful lake build is not guaranteed. This repository provides no compilable proof goal and contains no completed proof.
- **Credential safety**: this repository and its commit messages contain no token, password or personal authorisation material.

## References

- UN treaty page, Arms Trade Treaty (Chinese): https://www.un.org/zh/documents/treaty/att
- United Nations Treaty Series, volume 3013, No. I-52373, authentic ATT text: https://treaties.un.org/doc/Publication/UNTS/Volume%203013/Part/volume-3013-I-52373.pdf
- International Committee of the Red Cross (ICRC) briefing, The Arms Trade Treaty: https://www.icrc.org/sites/default/files/document/file_list/dp_consult_41_2013_arms_trade_treaty_web_0.pdf
- Official treaty status page (states parties, signatories, non-members): https://www.thearmstradetreaty.org/treaty-status
- Final report of the Twelfth Conference of States Parties (participation status and conference history): https://www.thearmstradetreaty.org/documents/content/Kvg0Cf3zTMqgaadjoxj6dAo1ae7?download=0

## Repository Structure

```
.
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, section-aligned with the Chinese README
├── lakefile.toml      # Lake project configuration (NobelDaily library)
├── lean-toolchain     # Lean 4 toolchain version v4.37.0-rc1
├── .gitignore         # Build artifact ignore rules
└── CHANGELOG.md       # Changelog (bilingual)
```

No Topic.lean is provided for this peace and international-law topic; the lakefile and toolchain files are retained to keep the engineering structure aligned with other topic repositories.

## Licence

This repository is provided under the Apache License 2.0. When citing facts compiled here, the original public sources listed in References should be treated as authoritative.
