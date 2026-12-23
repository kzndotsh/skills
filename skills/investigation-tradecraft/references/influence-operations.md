# Influence operations, bots and coordinated networks

How researchers tell automated and coordinated accounts from real users, attribute an operation without overclaiming, and judge how far it actually spread. The indicators and scales come mostly from the Atlantic Council's Digital Forensic Research Lab (DFRLab), and were written for Twitter-era platforms. The habits behind them carry over; the numeric thresholds need recalibrating for each platform and period.

## Contents
- Terms
- Automated accounts
- Botnets and coordination
- Attributing an operation
- Reach and impact
- Sources

## Terms

- **Disinformation**: false or misleading information spread with the intention to deceive. Intent is a judgment, so it carries a likelihood and the evidence for it like any other (see Principles in `SKILL.md`). Without evidence of coordination or intent, the same falsehood is misinformation.
- **Disinformation campaign**: disinformation showing both coordination and a discrete objective. The objective always exists but isn't always discernible.
- **Bot**: an account run by software rather than a person. Automation can be switched on and off, so an account can behave like a bot at one time and like a person at another.
- **Troll**: a person who deliberately provokes or derails. Trolls and bots are different kinds of account, though trolls sometimes use bots to amplify themselves.
- **Botnet**: bots run by the same person or group. Most are commercial, amplifying whoever pays. Political botnets exist only to push one party, candidate or cause.

## Automated accounts

No single indicator settles it; the combination does. DFRLab's "Three A's" are the strongest:

- **Activity.** Posts divided by days since creation. DFRLab treated 72 posts a day (one every ten minutes for twelve hours) as suspicious and over 144 as highly suspicious; the Oxford Internet Institute used 50. Those figures were set for Twitter in 2017–2018.
- **Anonymity.** No personal detail: a generic avatar, an anonymous handle, a bio that is only a slogan.
- **Amplification.** A timeline of reposts and verbatim headline shares, with few or no original posts. Reading the last 200 or so posts is a workable sample by eye.

Other indicators:

- **Low activity, high results.** A near-dormant account whose one post gets thousands of shares points to a network amplifying it.
- **Common content.** Several accounts posting the same items, sometimes in the same order.
- **Missing or stolen avatars.** Rows of default silhouettes in a share list. A reverse search finding the same photo on other accounts, within the image limits in `SKILL.md`.
- **Mismatches.** A scrambled alphanumeric handle; a handle, display name and photo that don't agree on who the person is.
- **Many languages.** An account sharing content in eight languages is more likely rented out than polyglot.
- **Commercial content.** Mostly advertising, with occasional political posts, suggests a commercial botnet for hire.
- **Automation tooling.** A timeline full of one scheduling service's link shortener.
- **Matching shares and likes.** Near-identical share and like counts from the same accounts in the same order.

Things to keep in mind:

- **Indicators describe behaviour at a time, not what an account is.** "Behaved like a bot until mid-November" can be true when "is a bot" isn't.
- **Authored content points the other way.** Original posts and genuine replies make full automation unlikely, though partly automated accounts exist.
- **Calling a real person's account a bot or a troll is a claim about them.** DFRLab's rule is that an account isn't one until carefully proven.

## Botnets and coordination

As detection improved, individual bots got harder to spot, but group behaviour still shows. DFRLab's six botnet indicators:

1. **The same pattern of speech**, such as every account using the headline as the post text, or the same hashtag pair plus a dozen tagged users.
2. **Identical posts.**
3. **Handle patterns**, such as an eight-digit suffix or 15-character alphanumeric handles.
4. **Creation dates** clustered on one day or week.
5. **Identical activity**, such as many unconnected accounts following the same unrelated users in the same order.
6. **A shared location**, often the constituency a political botnet is trying to trend in.

DFRLab's threshold is at least three of these before calling a group a botnet. Group behaviour can expose accounts too new to show individual signs.

