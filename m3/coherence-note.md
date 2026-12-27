# Lab 10: Our team's coherence note

<!-- One scribe types this file. Save it in your repo as m3/coherence-note.md.
     The instructions for each part, and a worked example, are on the Lab 10 page on PrairieLearn.
     Replace every [bracketed] prompt, and add or delete rows so there is one per member. -->

> **This note is for your team, not for us.** Nobody grades it. If you do it well, M4 is easier: most of what you write here goes straight onto your website.

**Team:** B_group15
**Lab section:** Tue
**Present today:** Ellenna, Karen, Janice, Elaine
**Scribe:** Elaine

---

## Part 1: Our story

### 1. Our story question
Which player and team statistics and attributes most impact the predictions for NBA performance, measured by team wins and individual impact, across seasons?

### 2. Each chapter's finding, in one sentence

Use a finding verb (fell, doubled, outpaced), not a topic verb (shows, explores). **Bold** the verb.

| Chapter | Author | Finding |
|---|---|---|
| 1 | Elaine | European countries **remained** the most consistent top performers in all three performance metrics, clustering around the top. |
| 2 | Karen | Average scoring stayed flat for about 15 years, then **rose** after 2013 (from 9.7 to 10.9 points per game), and almost all of the rise came from the same players who take the most shots, not from everyone. |
| 3 | Janice | Players aged 28-32, under 190 cm and weighing 90–100 kg **score** the most, averaging 11.65 points per game. |
| 4 | Ellenna | Low-usage players **outperformed** high-usage players by offensive rebounding percentages (5.85% vs. 4.95%), while the difference of average defensive rebounding percentage between the two usage groups was smaller (0.37%). | 

### 3. Our team's answer to the story question, in one sentence

[One sentence. It can carry conditions, for example "..., but only for ...".]

Player attributes do shape NBA performance, but only for specific measures: for example, European players are the most consistent top performers, players who take the most shots drove scoring up after 2013, players aged 28-32 and under 190 cm score the most, and players who take fewer shots lead in offensive rebounding.

*This helps with M4: your conclusion, your chapter headings, and Narrative Coherence.*

---

## Part 2: How our chapters connect

### 4. Our chapter order

| Position | Chapter | Author |
|---|---|---|
| 1 | Location | Elaine |
| 2 | Season | Karen |
| 3 | Physical Characterisitcs | Janice |
| 4 | Playstyle | Ellenna |

**Why this order:** We chose this order based on the concept of zooming in and out. For instance, chapter 1 provides the broadest lens by focusing on general locations, establishing an overall context for the subsequent chapters. As we move from Chapter 1 to Chapter 2, the lens gradually zooms in as we examine more specific details, such as individual NBA seasons. This progression continues as we explore the characteristics of individual players through the Chapter 2 lens, allowing us to move from broader patterns to more granular insights.

**Would a different order tell a different story? Which order, and is it better?** If we had flipped the order to 4-3-2-1, the chapters would go from a narrow angle to a broad angle. It would likely tell a story of a broader population a person would be looking for to find patterns, rather than going from a large population and then zooming into an individual player to scout.

**Within each chapter, does the order of your charts make the argument?** 
Yes, within each chapter, the order of our charts makes the argument. Therefore, **no changes** are needed. The main chart in Chapter 1 provides a broader overview by focusing on visual patterns rather than specific data points. And as the chapters progress, we gradually move into more detailed statistical information, using charts like scatter plots and line charts to examine values like the mean and median.

<!-- If you change the chapter order, update the chapter table in the README and the order on your website. -->

### 5. Each transition

Copy this block once for each transition: Chapter 1 to 2, Chapter 2 to 3, and so on.

#### Chapter [1] to Chapter [2]

- **Relationship:** Extends my view from just looking at general performance data to splitting hairs by season; a zoom in.
- **Shared data that shows it:** The season column.
- **Draft connecting text (2 to 3 sentences):** From the dashboard, we can see that a country's performance can change between seasons, sometimes drastically, sometimes not by much. However, one thing that remains constant is that a country's players can change. Further analysis of seasonal data can provide invaluable insights and perhaps help detect trends that go unnoticed looking only at location-based data.

#### Chapter [2] to Chapter [3]

- **Relationship:** [zooms in: from when scoring rose to who scores the most.]
- **Shared data that shows it:** [all points per game, present in both chapters 2 and 3, and player_height and player_weight in my dashboard.]
- **Draft connecting text (2 to 3 sentences):** [Scoring rose after 2013, driven by the players who take the most shots. So who are the top scorers? Looking at age, height and weight shows which kinds of players and what physical attributes, on average, score the most.]

#### Chapter [3] to Chapter [4]

