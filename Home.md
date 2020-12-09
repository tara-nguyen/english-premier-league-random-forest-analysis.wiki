# Analysis of Match Statistics and Team Performances in the Premier League From Season 2015/16 to Season 2019/20

### Author and Project Information

- AUTHOR: [**TARA NGUYEN**](https://www.linkedin.com/in/nguyenthuyanh/)
- Final project for the course *Introduction to Data Science* at UCLA Extension
- Completed in December 2020

### Contents

- [Introduction](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki#introduction)
  - [The Premier League](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki#the-premier-league)
  - [The Current Project: Research Questions and Hypotheses](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki#the-current-project-research-questions-and-hypotheses)
- [Data Wrangling](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/2.-Data-Wrangling)
  - [Data Set (Before Data Cleaning)](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/2.-Data-Wrangling#data-set-before-data-cleaning)
  - [Data Import and Cleaning](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/2.-Data-Wrangling#data-import-and-cleaning)
- [Exploratory Data Analysis](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/3.-Exploratory-Data-Analysis)
  - [Match Statistics](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/3.-Exploratory-Data-Analysis#match-statistics)
  - [Team Performances](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/3.-Exploratory-Data-Analysis#team-performances)
- [Classification of Full-Time Results Using Random Forests](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests)
  - [Steps in the Modeling Process](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests#steps-in-the-modeling-process)
  - [Model Results and Using the Model to Classify Full-Time Results in the Test Set](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests#model-results-and-using-the-model-to-classify-full-time-results-in-the-test-set)
  - [Fine-Tuning the Model by Varying the Number of Variables Tried at Each Split](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests#fine-tuning-the-model-by-varying-the-number-of-variables-tried-at-each-split)
  - [Variable Importance](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests#variable-importance)
  - [Partial Dependence Plots](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/4.-Classification-of-Full-Time-Results-Using-Random-Forests#partial-dependence-plots)
- [Conclusions and Final Thoughts](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/5.-Conclusions-and-Final-Thoughts)
  - [Which Statistics Are the Most Predictive of Match Results?](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/5.-Conclusions-and-Final-Thoughts#which-statistics-are-the-most-predictive-of-match-results)
  - [Home Advantage](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/5.-Conclusions-and-Final-Thoughts#home-advantage)

---

# Introduction

Soccer (or football), one of the most popular sports in the world, is well beloved for its excitement, competitiveness, and unpredictability. For long-time soccer fans like myself, a weekend with at least a soccer match to watch can be much more enjoyable than a weekend without. Personally, I love soccer not just because it is fun, but also because it allows me to experience a wide range of emotions, some of which I do not get to experience every day: joy when my favorite team (Liverpool) score, disappointment when they concede a goal, delight when they play well and win a match, anger when they play poorly and lose, anxiety when there are only a few minutes left in a tight match, and euphoria when they accomplish the seemingly unthinkable (like when they made [one of the greatest comebacks ever against Barcelona in the Champions League](https://www.youtube.com/watch?v=Ik-DhHJM8eo)).

## The Premier League

Most (if not all) soccer fans closely follow at least one of the many club-level competitions, from national leagues like the [English Premier League](https://www.premierleague.com/) (EPL) and the [La Liga](https://www.laliga.com/en-GB), to international tournaments like the [Champions League](https://www.uefa.com/uefachampionsleague/). Among them, the EPL, the top level of competition in English soccer, is one of the most popular and most competitive events not just in soccer but also in sports in general. Each season typically lasts from mid-August to mid-May (with the exception of the 2019/20 season, which was postponed for three months due to COVID-19). Each season, 20 teams compete for the trophy and the champions medals. Teams finishing the top 4 will automatically qualify for the next season of the Champions League (one of the most prestigious soccer tournaments in the world), whereas teams finishing in the bottom 3 will be relegated (i.e., they are no longer eligible to play in the next EPL season).

There is almost always a lot of discussion (sometimes even [heated debates](https://www.youtube.com/watch?v=iJTC3oTa-Aw)) on an EPL match both before the match begins and after it ends. Pundits, fans, and the general audience alike attempt to predict the outcome of the match, and afterward analyze what happened in the match. Pundits especially look at match statistics to explain the result, to assess whether a team played well or poorly, and to offer opinions on areas on which the team should maintain or improve. Typical match statistics include number of goals scored by each team, result at half-time, team formations, number of passes and passing accuracy, number of shots and shooting accuracy, goalkeepers' performances, number of defensive plays (e.g., tackles, interceptions, clearances), number of fouls committed, etc. Such statistics served as the data in the current project.

## The Current Project: Research Questions and Hypotheses

I analyzed match statistics in the EPL from the 2015/16 season to the 2019/20 season in order to answer the main research question:

### Which Statistics Are the Most Predictive of Match Results?

Because the result of a match is based on the number of goals each team score, naturally such statistics should be the most predictive. Other statistics were also expected to affect match results, such as which team scored first, how much possession of the ball each team had, and what the goal difference at half-time was.

### Other Questions Answered Along the Way

**Is there really a home advantage (i.e., the phenomenon where the home team perform better than the away/visiting team)? If so, which statistics display it the most clearly?** This phenomenon is well-known and well-researched in [sports like baseball](https://bleacherreport.com/articles/1803416-is-home-field-advantage-as-important-in-baseball-as-other-major-sports), but not so much in soccer. I expected that there should be some degree of home advantage in the EPL. A good piece of evidence for it would be a higher probability that the home team win after conceding first and/or after trailing at half-time, compared to such a probability for the away team.

**Across the 5 seasons covered in the dataset, which team formation was the most/least effective against which formation?** There are a wide range of [formations](https://en.wikipedia.org/wiki/Formation_(association_football)) used in soccer, each of which has several variations. Most teams change their formations from match to match (sometimes even during a match), depending on the availability and strength of their current squads and on who their opponents are. Therefore it is hard for a non-pundit like myself to tell which formation would be the most/least effective.

**Which matches were the most/least eventful?** The answers to these two questions are just as unpredictable as soccer itself. Sometimes you think a match will be boring and not worth watching but it turns out to be exciting and/or eventful; other times the reverse happens. That is what makes soccer so fun.

**Which team had the best/worst performance record across all 5 seasons?** In the past decade in the EPL, a small subset of teams collectively known as ["The Big Six"](https://www.radiotimes.com/news/sport/football/2020-10-13/premier-league-big-6/) have been dominating in (on-the-pitch) performance (as well as in off-the-pitch power and influence), so I expected these teams to have the best records in most match statistics. On the contrary, the teams that were relegated in each of the 5 seasons should have the worst records.

---

Next: [Data Wrangling](https://github.com/tara-nguyen/english-premier-league-random-forest-analysis/wiki/2.-Data-Wrangling)