- **Coordination is not inauthenticity.** Campaigns, activists and fan groups coordinate openly. The question is whether the accounts misrepresent who is behind them, not whether they act together.
- **Whether it's a network and who runs it are separate questions.** Commercial botnets amplify whatever they're paid to. DFRLab found Russian-run commercial botnets boosting a Mexican party alongside a Japanese tourism mascot. Cyrillic handles, or a seller's nationality, don't make an operation state-run.
- **Large pools produce chance matches.** In a hashtag with tens of thousands of accounts, some will share creation dates or naming habits by accident (see base rates in `references/analytic-techniques.md`).

## Attributing an operation

The DFRLab and Jigsaw codebook separates two levels of attribution to a state:

1. **A declaration by a platform or government**, which can draw on data the public can't see. It can't be checked from outside, so its weight rests on the declarer's record and what it discloses.
2. **Attribution to a proxy**, from a credible third-party assessment or a researcher's evaluation of open-source evidence. Confidence rises with how directly the campaign ties to specific, named actors. In many cases no attribution can be made.

The layers of attribution in `references/identity-attribution.md` apply: the assets, the operation, the operator and the sponsor are separate claims. A narrative that suits a state is not evidence that the state directed it.

For grading an attribution someone else published, see the attribution checklist in `references/confidence-and-sourcing.md`.

The codebook's coders worked in pairs and tracked their agreement. They dropped variables they couldn't apply consistently. Agreement was highest on observable facts such as platforms (96%) and lowest on methods and rhetoric, the categories that needed the most judgment. Judgments about technique and intent are where an independent second reader is most worth having.

## Reach and impact

- **Engagement is reach, not impact.** Totals from one platform miss the others. Totals across platforms mix languages and audiences. Fake amplification inflates both.
- **Success can't be judged without the objective.** In 2016 the Internet Research Agency organised two opposing rallies in Houston. Analysts, Ben Nimmo among them, first read it as a success. Turnout was under a dozen on one side and about sixty on the other, and nobody was hurt. Without knowing what the operators wanted, nobody could say whether it worked.
- **The Breakout Scale** (Nimmo, 2020) rates an operation by how far it travelled, using data that can be observed and replicated from the moment it was posted:

| Category | Spread |
| --- | --- |
| 1 | One community on one platform |
| 2 | Either several communities on one platform, or one community across several platforms |
| 3 | Several communities across several platforms |
| 4 | Picked up by mainstream media |
| 5 | Amplified by a celebrity or high-profile figure |
| 6 | Triggers a policy response or other concrete action, or includes a call for violence |

  The work is finding the **insertion point**, where the operator planted the content, and each **breakout moment**, where real users carried it into a new community, platform or medium. Operations are usually found mid-flight, so the earliest assets and the true start are often unknown.
- **Exposure can be the breakout.** Mainstream reporting is itself a category-4 event, and an exposé can hand a stalled operation the audience it never reached. Before publishing, it is worth weighing whether naming it amplifies it, and quoting as little of its content as the finding needs.
- **Platform data access changes.** CrowdTangle's shutdown and API restrictions stopped DFRLab repeating its 2020 impact measure in 2024. Recording which data source was used, and its coverage, keeps a reach figure interpretable.

## Sources

- DFRLab, "#BotSpot: Twelve Ways to Spot a Bot" (2017): <https://dfrlab.org/2017/08/28/botspot-twelve-ways-to-spot-a-bot/>
- DFRLab, "#TrollTracker: Bots, Botnets, and Trolls" (2018): <https://dfrlab.org/2018/10/09/trolltracker-bots-botnets-and-trolls/>
- Brooking, Kann & Rizzuto (DFRLab) with Jigsaw, *Dichotomies of Disinformation* codebook: <https://github.com/DFRLab/Dichotomies-of-Disinformation>
- Nimmo, "The Breakout Scale" (Brookings, 2020): <https://www.brookings.edu/wp-content/uploads/2020/09/Nimmo_influence_operations_PDF.pdf> (executive summary and first sections read; later case studies not read)
- DFRLab, FIAT 2024 methodology: <https://dfrlab.org/2024/10/23/dfrlab-launches-fiat-2024/>
- "Coordination is not inauthenticity" and the chance-match point are general practice, not from the DFRLab texts.