- **Relationship:** [zooms in: from who scores the most to how they score.]
- **Shared data that shows it:** [Average points per game for the highest scoring player group, along with assists and rebounds per game.]
- **Draft connecting text (2 to 3 sentences):** [aged 28-32, height under 190 cm and weighing 90-100 kg score the most. But how do they score? Players' assists and rebounds shows whether they are mainly playmakers or rebounders.]

#### Chapter [4] to Chapter [1]

- **Relationship:** [A zoom out, view from individual playing styles to differences between players from different countries.]
- **Shared data that shows it:** [Players' country origin (`country`), alongside with their offensive rebounding percentage (`oreb_pct`), defensive rebounding percentage (`dreb_pct`), and usage percentage (`usg_pct`).]
- **Draft connecting text (2 to 3 sentences):** [We can see that players with lower usage percentages had higher offensive rebounding percentages than high-usage players, while the difference in defensive rebounding percentages was smaller. These playing patterns may also vary depending on where players come from. This connects individual playing styles to geography by showing how NBA player performance can be explored across different countries of origin.]

### 6. Bridge check, after M3

| Member | Dashboard bridges to (chapter) | Bridge attribute or subgroup | In the dashboard now? (yes / no) | Changed since Lab 9? If yes, the new bridge and why |
|---|---|---|---|---|
| Elaine | Chapter 2 | Season | Yes | No |
| Karen | Chapter 3 | Physical characteristics |Yes | No|
| Janice | Chapter 4 | Playstyle | Yes | No |
| Ellenna | Chapter 1 | Country | Yes | No |

**Do the bridges still form a ring, with every chapter bridged exactly once?** [Yes]

*This helps with M4: Narrative Coherence, the connecting text between chapters, and the bridge ring.*

---

## Part 3: Is our style consistent?

### 7. Our charts, side by side

<!-- Optional: add one line per chapter so the images show here on GitHub. Use your own file names from charts/. -->

![Chapter 1](../charts/chapter1_chart1.png)
![Chapter 2](../charts/chapter2_chart1.png)
![Chapter 3](../charts/chapter3_chart1.png)
![Chapter 4](../charts/chapter4_chart1.png)

Check each chapter's charts and its dashboard against what you agreed in Lab 9 (`m3/team-agreement.md`). Write yes or no in each cell, and say what doesn't match.

| Element | Our Lab 9 decision | Ch 1 | Ch 2 | Ch 3 | Ch 4 |
|---|---|---|---|---|---|
| Categorical palette | Tableau10 | | | Tableau10 | |
| Highlight color | | | | Yes | |
| Number and axis formatting | | | | | |
| Title style | Title case | Yes | Yes | Yes |Yes |
| Interaction conventions | | | | | |

### 8. What each person changes for M4

| Member | What I'll change |
|---|---|
| Elaine | Determine an appropriate continuous palette that works with the Tableau10 palette. |
| | |
| Janice | add an bar chart for assist and rebounds for interaction |
| | |

*This helps with M4: Consistency & Diversity.*

---

## Part 4: Are our chart types different?

**The rule:** every chapter's chart type must be conceptually different from the other chapters' chart types. For example, two chapters shouldn't both be built on a map.

### 9. Each chapter's primary chart type

| Chapter | Author | Primary chart type or mark |
|---|---|---|
| 1 | Elaine | Choropleth map |
| 2 | Karen | Line chart |
| 3 | Janice | Heatmap |
| 4 | Ellenna | Boxplot |

### 10. Are any two conceptually similar?

No

### 11. If yes

Sometimes changing isn't an option, so don't change anything yet:

1. Tell your TA in the lab.
2. Start an Ed Chat with the instructor and every member of your team. Include links to both chapters in your repo and both chart images. You'll get a decision within 36 hours.
3. While you wait, plan the change below.

- **Who would change, and why?** [Start from analytic tasks: whose tasks would a different chart type serve as well or better? Not who submitted first.]
- **Proposed replacement chart type:** [ ]
- **Is it different from every other chapter's chart type?** [ ]
- **Ed Chat sent on [date] by [name]. Decision:** [ ]

*This helps with M4: Consistency & Diversity, and the completeness checklist.*

---

## Part 5: Before M4

### 12. Our action list

| What | Who | By when | Done? |
|---|---|---|---|
| Act on our own M3 feedback | Everyone | Nov. 23 | No |
| Style fixes from Part 3 | Elaine, Janice | Nov. 20 | No |
| Chart-type change from Part 4 (if any) | Ellenna | Nov. 24 | No |
| Chapter order in the README and on the website (if changed) | Karen | Before M4 deadline | |
| Connecting text on the website, from Part 2 | Everyone | Nov. 20 | |
| Conclusion: our one-sentence answer, from Part 1 | Karen | Nov. 20 | Karen |
| Limitations: at least 3, each traceable to M1's cannot support statement, at least one ethical | Janice | Before M4 deadline | No |
| Proofreading M4 | Elaine | Before M4 deadline | |

> **Limitations aren't part of today's lab, but they still need to get done before M4.** Each one states what can't be claimed, why, and what a reader should not conclude.

*This helps with M4: every part of the team grade, and especially Limitations and Ethical Transparency.*
