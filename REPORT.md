# Frequency vs. the Value of GDPR Fines

**Ethan Lo and Tommy Xu**

## Question and Data

If one country recorded 171 fines while another had just eight, which of the two would you expect to have the biggest penalties? We originally started this project thinking about how often different companies face liability for mishandling our personal data. After we looked into the individual cases, we simplified the idea to one question. Which countries lead in GDPR fines? We found out that it really depended on what we chose to measure. In the end, we decided to compare the number of fines, the total amount in euros, and the average amount per fine.

In our original proposal, we focused mainly on repeat offenders and planned to use a network with arrows connecting the regulatory authorities to the organizations responsible. We wanted to follow a specific company over time to see if it received fines in quick succession or over a longer period. However, that idea relied on knowing when each case occurred and identifying the same company across different legal records.

For our dataset, we used Andrei Buliga’s *GDPR Fines 2018–2020* dataset from Kaggle. The original file, `all_fines.csv`, had 510 rows and 11 columns. The dataset contained a case ID, country, organization, regulatory authority, date, and fine amount, along with a summary of each case.

When we looked into it, we found that 290 records had missing dates and another 15 listed January 1, 1970. For our original idea, an empty month on the timeline could easily be seen as a time of low enforcement, even if that was not the case. We ultimately had no way to find out how many of the undated cases belonged in that period.

We also found many different versions of a company’s name. For instance, the entries for Vodafone in Spain had differences in spelling and punctuation. Grouping by the exact name of each company could therefore split apart related data. Combining all of these variations into one name could also group separate legal entities together. This caused us to change our question to compare different countries across the three measures so we could use the records without having to guess individual dates and corporate identities.

To do this in our Python notebook, we made sure that each ID was unique and removed extra spaces from the beginning and end of country names. We also checked that the amounts in the `price` column were numeric and nonnegative. We grouped the records by country and found the count, total, and largest recorded fine. For the average, we divided the total by the count.

We ranked all 29 countries before choosing which ones to display. A country qualified if it was in the top seven by count or total. Eleven countries met that requirement. We saved the results for all 29 countries in `country_ranks.csv` so that both visualizations could use the same rankings.

## The Insight

In the 2018–2020 Kaggle data, Spain led by count with **171 fines**, Italy led by total with **€69,692,601**, and the United Kingdom led with an average of **€5,567,625 per fine**. The UK went from joint 16th by count to fourth by total to first by average fine.

## Static vs. Animated

| Static Altair chart | D3 animation paused at 18 seconds |
| --- | --- |
| ![All three rankings with Spain, Italy and the UK emphasized](images/altair.png) | ![The UK dot moving upward through the lines for France, Germany and Italy](images/uk.png) |

*Figure 1. The static chart shows all three rankings at once. The D3 animation highlights the UK as it moves from fourth place toward first.*

In the first figure, the static view gives all three results immediately, while the animation draws attention to the UK as it moves from left to right. The static chart gives the viewer a chance to find the pattern with layered lines, country labels, and ranks. You can see how Spain has 171 fines compared to Italy’s 33, and then compare their totals of €9.55 million and €69.69 million. This lets you stop at each part of the graph and see how a country’s position compares to its previous ranking.

The static graph is better when you want information right away or want to look for a specific comparison. However, it is harder in the static image to see which countries change places along the way. When you want to trace the UK from the bottom left and follow its path toward the middle, there are many intersecting paths in a small area. The viewer also has to look at the different countries and follow how they moved as well.

| Italy highlighted at 8 seconds | UK selected at 20 seconds |
| --- | --- |
| ![Italy moves up as Spain moves down toward seventh place](images/italy.png) | ![The selected UK path connects ranks 16, 4 and 1 while the other paths fade](images/finish.png) |

*Figure 2. The animation first highlights Italy’s rise. Selecting the UK lets viewers follow its entire path across the three columns.*

During playback, the focus moves away from Italy and shifts to the UK. The animation gives the viewer a single moving point to follow. At the start, Spain takes up the top position, but as the chart moves toward total euros, Italy’s line moves up while Spain’s goes down. Lastly, viewers can see that the UK, which started off with the fewest fines among the 11 displayed countries, crosses the paths of the previous front-runners, France, Germany, and Italy, and moves toward the top.

We could examine this move by looking at the data itself. British Airways and Marriott International accounted for €22,046,000 and €20,450,000 respectively. Together, these two cases accounted for about 95.4% of the UK’s total fine amount. France had a similar concentration with a €50 million Google fine. However, dividing France’s total by its ten records gave it a smaller average than the UK’s.

We would use the animation to present that reversal and the static chart to check the amounts afterward. The animation helps viewers follow how the UK gets from one position to another, while the individual case records help explain why its ranking changes.

## Design Decisions

We adapted D3’s *Slope Chart* example from Observable. The horizontal axis represents the three measures in the order we chose to show them. The vertical position represents the order of the countries we chose to display, with the highest rank at the very top.

We printed the overall rank next to each country’s name because we eliminated the gaps between the displayed countries. For instance, Sweden appeared in eighth place, while the next two countries, Austria and France, were tied for 14th. The labels help show the viewer how many rankings are missing.

Each country has its own color across the chart, and that color stays the same wherever the country moves. We felt that rank would be a poor key since several countries share a rank. We used `d => d.country` as the key because the processed data has one row per country. This allows the same circle to represent a country throughout the animation.

At normal speed, the total playback time is 27 seconds. The first four seconds give viewers time to look at the initial rankings. Each move between measures takes six seconds, which lets viewers take in the different labels and follow the changes. Finally, the animation spends the last six seconds retracing the paths to the beginning.

We chose linear easing to let the slider move at a steady pace. Viewers can pause the animation or drag the slider back to a crossing they missed. They can also select a country to fade the other paths and make that country easier to follow.

## Limitations

The biggest limitation was how easily a large penalty could change the average. The median UK fine was just €230,000, while it was €325,000 for France. This reverses their order again. The UK’s first-place average tells us little about how much a typical fine in the UK actually was. We could add a median option, but displaying another column might make the visualization harder to read.

We also cannot be confident that every zero represents a zero-euro penalty. When we exclude the nine zero entries across the dataset, the UK’s average changes to €6,363,000 across its seven remaining records. The dataset also does not tell us whether countries with more recorded fines had more actual privacy violations.

Lastly, the dots travel through positions that do not have a measured value. The UK and France lines, for instance, pass one another, but the crossing does not represent a specific date or time interval. Their order changes because we switch from total fines to average fines.

A follow-up could be to ask viewers to identify which countries the UK passes, then separately ask them to compare two amounts. Testing those tasks with both charts would help us determine when animation is more effective than a static visualization.

## References

- [D3 Slope Chart](https://observablehq.com/@d3/slope-chart)
- [D3 Mobile Patent Suits](https://observablehq.com/@d3/mobile-patent-suits)
- [D3 Bar Chart Transitions](https://observablehq.com/@d3/sortable-bar-chart)

