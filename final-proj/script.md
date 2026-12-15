# SB90s · Campus Surveillance Ethics Simulator · Video Script

Target length: about 9 minutes, at a relaxed speaking pace (~140 words per minute).
Every member appears on camera as a talking head.

| # | Part | Speaker | Time | Length |
|---|---|---|---|---|
| 1 | Scenario and why it matters | Fontanar, Jhaniel G. | 0:00 – 1:45 | 1:45 |
| 2a | Model walkthrough: decisions and indicators | Salud, Frederick C. | 1:45 – 3:00 | 1:15 |
| 2b | Model walkthrough: rules and an interaction | Maglaya, Jason A. | 3:00 – 4:30 | 1:30 |
| 3 | Demo: how to use it, contrasting decisions | Dela Cruz, Janiel M. | 4:30 – 7:30 | 3:00 |
| 4 | Ethical insights and limitations | Mabbagu, Jhalahn Michael A. | 7:30 – 9:00 | 1:30 |

---

## Part 1 · Scenario and why it matters
**Speaker: Jhaniel Fontanar · 0:00 – 1:45**

Hi everyone! We're Group SB90s, and this is our final project for IS 201: the Campus Surveillance Ethics Simulator. I'm Jhaniel, and I'll start with the scenario.

Imagine your university announces it's installing facial recognition. At the gates, cameras will match your face to let you in and to help investigate incidents. Then the registrar says, "The cameras are already there. Why not use them to take attendance?" And some officials go even further: "Why not use the footage to monitor behavior too?"

Before buying anything, the university has to decide how far this goes, who has to enroll, who checks the machine's matches, how long data is kept, where it's processed, and who oversees it all. Those seven questions became the seven decisions in our simulator.

Why does this matter? A face isn't like an ID card. You can't change it, and you can't leave it at home. And the errors aren't evenly spread. The U.S. National Institute of Standards and Technology, or NIST, found that for most of the algorithms they tested, false positive rates can differ by ten to a hundred times between demographic groups.

Here in the Philippines, the National Privacy Commission's CCTV Circular lists schools as public spaces, and it names facial recognition as video analytics that calls for a privacy impact assessment.

So who's affected? Students, especially those who are more likely to be misidentified. Faculty, the security office, the administration, the Data Protection Officer, visitors, and even the environment.

Frederick will show you how we turned all of this into a model.

---

## Part 2a · Model walkthrough: decisions and indicators
**Speaker: Frederick Salud · 1:45 – 3:00**

Thanks, Jhaniel. So, how does the model work?

On the left, you have seven decisions, and each one has three options. There's the purpose: security only, adding attendance, or adding discipline. Then enrollment: mandatory, opt-out, or opt-in with an ID card alternative. Then camera coverage, how match decisions are made, how long data is kept, where it's processed, and who governs the system.

On the right, you have seven indicators, each scored from 0 to 100. Three are required by the project: Equity and Fairness, Governance and Accountability, and Sustainability. We added four more: Privacy, Security, Trust and Academic Freedom, and Operational Efficiency.

Every indicator starts at 50. Each decision pushes it up or down based on a fixed rule, and the score is capped between 0 and 100. We call this the push-pull chart. Green pushes up, red pulls down.

One important thing: all the numbers are hypothetical. We set each weight at plus or minus 5, 10, or 15, depending on how strong the evidence is. So it shows trade-offs, not predictions.

Jason, can you walk us through the rules?

---

## Part 2b · Model walkthrough: rules and an interaction
**Speaker: Jason Maglaya · 3:00 – 4:30**

Sure. Every rule follows the same pattern: if a decision takes a value, then an indicator changes, because of some evidence.

Take match decisions. If the system acts on matches automatically, Governance drops by 15 and Equity by 10. Why? Because of the NIST findings Jhaniel mentioned. Errors fall unevenly, and with no human checking, nobody catches them. The ACM Code of Ethics also says people need a way to contest decisions.

Now here's an interaction, where one decision's effect depends on another. We call it I1, Automated penalties. We're on the Balanced preset, so attendance is already turned on.

Watch Equity. It falls from 50 to 25. Part of that drop, the striped part of the bar, only exists because attendance is also on. At the gate, a wrong match is just an inconvenience. You try again. But when the same mistake automatically marks you absent, it becomes a penalty, and it lands more often on the same groups.

Every rule like this has a card on the How the Model Works page, with the evidence, how we set the weight, the course concepts it applies, and its assumptions. And every source links straight to our references.

Over to Janiel for the demo.

---

## Part 3 · Demo: how to use it, contrasting decisions
**Speaker: Janiel Dela Cruz · 4:30 – 7:30**

Thanks, Jason. Let me show you how to use it.

You can click the options one at a time, or start from one of three presets: Maximum Security, Balanced, and Privacy-First.

Let's start with Maximum Security. This is facial recognition everywhere: mandatory enrollment, cameras across the whole campus, used for discipline, fully automated, data kept for a year in the cloud, and decided internally by IT.

Look at the chart. Security goes up to 75, and Operational Efficiency hits 100. But look at the rest. Privacy and Trust both drop to zero. Equity is down to 15, and Governance and Sustainability are down to 5.

The trade-off panel says it plainly: this setup buys efficiency and safety at the cost of freedom and privacy.

And just below, What just changed shows that five interactions switched on, like Watched while learning, where classroom cameras used for discipline make students hold back in class.

Now let's compare. If I pick Privacy-First in the Compare with menu, its scores show up as these blue markers. You can already see they land on the other side for almost everything.

Let's switch to Privacy-First itself, and compare it with Maximum Security instead.

Completely different picture. Privacy goes up to 100, Governance and Trust to 80, and Equity to 75. But Security drops to 35 and Efficiency to just 10. Footage is deleted after seven days, so incidents reported late might have no evidence left, and staff have to run two attendance systems.

Now the trade-off reads the other way: it buys privacy and accountability at the cost of efficiency and safety. So neither setup wins everything, and that's the point. There's no perfect answer, only trade-offs.

Below that is Who gains, who loses. Each card is a group of people. A plus is something they gain, and a minus is something they lose. Here, students mostly gain, but the administration takes on more work.

There's also Almost triggered, which shows interactions that are just one decision away. It's a nice way to explore what to try next.

And if you want every detail, click Show on Rules fired. It lists every rule that's active right now, with its sources.

Now Jhalahn will wrap up with what we learned.

---

## Part 4 · Ethical insights and limitations
**Speaker: Jhalahn Mabbagu · 7:30 – 9:00**

Thanks, Janiel. So what did we learn?

First, who gains and who loses isn't random. The people who carry the most risk are the same people the errors fall on: students in groups that facial recognition misidentifies more often, and younger students and women, who research shows are more likely to hold back when they're being watched.

Second, the four ethical lenses from class don't agree. Looking at consequences, you weigh a modest security benefit against serious harms. Looking at duties and rights, mandatory enrollment is hard to call freely given consent. Virtue asks what a careful professional would do, and justice asks who carries the burden. Our simulator doesn't decide for you. It makes the trade-offs visible.

And our model has limits. The numbers are hypothetical, and the effects are simply added together. It doesn't include algorithm quality or costs in pesos, and it doesn't separately model people with disabilities or visitors. And opting out doesn't make you invisible. The cameras still capture your face. Opting out only stops you from being identified.

That's our project. From all of us in Group SB90s, thank you for watching!
