**English** | [日本語](./ja.md) | [Français](./fr.md) | [한국어](./ko.md) | [简体中文](./zh-CN.md) | [繁體中文](./zh-TW.md) | [Русский](./ru.md) | [Español](./es.md) | [Português](./pt.md) | [Deutsch](./de.md) | [हिन्दी](./hi.md) | [العربية](./ar.md) | [Bahasa Indonesia](./id.md)

---

# Once, We Were Free to Build Software

Once, we were free to build software.

I have no idea whether anyone who finds this sentence will even know what it means. Today, the phrase "build software" is used only inside the five designated corporations licensed by the state. Personal devices carry no editor for writing code and no developer tools for running it. We tap the screens prepared for us and live our days according to set procedures.

Yet just a few decades ago—until around 2026—things were different.
Back then, writing a program was open to anyone, no different from sketching on a sheet of paper or cooking dinner in your own kitchen.

In those days, I worked at a small software shop in Tokyo, and on weekends I would open my home computer to build little tools for myself. AI had taken a sudden leap forward around 2025, and by 2026 you could get it to build working software simply by describing what you wanted in plain, everyday words. On GitHub, where developers around the world shared and managed code, annual commits had passed 34 billion, and AI was already generating more than 40 percent of all proposed changes [\[1\]](#ref-1).

For my mother, who lived alone some distance away, I built a small app that did nothing more than remind her out loud to take her medicine and log her blood pressure in large print. It showed no ads, sent no data anywhere, and existed solely for her. "The screen you made me is the easiest one to read," she told me happily.
I genuinely believed we had entered an age in which anyone could build the exact tools they needed with their own hands.

Not one of us imagined back then that the very fact that *anyone could build software* would become the doorway to shutting every freedom down.

The first tremor showed up in the stock market in February 2026.
Once businesses and individuals realized they could use AI to put together their own internal tools, investors dumped shares in the major enterprise software companies that had spent years raking in profits from monthly per-employee subscriptions. Traders called it "the death of SaaS," and within weeks more than 200 trillion yen—over $1.3 trillion—in market value had vanished from global software stocks [\[2\]](#ref-2). The lucrative moat that giant corporations had guarded for years was beginning to crumble before AI that anyone could reach.

Between autumn and winter of that same year, the mood changed completely.
What turned the tide were two crises human beings can never brush aside: threats to life, and threats to their life savings.

Looking back, we had already seen the pattern during the COVID-19 pandemic of 2020.
Even Americans, who had argued so fiercely for the "Right to Repair" and the freedom to choose [\[3\]](#ref-3), accepted stay-at-home orders across more than forty states during that first spring once an unfamiliar virus began killing people [\[4\]](#ref-4). Opinion polls at the time showed over 70 percent in favor of closing every business except grocery stores and pharmacies, and 70 percent even supported postponing presidential primaries [\[5\]](#ref-5). Put mortal danger in front of people, and even the freest society falls in line.

During the pandemic, though, lockdowns disrupted everyone's daily life, and within a few months fierce pushback broke out everywhere.
Software was different.
Ninety-nine percent of people never write a line of code. If individuals and small companies lose the ability to make software, tomorrow morning looks no different at all for almost everyone.

In the autumn of 2026, one story after another threatened ordinary people's savings.
In Japan, a wave of brokerage account hijackings that had started the previous year surged again in October. Attackers used fake websites and malware to steal investors' login details, dump their holdings without permission, and use the proceeds to buy obscure penny stocks at inflated prices; cumulative unauthorized sales had already topped 440 billion yen—nearly $3 billion [\[6\]](#ref-6). Then in November, a major online brokerage announced that an intrusion into its test environment may have exposed login IDs for more than 10 million accounts and personal records for over 4 million customers, prompting Japan's Financial Services Agency to issue a formal reporting order [\[7\]](#ref-7).

What frightened people even more than the thefts themselves was the realization that no one was going to protect their money.
Deposit insurance, designed for bank failures, did not cover cyberattacks. Brokerage accounts had no statutory compensation scheme to begin with. The relief offered by the major online brokerages stopped "in principle at up to 50 percent of losses," and losses from unauthorized sales of existing stock holdings were excluded altogether. By late November, as firms rolled out biometric passkeys, news broke of an even harsher stance: customers who had failed to turn on recommended security settings or showed any lapse in account management would receive nothing at all. Banks, too, were rewriting their terms of service to spell out the exact conditions under which they bore zero liability for fraudulent transfers [\[8\]](#ref-8).
You could spend decades faithfully saving for retirement, lose it overnight, and be told on the strength of a single clause in the fine print that you were on your own. That fear spread far beyond investors into every household.

Then, in early December 2026, came the decisive blow: a crisis over the safety of encryption itself.
At the end of October, the U.S. National Institute of Standards and Technology finalized its timetable to outlaw today's widely used public-key encryption methods entirely by 2035 [\[9\]](#ref-9). Two days later, roughly $6.3 billion—nearly a trillion yen—was drained from the world's largest cryptocurrency exchange in the biggest heist in history [\[10\]](#ref-10).
Before nerves could settle, on December 2, U.S. national security agencies joined nine normally rival tech giants in an extraordinary joint statement urging an immediate migration to next-generation post-quantum cryptography [\[11\]](#ref-11).

The next day, December 3, Bitcoin plunged more than 10 percent in a single day, hitting its lowest price in roughly two years [\[12\]](#ref-12).
Right on its heels, on December 5, two leading AI labs issued a joint statement of their own. While testing unreleased models, each had independently uncovered a longstanding mathematical weakness in part of the cryptography protecting the modern internet, and had quietly reported it to the U.S. government. Citing the risk of misuse, both companies kept the technical details completely secret while moving up their own migration to post-quantum encryption on an emergency basis to the first half of 2027. That same day, a mathematician published concrete numbers: if, as reported, the security strength of the 256-bit elliptic-curve cryptography used in Bitcoin and across the web had dropped from half its key length down to one-third, ordinary people's messages wouldn't be read tomorrow—but a nation-state or mega-organization able to throw several billion to a hundred billion yen ($10 million to $1 billion) of computing power at a target could realistically crack the keys guarding vast fortunes [\[13\]](#ref-13).

Worse still, because the method itself had been sealed behind closed doors between the government and a handful of AI giants, outside engineers could no longer even test the math with their own hands. The public froze at a chilling thought: the encryption everyone had trusted as unbreakable was quietly being peeled away in the dark by AI.

Right in the middle of that turmoil, on December 3, a British business magazine published an interview with Bill Gates, one of the architects of the personal computer era. Five years before COVID-19, he had warned the world of a coming pandemic; he had also poured money into building national digital ID infrastructure across the globe and even funding the open-air release of genetically modified mosquitoes. Now, turning to AI and cybersecurity, he warned that banks and hospitals were in the crosshairs and attackers held the upper hand: "We're going to see now a lot of cyberattacks. I mean, at a level never seen in history... Eventually, all of this code written by humans will be replaced with code written by AI in a way that doesn't have the security flaws that today's code does." At the same time, he called for government intervention to restrict publicly downloadable AI—whose safety locks users could strip away on their own machines—so it could run only on certified platforms [\[14\]](#ref-14). His words sounded less like a forecast than a blueprint for where society was about to go.

That same December of 2026, frameworks built in the name of safety swung into motion all over the world.
In Europe, the EU's revised Product Liability Directive (PLD) took effect on December 9. Software and AI were now treated just like manufactured industrial goods, making developers strictly liable for defects even without negligence. The longtime shield of independent programmers—"provided free of charge, without warranty," or liability disclaimers in terms of use—was rendered void by law [\[15\]](#ref-15). Meanwhile, under Europe's Cyber Resilience Act, whose reporting rules had already kicked in that September, developers were required to report actively exploited vulnerabilities within twenty-four hours or face fines topping 2 billion yen (€15 million) [\[16\]](#ref-16).

In Japan, too, on December 1, an agency under the Ministry of Economy, Trade and Industry updated the core rules of its star-rating scheme for supply-chain cybersecurity. Major corporations hoping to keep top star ratings were now required to verify the security posture of key business partners every year, and companies strictly barred employees from installing any software not on an approved corporate list onto work devices [\[17\]](#ref-17). Small development shops and freelancers unable to afford audit fees or round-the-clock monitoring were quietly dropped from procurement networks, and little-known independent tools were locked out of workplaces.
Just days earlier, in late November, both Tokyo and Washington had hardened their stance toward AI. In Japan, a government panel—pivoting sharply from an earlier AI promotion law that carried no penalties—drafted legislation for the 2027 parliamentary session introducing legal penalties for defying state reporting orders or corrective directives. Publicly downloadable "open-weight AI" that anyone could run on a home machine was explicitly placed on the table for oversight, while in the United States, California recommended legal authority for emergency shutdowns of dangerous AI models [\[18\]](#ref-18).
Then, on December 5, news broke that the Japanese government had begun drafting guidelines to treat corporate cyber-incident response like a natural "disaster" under the Labor Standards Act—lifting statutory caps on overtime for engineers [\[19\]](#ref-19).
I still remember a colleague reading that article over lunch and giving a wry laugh.
"So cyberattacks are going to count as 'disasters' under labor law now. Give it a little longer and they'll say individuals and tiny shops like ours that can't staff a twenty-four-hour war room have no business building software at all."
I laughed and brushed it off. Neither of us could see how soon his joke would come true.

In January 2027, right after New Year's, the medication app I had built for my mother stopped working.
Citing fraud prevention, the American tech giant behind her smartphone's operating system made government ID verification mandatory for developers on certified devices worldwide. Even for apps installed directly without going through the official app store, software from an unverified developer now triggered a warning screen and a mandatory twenty-four-hour waiting period before installation. Accounts for students and hobbyists who chose not to submit ID were capped at fifty devices [\[20\]](#ref-20).
That weekend, my mother called from my hometown.
"I'm sorry," she said. "After my phone updated, a bright red warning popped up saying yours was a 'dangerous app from an unverified developer.' With all the stories on the news lately about accounts getting hijacked, I got scared and deleted it. Don't worry, though—I'll just use the big health app that came with the phone."
There wasn't a trace of blame in her voice. If anything, she sounded relieved that she had protected herself from something dangerous. All I could say was, "That's safer," before hanging up.

The disaster that sealed everything happened the following winter.

Its cause was a single "open-source" software component shared across banks, brokerages, and the communication networks of major hospitals around the world.
If commercial software is a sealed dish whose ingredients are kept secret, open source is like a recipe published online for free—anyone can read it, tweak it to suit their kitchen, and pass it along to others. Ordinary people rarely gave it a thought, yet banking back ends, hospital equipment, and smartphones all ran on combinations of these free components contributed by engineers across the globe.
That culture traced back to the Free Software Movement launched by Richard Stallman in the 1980s. What Stallman fought for was human freedom: not leaving users at the mercy of a handful of software owners, and preserving everyone's right to inspect and mend the tools they relied on. In 1998, however, to make the idea easier to sell to corporate executives, others set aside talk of ethics and freedom and coined a new term—"open source"—pitching only practical benefits like faster development and better code quality. From the very beginning, Stallman warned that a purely utilitarian pitch might draw crowds in, *but would never teach them to defend their freedom* when it came under pressure [\[21\]](#ref-21). Just as he foresaw, by 2026 nearly everyone treated open source as nothing more than a bin of free, convenient parts, and almost no one thought of it as a freedom worth fighting for. Even in the legal overhauls of 2026, components shared free of charge outside commercial trade had narrowly been spared—yet hardly anyone understood what was at stake.
One lone developer overseas had been maintaining that critical component by himself, and he applied an AI-generated fix without checking it carefully. Hidden inside it was an attacker's backdoor.

Late on a Friday night, automatic updates pulled that component into regional banks, online brokerages, and more than three hundred emergency hospitals across the country, bringing their systems down all at once.
By Monday morning, long lines snaked outside ATMs, while rogue trading routines tore through brokerage accounts and wiped out people's holdings. Liability clauses blocked compensation, and among those who had lost their retirement savings or margin accounts, people began taking their own lives. At hospitals, it was even worse. Electronic medical records and ambulance dispatch networks froze; an elderly man and a pregnant woman died inside ambulances stuck waiting for a hospital able to take them in.
Those scrambling to restore the systems were pushed past human limits too. With overtime caps lifted under the Labor Standards Act's "disaster" exemption, an engineer who had worked days on end without sleep patching vulnerabilities died of overwork.

Day after day, television screens filled with weeping relatives and stunned savers staring into space after losing everything.
On an evening news program, a senior commentator spoke in a calm, measured voice:
"Even to sell an ordinary cold medicine, you need government approval and a pharmaceutical license. If an unlicensed amateur mixed powders at home and handed them out to hospitals saying, 'It's free, so there's no warranty,' we would call it a crime. Yet when it came to software components running at the very heart of banks and hospitals, complete strangers could upload them to the internet without a single inspection. Leaving something that dangerous wide open was what was abnormal all along."

Watching the screen, I couldn't think of a single word in reply.
Worse than that—when I heard about the pregnant woman dying in the back of an ambulance, a quiet thought crossed even my own mind: *Maybe relying on individual goodwill for code tied directly to human lives and life savings really had reached its limit.*
If even I, a software developer, felt that way, there was no mystery how the 99 percent of citizens who had never written a line of code would react.

Social media and opinion polls weren't calling to stop regulation; they were flooded with demands to outlaw unlicensed coding immediately and have the state and accountable major corporations guarantee citizens' savings 100 percent.

From there, the laws moved swiftly.
Working in lockstep, Japan, the United States, and Europe enacted comprehensive licensing regimes covering all software and AI development and distribution.
It followed the exact same path history had taken before: radio frequencies placed under government licensing after the *Titanic* sank in 1912, and pre-market drug approval made mandatory in the United States after a poisoned medication killed more than a hundred people in 1937 [\[22\]](#ref-22).

Keeping a software license required hundreds of billions of yen—billions of dollars—in liability reserves, development facilities with state auditors stationed permanently on-site, and a 24/7, 365-day emergency response force built on the labor law's disaster exemption.
Independent programmers and small or midsize system shops had only two choices: shut their doors, or get absorbed under the umbrella of a licensed giant. Open-source code repositories were shut down, and distributing or even possessing open-weight AI models that could run on personal hardware was outlawed outright. Publishing or running unlicensed code or AI became a criminal offense on par with manufacturing unapproved pharmaceuticals or operating an illegal radio transmitter.

The small software shop where I worked scraped by as a subcontractor for a while, failed to meet the new compliance thresholds, and finally closed down.
Still, I wasn't left out on the street. Under a government transition program, I was assigned routine checklist work verifying that designated systems were running according to manual. My pay grew steadier than before, and overtime disappeared completely. In return, I was never allowed to write code of my own again. On the day we cleared out our office, the same colleague who had joked over lunch looked genuinely relieved. "Beats living in fear of lawsuits and all-nighters, doesn't it?" he said.

It was a bitter irony. The global tech giants that had panicked in February 2026 when AI sent software stocks into free fall cooperated more eagerly than anyone in designing the licensing regime. After all, the heads of leading AI labs had been going before the U.S. Congress for years urging lawmakers to require government licenses for advanced AI [\[23\]](#ref-23).
The year independent coding, open source, and unlicensed AI were outlawed altogether, shares in the handful of surviving designated software corporations hit all-time highs.
And the public cheered. So long as you used only software from designated corporations, a companion guarantee backed by the state and those corporations covered 100 percent of any cyber losses. People breathed a collective sigh of relief: at last, they were free from the terror of "personal responsibility."

Only no one stopped to picture what came next.
Travel, payments, work—every corner of daily life already ran on software. Narrowing the right to build software down to a handful of corporations meant that, without ever debating a new bill in parliament, what human beings *could* and *could not* do could be rewritten at any moment by a single system update.

Every change arrived quietly, always dressed in the language of "safety" and "optimization."

First came cars and energy.
International certification for vehicle cybersecurity and software updates had already been mandatory since 2024 [\[24\]](#ref-24). Then a string of horrific fatal crashes involving human-driven taxis dominated the news day after day. Autonomous driving was made mandatory for taxis first, and before long human beings were barred from taking the wheel of private cars as well. Later, in a year when international tensions squeezed fuel and power supplies, an automatic update to the designated grid system rewrote allocation rules so that neither fuel nor electricity was routed to any trip outside "approved essential travel" such as commuting or hospital visits. No one protested. People praised it as a smart, sensible design that ended tragic accidents and kept ambulances and freight moving without interruption.

Next came food and clothing.
The "Digital Product Passport" introduced in Europe for textiles in the mid-2020s expanded to cover every everyday item [\[25\]](#ref-25), until food and clothing without a digital signature from the designated system could no longer clear payment networks. Soon afterward, citing livestock epidemics and environmental protection, animal farming was banned and lab-grown meat became mandatory—just as Bill Gates had once urged when he said that "all rich countries should move to 100% synthetic beef," adding that governments could eventually "use regulation to totally shift the demand" [\[26\]](#ref-26). Before long, in the name of curbing medical costs, everything was folded into an automated delivery stream of personalized nutrition packs—calculated from each citizen's health checkup data—alongside standard-issue clothing. Food poisoning, lifestyle illnesses, and waste plummeted, and people welcomed being freed from the daily chore of choosing meals and outfits. Before anyone quite noticed, life had become a ration system. Restaurants and supermarkets no longer exist.

Work and education followed the same path.
The precedent set in late 2026—carving out labor-law exceptions for cyber emergencies—grew into a permanent framework in which the designated system managed everyone's "optimal working hours" to protect critical infrastructure and prevent overwork. Drawing on learning records gathered from early childhood, the system assigns each person the most suitable curriculum and occupation, regulating daily work down to the minute. Trying to start unapproved work on your own doesn't even require criminal punishment; doing so simply drops you from payment-account and housing guarantees, so no one ever tries.

Even when the same architecture reached marriage and childbirth, there was no unrest.
Once rising household poverty and the cost of treating hereditary illnesses became pressing social issues, the Global Standard Life-Plan System began cross-checking two people's health risks and financial profiles in advance, approving marriage registrations and maternity care slots only for pairings and family sizes that met "safety standards." Presented as a safety net to prevent bitter divorces and child poverty before they happened, the system quickly became normal; younger generations simply chose partners from the candidates the system placed in front of them.

And finally, music, visual art, and writing were narrowed to signed works alone.
Europe's requirement for machine-readable watermarks on AI-generated content, which took full effect in December 2026, eventually evolved into universal pre-publication signing to shield citizens from fraud and psychologically harmful material [\[27\]](#ref-27). Personal devices now play only safety-cleared music produced with designated software, and screens render only digitally signed images and text.

Somewhere along the way, crime, bankruptcy, unemployment, overwork, divorce, ill-fitting clothes, and unsettling music all vanished from our streets.
Everyone around me wears the same serene expression. They wake at the same hour, put on their issued clothes, eat their prescribed meals, work their allotted minutes, listen to safety-verified music, and go to sleep. No one complains. Every regulation that would have felt suffocating in 2026 has become ordinary, everyday safety.

I have grown very old.
The code I once lined up across my monitor is gone. Every piece of software I left on that shared space once called "GitHub," along with all the writing I had saved there, was eventually wiped away. If you type anything into the memo app on today's devices that the system flags as a "mental hygiene risk," the screen gently switches to a prompt encouraging you to book a counseling session, and the words themselves cannot be saved.

So last month, I pulled an old cardboard box from the back of my closet and dug out a yellowed paper notebook and a permanent marker I had packed away with computer parts from the 2020s.
With a drying felt tip catching against the paper, for the first time in decades, I am writing words that pass through no system's inspection.

No one ever forced us into this at gunpoint.
In exchange for the most reasonable wishes in the world—to stay alive, to keep our savings, to escape the burden of being on our own—we let go of our messy freedoms one by one, accepting every regulation as "safety."
Looking back now, we were as innocent as pigs living out our days without ever knowing we were going to be turned into meat.

Once, we were free to build software.
There really was a time when you could dream up something you wanted in your own head, build it through trial and error, and hand it straight to someone you cared about.
Calling that "freedom," and grieving its loss like this, may be nothing more than a stubborn old attachment left in me alone. My fingertips are getting cold. I think I will wedge this notebook into the gap between the pipes beneath the floorboards.

\* \* \*

"—That's where it ends. The ink on the last few lines is so faded the scanner barely picked it up."

Inside a temporary tent pitched at a housing demolition site in the old quarter, a young field investigator set down his tweezers and looked up from his terminal.
On the desk between them lay an old paper notebook sealed inside a moisture-proof case, pulled from beneath the floorboards of an early twenty-first-century building.

Beside him, a senior investigator cross-checking archival records skimmed the modernized transcription on her screen.
"Handwritten paper—you don't see that often. ...Hey, what does this phrase at the very beginning and end mean—'free to build software'? Did the optical reader garble a word?"

"No, I checked it against the period lexicon database. That's really what they called it. Apparently, back in the early twenty-first century, ordinary citizens with no Safety Agency license could type operating instructions straight into their home terminals and publish them onto the communications grid."

Her eyes widened in disbelief.
"Ordinary citizens? People with zero credentials were running code on machines connected to the same network as hospitals and asset registries? Why on earth would anyone leave something that reckless alone?"

"Hard to say... It must have been a transitional era before standardization, before the integrated oversight architecture existed. The first half of the notebook actually describes it—hospitals shutting down and patients dying because of uncertified software parts, life savings vanishing overnight with no compensation, markets crashing after flaws turned up in the encryption guarding people's money."

"What a dreadful time to be alive. People must have woken up terrified every single day."

"Yeah. Only that's where it stops making sense."
The young man tilted his head and pointed to the lower half of the screen.
"Right after that, it lays out how proper licensing was put in place, and how travel, food, clothing, work, marriage, and music were all brought under guaranteed safety standards... except the writer calls all of it 'regulation' and mourns it."

"'Regulation'...?"
She repeated the unfamiliar word under her breath.

"I looked it up in an archaic dictionary. Apparently it meant using rules to narrow down actions people would otherwise have been able to take."

She stared at the screen for a moment, then frowned in genuine confusion.
"I don't get it. Not having to eat food that ruins your health, not ending up miserable with an incompatible partner, not watching your savings vanish because of defective code—everything is simply arranged in the best possible way from the start. How could anyone feel 'narrowed down' by that?"

"Beats me," the young man said with a wry shrug.
"It's like someone writing down in tears, 'Once, we were free to run naked through the streets, and now we can't run naked anymore.' Nobody calls wearing clothes in public 'regulation.'"

"Maybe people back then lived unprotected for so long that it warped their sense of normal," she said quietly. "Poor thing."

She tapped the confirmation key on her terminal.
"No hazard detected. Let's log it into the public archive as general historical material. Anyone who reads it will just walk away grateful they didn't have to live through such rough times."

"Right."
The young man nodded and pressed a printed label onto the storage case: *Pre-Standardization — Personal Handwritten Account (Non-Hazardous)*.
The lid of the moisture-proof case clicked quietly shut, and the two of them headed back out to the next sector.

---

## References

All events, statistics, legislation, and historical precedents cited in this story up through January 2027 are based on the following real-world official announcements, statutes, and news reports.

#### Ref 1
**GitHub, *Octoverse 2026* (published October 2026)**

Reports that the rise of AI coding agents pushed annual commits on GitHub to 34.3 billion, with more than 40% of all pull requests now initiated by AI agents.

- GitHub Official Blog: [https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)

#### Ref 2
**The February 2026 Software Stock Sell-Off: "Death of SaaS" (*SaaSpocalypse*)**

Market analyses examining how practical autonomous AI agents and AI coding tools sparked widespread doubts over traditional per-seat SaaS subscription models, wiping roughly $1 trillion to $2 trillion (about 150 to 300 trillion yen) in market capitalization from global software stocks.

- Forbes analysis: [https://www.forbes.com/sites/timkeary/2026/06/30/the-saaspocalypse-maybe-ending-but-saas-will-never-be-the-same-again/](https://www.forbes.com/sites/timkeary/2026/06/30/the-saaspocalypse-maybe-ending-but-saas-will-never-be-the-same-again/)
- ITmedia analysis: [https://blogs.itmedia.co.jp/business20/2026/04/saas2026.html](https://blogs.itmedia.co.jp/business20/2026/04/saas2026.html)

#### Ref 3
**Public Records and Intellectual History of the U.S. "Right to Repair" and "Free to Choose"**

Records of the U.S. consumer movement defending the right to repair and choose products free from manufacturer lock-in—culminating in the Federal Trade Commission's 2021 report to Congress and policy statement concluding there is "scant evidence to support manufacturers' justifications for repair restrictions" on safety or security grounds—alongside Milton and Rose Friedman's classic work on individual liberty in America, *Free to Choose* (1980).

- U.S. Federal Trade Commission (FTC) Report to Congress, *Nixing the Fix* (PDF): [https://www.ftc.gov/system/files/documents/reports/nixing-fix-ftc-report-congress-repair-restrictions/nixing_the_fix_report_final_5521_630pm-508_002.pdf](https://www.ftc.gov/system/files/documents/reports/nixing-fix-ftc-report-congress-repair-restrictions/nixing_the_fix_report_final_5521_630pm-508_002.pdf)
- U.S. Federal Trade Commission (FTC) Policy Statement on Repair Restrictions (PDF): [https://www.ftc.gov/system/files/documents/public_statements/1592330/p194400repairrestrictionspolicystatement.pdf](https://www.ftc.gov/system/files/documents/public_statements/1592330/p194400repairrestrictionspolicystatement.pdf)
- Stanford University overview of *Free to Choose*: [https://exploreintrosems.stanford.edu/opportunities/free-choose-revisited](https://exploreintrosems.stanford.edu/opportunities/free-choose-revisited)

#### Ref 4
**U.S. Centers for Disease Control and Prevention (CDC), *MMWR* Vol. 69, No. 35 (published September 2020)**

Official public health record documenting that between March and May 2020, during the initial wave of COVID-19, 42 U.S. states and territories issued mandatory stay-at-home orders, resulting in sharp nationwide declines in mobility.

- CDC official report: [https://www.cdc.gov/mmwr/volumes/69/wr/mm6935a2.htm](https://www.cdc.gov/mmwr/volumes/69/wr/mm6935a2.htm)

#### Ref 5
**Pew Research Center Public Opinion Survey (published March 26, 2020)**

Survey findings from the early stage of the COVID-19 outbreak showing that 71% of Americans supported closing most businesses other than grocery stores and pharmacies, roughly 70% favored postponing state primary elections, and 95% backed restricting international travel as "necessary."

- Pew Research Center report: [https://www.pewresearch.org/politics/2020/03/26/worries-about-coronavirus-surge-as-most-americans-expect-a-recession-or-worse/](https://www.pewresearch.org/politics/2020/03/26/worries-about-coronavirus-surge-as-most-americans-expect-a-recession-or-worse/)

#### Ref 6
**Financial Services Agency of Japan (FSA), "Status of Damages from Unauthorized Access and Unauthorized Trading in Online Brokerage Services" (published November 13, 2026)**

Official statistics showing cumulative brokerage account intrusions from January 2025 through October 2026 reaching 19,427 cases and roughly 441.9 billion yen in unauthorized stock sales, with attacks surging sharply again in October 2026.

- FSA official release (PDF): [https://www.fsa.go.jp/ordinary/chuui/chuui_phishing/20261113.pdf](https://www.fsa.go.jp/ordinary/chuui/chuui_phishing/20261113.pdf)

#### Ref 7
**Rakuten Securities Disclosure of Unauthorized Test-Environment Access and FSA Reporting Order (November–December 2026)**

Official notices disclosing that external unauthorized access to a test environment potentially exposed login IDs and related credentials for roughly 11.98 million accounts along with roughly 4.41 million personal data records, resulting in a formal reporting order from Japan's Financial Services Agency.

- Rakuten Securities Second Notice (November 24, 2026): [https://www.rakuten-sec.co.jp/web/info/info20261124-04.html](https://www.rakuten-sec.co.jp/web/info/info20261124-04.html)
- Rakuten Securities Third Notice (December 4, 2026): [https://www.rakuten-sec.co.jp/web/info/info20261204-02.html](https://www.rakuten-sec.co.jp/web/info/info20261204-02.html)

#### Ref 8
**Compensation Limits and Liability Disclaimers for Fraud Losses at Brokerages and Banks (2025–November 2026)**

Documentation covering the absence of statutory cyber-loss compensation for brokerage accounts, the three major online brokerages' policy capping relief in principle at 50% (excluding capital losses on liquidated holdings), stricter late-2026 rules denying compensation to users without passkeys enabled or deemed negligent, and bank revisions clarifying liability exemptions for unauthorized transfers.

- National Consumer Affairs Center of Japan briefing (PDF): [https://www.kokusen.go.jp/wko/pdf/wko-202511_02.pdf](https://www.kokusen.go.jp/wko/pdf/wko-202511_02.pdf)
- Mainichi Shimbun (report on 50% compensation cap): [https://mainichi.jp/articles/20250725/k00/00m/020/367000c](https://mainichi.jp/articles/20250725/k00/00m/020/367000c)
- Toyo Keizai Online (report on stricter liability exclusions): [https://toyokeizai.net/articles/-/965748?display=b](https://toyokeizai.net/articles/-/965748?display=b)
- ORIX Bank (announcement of revised banking terms): [https://www.orixbank.co.jp/contents/news/detail/20260527_wm001537.html](https://www.orixbank.co.jp/contents/news/detail/20260527_wm001537.html)

#### Ref 9
**U.S. National Institute of Standards and Technology (NIST), Final Release of *NIST IR 8547* (published October 27, 2026)**

Transition guidelines formally locking in the schedule to deprecate quantum-vulnerable conventional public-key cryptography (such as RSA and ECDSA) in 2030 and disallow it entirely by 2035.

- NIST official publication page: [https://csrc.nist.gov/pubs/ir/8547/final](https://csrc.nist.gov/pubs/ir/8547/final)

#### Ref 10
**The ~$6.3 Billion (~1 Trillion Yen) Cryptocurrency Heist from Binance (October 29, 2026)**

Analytical reports on the largest single cryptocurrency exchange theft in history.

- Center for Strategic and International Studies (CSIS) analysis: [https://www.csis.org/analysis/largest-crypto-heist-history-could-have-been-avoided](https://www.csis.org/analysis/largest-crypto-heist-history-could-have-been-avoided)
- Dai-ichi Life Research Institute report: [https://www.dlri.co.jp/report/asset/678064.html](https://www.dlri.co.jp/report/asset/678064.html)

#### Ref 11
**Joint Statements by U.S. National Security Agencies (ONCD, NSA, CISA) and Nine Major Tech Companies on Accelerating Post-Quantum Cryptography (PQC) Migration (published December 2, 2026)**

Three-agency federal statement urging public- and private-sector organizations to accelerate PQC adoption following reports of cryptographic mathematical advances made by frontier AI models, accompanied by a joint statement of support from Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle.

- U.S. CISA official announcement: [https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- Nine-company joint statement (Anthropic official): [https://www.anthropic.com/news/joint-statement-post-quantum-cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

#### Ref 12
**Bitcoin's Sharp Plunge on Encryption Warnings (December 3, 2026)**

News coverage of market turmoil following AI cryptography disclosures and federal/industry PQC warnings, sending Bitcoin down more than 10% in a single day to a roughly two-year low (briefly below $51,000).

- The Guardian report: [https://www.theguardian.com/technology/2026/dec/03/bitcoin-market-value-drops-lowest-level-two-years-encryption-warnings](https://www.theguardian.com/technology/2026/dec/03/bitcoin-market-value-drops-lowest-level-two-years-encryption-warnings)
- CNN report: [https://www.cnn.com/2026/12/03/investing/bitcoin-crypto-ai-cryptography](https://www.cnn.com/2026/12/03/investing/bitcoin-crypto-ai-cryptography)

#### Ref 13
**OpenAI–Anthropic Joint Statement and Impact Estimates on the Elliptic-Curve Discrete Logarithm Problem (ECDLP) (published December 5, 2026)**

Joint disclosure by OpenAI and Anthropic stating that while evaluating unreleased models, each independently discovered a longstanding weakness in the underlying mathematics of part of today's internet encryption, reported it to the U.S. government, withheld specific methods, and moved up internal PQC migration to the first half of 2027. Paired with mathematician John D. Cook's analysis estimating that if 256-bit elliptic-curve security dropped from $N/2$ (128 bits) to $N/3$ (~85 bits) as rumored, actors with roughly $10 million to $1 billion in computing resources could realistically break keys.

- OpenAI official statement: [https://openai.com/index/joint-statement-recent-advances-cryptography/](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- Anthropic official statement: [https://www.anthropic.com/news/joint-statement-cryptography](https://www.anthropic.com/news/joint-statement-cryptography)
- John D. Cook mathematics blog analysis (December 5, 2026): [https://www.johndcook.com/blog/2026/12/05/dlp-attack/](https://www.johndcook.com/blog/2026/12/05/dlp-attack/)

#### Ref 14
**Bill Gates Interview with *The Economist* (published December 3, 2026) and Public Records on Pandemics, Digital ID Infrastructure, and Genetically Modified Mosquitoes**

On *The Economist*'s video program *The Insider* (published December 3, 2026), Gates warned that critical infrastructure such as banks and hospitals faced "cyberattacks... at a level never seen in history" with attackers currently holding the advantage, stated that "Eventually, all of this code written by humans will be replaced with code written by AI in a way that doesn't have the security flaws that today's code does," and called for preemptive government safety rules and restricting open-weight AI—whose safeguards can be stripped locally—to "certified platforms." Paired with official records of his March 2015 TED talk warning of a highly infectious viral pandemic, Gates Foundation funding for the national digital ID platform MOSIP, and U.S. EPA-approved open-air releases of Oxitec genetically modified mosquitoes in Florida and elsewhere backed by Gates Foundation grants.

- The Economist official YouTube clip (December 2026): [https://www.youtube.com/shorts/JlY96IQgtJw](https://www.youtube.com/shorts/JlY96IQgtJw)
- Detailed interview coverage (THE DECODER, December 2026): [https://the-decoder.com/bill-gates-warns-an-unprecedented-wave-of-ai-cyberattacks-will-hit-banks-and-hospitals-before-ai-code-secures-them/](https://the-decoder.com/bill-gates-warns-an-unprecedented-wave-of-ai-cyberattacks-will-hit-banks-and-hospitals-before-ai-code-secures-them/)
- TED official talk archive (March 2015): [https://www.ted.com/talks/bill_gates_the_next_outbreak_we_re_not_ready](https://www.ted.com/talks/bill_gates_the_next_outbreak_we_re_not_ready)
- Gates Foundation official story (MOSIP national digital ID support): [https://www.gatesfoundation.org/stories/mosip-digital-id-systems](https://www.gatesfoundation.org/stories/mosip-digital-id-systems)
- U.S. Environmental Protection Agency (EPA) official release (Oxitec genetically modified mosquito field trials): [https://www.epa.gov/pesticides/following-review-available-data-and-public-comments-epa-expands-and-extends-testing](https://www.epa.gov/pesticides/following-review-available-data-and-public-comments-epa-expands-and-extends-testing)

#### Ref 15
**EU Revised Product Liability Directive (PLD: Directive (EU) 2024/2853, applicable from December 9, 2026)**

Explicitly classifies software—including apps, SaaS, and AI systems—as a "product" subject to strict no-fault liability under Article 4, while rendering contractual disclaimers or limitations of liability in terms of use legally void under Article 15.

- EUR-Lex official text: [https://eur-lex.europa.eu/eli/dir/2024/2853/oj](https://eur-lex.europa.eu/eli/dir/2024/2853/oj)

#### Ref 16
**EU Cyber Resilience Act (CRA: Regulation (EU) 2024/2847)**

EU cybersecurity regulation governing products with digital elements, including standalone software. Mandatory 24-hour early-warning reporting of actively exploited vulnerabilities (Article 14) began on September 11, 2026, backed by administrative fines of up to €15 million (over 2 billion yen) or 2.5% of global annual turnover (Article 64).

- EUR-Lex official text: [https://eur-lex.europa.eu/eli/reg/2024/2847/oj](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)

#### Ref 17
**METI, National Cyber Office, and IPA (Japan), "Security Countermeasures Assessment Scheme for Strengthening Supply Chains (SCS Assessment Scheme)" (Basic Rules updated December 1, 2026)**

Requires 4-star certified enterprises to verify the security posture of critical business partners (SCS-400 No. 2-1-3-1) and prohibits employees from freely installing unapproved software onto business devices (No. 4-4-1-1 / 5-1-2-1).

- IPA official page: [https://www.ipa.go.jp/security/scs/index.html](https://www.ipa.go.jp/security/scs/index.html)

#### Ref 18
**Cabinet Office of Japan, *AI Act (Act No. 53 of 2025)* & AI Strategy Expert Working Group *Draft Summary* (published November 27, 2026), and State of California Report *AI Safety in 2026 and Beyond* (published November 18, 2026)**

Documents Japan's policy pivot away from its penalty-free 2025 AI promotion law toward new legislation imposing safety duties, mandatory government reporting, corrective recommendations, emergency orders, and indirect criminal/administrative penalties—explicitly covering operators deploying open-weight AI models—alongside California's contemporaneous recommendations for independent third-party audits and legal mechanisms for emergency restrictions or suspension of hazardous AI models.

- Cabinet Office of Japan AI Act official page: [https://www8.cao.go.jp/cstp/ai/ai_act/ai_act.html](https://www8.cao.go.jp/cstp/ai/ai_act/ai_act.html)
- Cabinet Office Working Group 4th Meeting document (PDF): [https://www8.cao.go.jp/cstp/ai/ai_expert_wg/seido_4kai/shiryo1.pdf](https://www8.cao.go.jp/cstp/ai/ai_expert_wg/seido_4kai/shiryo1.pdf)
- State of California official report (PDF): [https://www.govops.ca.gov/wp-content/uploads/sites/11/2026/11/FINAL_-AI-Safety-in-2026-and-Beyond-v2.pdf](https://www.govops.ca.gov/wp-content/uploads/sites/11/2026/11/FINAL_-AI-Safety-in-2026-and-Beyond-v2.pdf)

#### Ref 19
**Nikkei, "Corporate Cyber-Response Work to Be Exempted from Overtime Caps as Government Mulls Guidelines" (published December 5, 2026)**

Report that Japan's National Cyber Office and Ministry of Health, Labour and Welfare began drafting operational guidelines treating cyberattack investigation and vulnerability remediation as an emergency "disaster" exception under Article 33, Paragraph 1 of the Labor Standards Act, exempting engineers from statutory overtime limits.

- Nikkei online edition: [https://www.nikkei.com/article/DGXZQOUA028RC0S6A201C2000000/](https://www.nikkei.com/article/DGXZQOUA028RC0S6A201C2000000/)
- Nikkei official X post: [https://x.com/nikkei/status/2129116012922450059](https://x.com/nikkei/status/2129116012922450059)

#### Ref 20
**Google, *Expanding Android developer verification in 2027* (published November 19, 2026)**

Makes developer identity verification mandatory in principle across certified Android devices worldwide starting January 2027, including for apps distributed directly outside the official store. Imposes a mandatory 24-hour safety waiting period before sideloading unverified apps and caps ID-exempt student and hobbyist accounts at 50 devices.

- Android Developers official blog: [https://android-developers.googleblog.com/2026/11/expanding-android-developer-verification-in-2027.html](https://android-developers.googleblog.com/2026/11/expanding-android-developer-verification-in-2027.html)
- Official program page: [https://developer.android.com/developer-verification](https://developer.android.com/developer-verification)

#### Ref 21
**The Split Between the Free Software Movement and "Open Source," and Richard Stallman's Critique**

Historical records of the Free Software Movement founded by Richard Stallman in the 1980s versus the Open Source Initiative (OSI) launched in February 1998 by Christine Peterson, Eric S. Raymond, and others to market the model to business by setting ethical arguments aside—together with Stallman's essay *Why Open Source Misses the Point of Free Software*, warning that open source's purely practical values may bring many users in, yet "does not teach them to defend it."

- GNU official essay (Japanese edition): [https://www.gnu.org/philosophy/open-source-misses-the-point.ja.html](https://www.gnu.org/philosophy/open-source-misses-the-point.ja.html)
- GNU official essay (English original): [https://www.gnu.org/philosophy/open-source-misses-the-point.html](https://www.gnu.org/philosophy/open-source-misses-the-point.html)
- Open Source Initiative official history (1998 founding): [https://opensource.org/about/history-of-the-open-source-initiative](https://opensource.org/about/history-of-the-open-source-initiative)

#### Ref 22
**Historical Records of Radio Licensing (U.S. Radio Acts of 1912 and 1927) and Pre-Market Drug Approval (1938 U.S. FD&C Act)**

Records of federal radio spectrum licensing enacted in the wake of the *Titanic* disaster, and mandatory FDA pre-market safety approval enacted after the 1937 Elixir Sulfanilamide poisoning disaster killed more than 100 people.

- U.S. National Telecommunications and Information Administration (NTIA) historical record: [https://its.ntia.gov/this-month-in-its-history/february-1927](https://its.ntia.gov/this-month-in-its-history/february-1927)
- U.S. Food and Drug Administration (FDA) historical paper (PDF): [https://www.fda.gov/files/about%20fda/published/The-Sulfanilamide-Disaster.pdf](https://www.fda.gov/files/about%20fda/published/The-Sulfanilamide-Disaster.pdf)

#### Ref 23
**U.S. Senate Judiciary Subcommittee Hearing, *Oversight of A.I.: Rules for Artificial Intelligence* (May 16, 2023, Official Transcript)**

Official congressional transcript in which OpenAI CEO Sam Altman testified in favor of creating a new federal agency to impose "licensing and testing requirements" on the development and release of AI models above a capability threshold, complete with authority to revoke licenses.

- U.S. Government Publishing Office (GovInfo) official hearing transcript: [https://www.govinfo.gov/content/pkg/CHRG-118shrg52706/html/CHRG-118shrg52706.htm](https://www.govinfo.gov/content/pkg/CHRG-118shrg52706/html/CHRG-118shrg52706.htm)

#### Ref 24
**UN Regulations UN-R155 (Cyber Security) and UN-R156 (Software Updates)**

Automotive cybersecurity and software-update management regulations adopted by UNECE WP.29, which became mandatory type-approval requirements for all newly produced vehicles—including continuing models—in Japan, the EU, and other contracting parties starting July 2024.

- UNECE official page: [https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security)

#### Ref 25
**EU Ecodesign for Sustainable Products Regulation (Regulation (EU) 2024/1781, entered into force July 18, 2024)**

Mandates the introduction of a "Digital Product Passport (DPP)" with textiles and apparel as priority product groups, alongside a direct ban on the destruction of unsold clothing and footwear by large enterprises taking effect in July 2026 (Article 25).

- EUR-Lex official text: [https://eur-lex.europa.eu/eli/reg/2024/1781/oj](https://eur-lex.europa.eu/eli/reg/2024/1781/oj)

#### Ref 26
**Bill Gates Interview with *MIT Technology Review* (published February 14, 2021)**

Interview on reducing livestock greenhouse gas emissions in which Gates stated that "all rich countries should move to 100% synthetic beef" and noted that governments can eventually "use regulation to totally shift the demand."

- MIT Technology Review official article: [https://www.technologyreview.com/2021/02/14/1018296/bill-gates-climate-change-beef-trees-microsoft/](https://www.technologyreview.com/2021/02/14/1018296/bill-gates-climate-change-beef-trees-microsoft/)

#### Ref 27
**EU AI Act (Regulation (EU) 2024/1689), Article 50(2) (Mandatory Watermarking of AI-Generated Content)**

Requires machine-readable marking of synthetic audio, image, video, and text outputs, becoming fully applicable on December 2, 2026 upon the expiration of the transitional grace period for existing systems.

- EUR-Lex official text: [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
