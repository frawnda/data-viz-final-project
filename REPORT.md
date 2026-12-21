# Project Report

> **Insight:** American baby names now rise and fall far faster than they used to. Mary was #1 for 67 straight years (1880–1946) and John for 44 (1880–1923), but recent #1 names last only 1–5 years, and the share of babies given a top-10 name has fallen from 44% of boys and 25% of girls in 1880 to just 8% of each in 2020.

## 1. Question and Data

### What I was curious about

When I found this dataset on Kaggle, I was curious about general trends in American baby names, and especially whether immigration and changing culture show up in them over time. That became my hypothesis: **the rate of change among top baby names has sped up.** Early in the 20th century, leading names should hold their positions for decades, while recent top names should rise and fall quickly.

### Where the data comes from

The data is the [United States Baby Names Count](https://www.kaggle.com/datasets/thedevastator/united-states-baby-names-count) dataset on Kaggle. It repackages the U.S. Social Security Administration's (SSA) baby name records. There are two files:

- **National** (`baby-names-national.csv`): 2,020,863 rows. Each row is one name, one sex and one year, with the number of babies given that name, from 1880 to 2020.
- **State** (`baby-names-state.csv`): 6,215,834 rows covering the 50 states plus DC, from 1910 to 2020.

To protect privacy, the SSA leaves out any name given to fewer than 5 babies in a year (in a state, for the state file).

### How I prepared it

Two million rows is too much to load and process in a browser, so I did all the heavy work ahead of time in Python and uploaded only small, ready-to-use files to Observable.

1. **National race file** (`make_top_names_national.ipynb`):
   - I ranked every name within each year and sex by count.
   - I computed each name's **share** of all babies of that sex born that year.
   - I kept only names that reached the **top 20 at least once** (148 girls' names and 89 boys' names), but I kept **every year** for those names, so a viewer can follow a name after it drops out of the race.
   - I added a **momentum** column: the yearly percentage change in a name's share, averaged over 3 years.
   - The result, `top_names_national.csv`, has 30,269 rows, about 1.2 MB.
2. **State map files** (`make_state_map_data.ipynb`):
   - `state_top5.csv` (56,609 rows): each state's top 5 names for every year and sex.
   - `state_name_rates.csv` (12,041 rows): for each name in the national race, how common it was in each state each year, measured in babies per 100,000 births of that sex.

I used **share** rather than raw counts for momentum because total births swing a lot (the baby boom, for example), which would make every name look like it was rising or falling together.

## 2. The Insight

My hypothesis holds, with one caveat. **Top names rise and fall far faster now than they did a century ago.** The clearest evidence is how long names stayed at #1:

- **Girls:** Mary held #1 from 1880 to 1946 (67 years), and Jennifer from 1970 to 1984. Since 1990, most #1 names have lasted 1–5 years: Ashley, Emma, Isabella, Sophia and Olivia.
- **Boys:** John held #1 for 44 years and Michael for 38 (1961–1998). Noah (2013–2016) and Liam (2017–) have each held it for only a few years.

At the same time, the most popular names cover far fewer babies. In 1880, 44% of boys and 25% of girls got a top-10 name; by 2020 it was 8% of each.

The caveat is that **boys and girls follow different timelines.** Through the 1960s, only about 1–2 of each year's top 10 boys' names were new compared with ten years earlier; by the 2010s it was about 7. Girls' names were already turning over quickly by the 1930s, peaked in the 1970s (about 7), and have settled to about 4 since 2010.

## 3. Static vs. Animated

I built two linked D3 animations in Observable: a **bar chart race** of the top 20 names each year, and a **state map** that follows the same year. For comparison, I made seven static Altair charts (`altair/altair_charts.ipynb`), each standing in for part of the animation.

| Animated (Observable) | Static (Altair) |
|---|---|
| ![Bar chart race](images/bar_chart_race.gif) | ![Bump chart of the top 10](images/altair_bump.png) |
| ![State map](images/us_map.gif) | ![#1 name timeline](images/altair_number_one_timeline.png) |

### Where the animation is stronger

The story I want to tell is about **rank changes and how fast they happen**, and static charts struggle with both.

- **The static bump chart becomes a tangle.** It shows all 141 years at once, but to keep it readable I could only highlight four names per sex in color; every other name is a gray line in a dense web. In the race, every name gets its moment, and the viewer can follow any of the 237 names with the "Follow a name" picker rather than only the ones I chose.
- **Rank alone hides size.** A bump chart shows Mary at #1 in 1900 and Olivia at #1 in 2020 the same way. In the race, bar length shows that Mary was far ahead of #2, while Olivia barely leads Emma.
- **Speed is easier to see as motion.** In a static chart, a name's rise is a slope or a color that the reader has to work out. In the race, a fast climber visibly shoots up the ranks, and its blue momentum color sits right on the moving bar. Play the 1920s and the same bars sit at the top year after year; play the 2000s and bars rush in from the bottom and drop out again. Viewers see the speed-up directly.
- **The map shows when and how fast names spread.** The static map snapshots (1920, 1950, 1980, 2010) skip 107 of the 111 years. The animated map plays every year, so you can watch Linda take over 40 states around 1950 and then lose them, while the race above shows the national picture for the same year.

### Where the static chart is stronger

I want to be honest that Altair did one of the most important jobs better than the animation. **The turnover chart below supports my hypothesis more precisely than anything in the animation.** It turns "the top of the list changes faster" into one number per year (how many top-10 names are new compared with ten years earlier), next to the share of babies who got a top-10 name. The animation lets you feel the speed-up, but it never gives you the number. It also showed me the boys vs. girls caveat, which I hadn't noticed from watching the race.

![Turnover metrics](images/altair_turnover.png)

The #1 timeline (above) is also clearer than the race at showing how long each #1 name lasted.

In short, **the static charts show the outcome, and the animation shows how it happens.** I think the project works best with both: the Altair turnover chart states the claim, and the race and map let the viewer see it unfold.

## 4. Design Decisions

### Encoding

- **Bar chart race:**
  - The y-axis is **rank** (top 20, with #1 at the top).
  - Bar length on the x-axis is the **number of babies**.
  - Bar **color is momentum**, on a red–gray–blue scale where red means falling, gray means steady and blue means rising. It reaches full strength at ±15% change in share per year.
- **"Follow a name":**
  - The followed name's bar gets an outline, and the other bars fade.
  - When the name drops below the top 20, it stays pinned in a row under the race with its real national rank (e.g., "Mary #124 · 2,188" in 2020).
  - A side panel draws the name's **rank history** (log scale) as the years go by.
- **State map:**
  - With no name followed, each state is colored by its **#1 name**. The nine most common #1 names get their own color, and the rest share gray.
  - With a name followed, states are shaded by **births per 100,000** on a blue scale. The scale is fixed for each name across all years, so viewers see it spread and fade.

### Key

I used the **name** as the key for D3's data join. Each bar represents one name across all years, so keying by name lets D3 keep the same bar on screen and slide it to its new rank, instead of redrawing a new bar. That object constancy is what makes overtakes readable.

### Speed and easing

Each year is split into **10 in-between frames of 120 ms**, so one year takes 1.2 seconds and the full race takes about 2.8 minutes. Faster settings blurred rank swaps together, and slower ones made the quiet early decades drag. I used **linear easing** so that bars move at a constant speed within each year. Ease-in-out would make every year seem to slow down and speed up at its edges, which viewers could misread as real changes in popularity.

### Interaction

- **Girls/Boys toggle:** the two sexes have different names and different timelines, as the caveat in my insight shows.
- **Play/pause and a year scrubber:** viewers can stop on a year or jump to it, instead of having to catch a change in motion.
- **Follow a name:** this was my main addition to the original bar chart race, so viewers can follow a name's whole life cycle even after it leaves the top 20. Changing the name does not restart the animation.
- **Speed change:** offers 0.25x, 0.5x, 1x, 1.5x, and 2x the speed of the bar chart race.
- **Linked map:** it follows the race's year and followed name, and clicking a state shows its top 5 names that year.

## 5. Limitations

- **The in-between frames are made up.** The data is yearly, but the animation fills in 10 frames per year, and those in-between counts, ranks and colors are estimates. A bar overtaking another halfway through a year doesn't mean the swap happened in June.
- **Fast scenes can hide changes.** During busy periods (the 1970s for girls, the 2000s for boys) several names swap places in the same second. The pause and scrub controls help, but a viewer who just presses play will miss some changes.
- **Momentum color can mislead.** It's averaged over 3 years, so it lags slightly behind sudden jumps. It's also capped at ±15%, so a name growing 50% a year looks the same as one growing 15%.
- **Spelling variants are counted separately.** Aiden, Aidan and Ayden are separate names in the data. Some of the drop in top-10 share reflects parents choosing new spellings, not just new names, so the insight may overstate how much naming has spread out.
- **Small names are left out.** Names given to fewer than 5 babies are not reported, which slightly understates how spread out recent naming is.
- **The data can't answer my original question about immigration.** The data has no information on ethnicity or immigration, as I had initially mentioned in my proposal. The speed-up I found fits with a more diverse country, but these charts can't show that immigration caused it.

**With more time, I would:**
- group spelling variants into name families and re-check the insight
- bring in Census data on foreign-born population by state and decade, to actually test the immigration question

## 6. References

- **Dataset:** The Devastator, *United States Baby Names Count*, Kaggle. https://www.kaggle.com/datasets/thedevastator/united-states-baby-names-count
- **Original data source:** U.S. Social Security Administration, *Popular Baby Names* (national and state data). https://www.ssa.gov/oact/babynames/
- **Prior work:** the Big Mac bar chart race from Lecture 18, which my race is built on, and Mike Bostock's *Bar Chart Race* on Observable, the pattern behind it (keyframes, the name-keyed join, and the in-between frames). https://observablehq.com/@d3/bar-chart-race
- **Map shapes:** `us-atlas` TopoJSON by Mike Bostock (`states-albers-10m` for Observable; `us-10m` through `vega_datasets` for Altair). https://github.com/topojson/us-atlas
- **Tools:** D3.js, Observable, Vega-Altair, pandas.
