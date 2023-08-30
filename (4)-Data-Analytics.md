# Hour-By-Hour Work
To start, I list below a short synopsis of my work broken down into hourly increments:
1. Brainstorm what I want to do with my data, what ideas I have on / what features to look at
2. Research different features / tools available (watched/skimmed some kibana, aurora, R, data analysis resources).
3. Decided I wanted to focus more on seeing what correlations exist within my dataset. **Finding the most salient correlations** is actually quite a big challenge considering the varying categorical vs. numerical natures of my variables. Went down some helpful rabbit holes on different kinds of correlation algorithms and different ways/code that display correlational data.
4. Troubleshoot error with CRAN mirrors and Rtools, I didn't set up R properly
5. Basic R tutorial
6. Basic R tutorial
7. Basic R tutorial
8. Basic R tutorial
9. Try out basic R analyses first ([see code](https://github.com/tianningchen/stu-db/blob/main/m4_testCorrs.R))
10. Try out basic R analyses first
11. Try out basic R analyses first
12. Try out basic R analyses first
13. Document cool findings + knowledge !!! (see below.) Rework my analysis plan.
14. Review correlation algorithm techniques and realized I need to narrow down my correlation investigations to a smaller subset of the data, decided on variables
15. Code/debug final correlograms ([see code](https://github.com/tianningchen/stu-db/blob/main/m4_finalCorrs.R))
16. Code/debug final correlograms
17. Documentation of this github repo/wiki
18. Documentation on this github repo/wiki

# Mindmapping & Decision-Making
I did some mindmapping on paper alongside research online. In order to really investigate the questions I had at the start of the project, I realized pretty quickly I would need a more flexible and analytical language. I couldn't keep using SQL alone and needed to dive into a language like R in order to really get more customized insights. 
<img width="400" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/5bb84274-6a80-44ea-a4c1-571858f585a8">

# Basic R Analyses
## SQL --> R
First thing I'd like to say is that it was really cool to see the ways that our database theoretical knowledge applied to the differently implemented languages of SQL and R. For example,
* Data Structures: table/relations vs. dataframe & matrix objects 
* Subqueries: SELECT columns FROM table WHERE row_condition vs. newTable <- oldTable[rowCondition, columnCondition]
* Aggregate Functions: COUNT(*), SUM(), AVG() vs. length(), str(), class()

## Playing Around in R
After doing two tutorials on R, I decided to start playing around by practicing small-scale versions of my bigger question--> instead of "what factors and outcomes are most entangled in a student's familial, academic, and social life?" I got the ball rolling questions like...

<br/>
"How much correlation is there between (self-reported) time studied and the final math grade outcome?" 
Below is an example graph I made using two different methods. I found that there really wasn't much correlation between grade and studytime, for example. A correlation value of only 0.09781969 !! <br/>
<img width="350" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/34e2fb95-0567-4bcf-994f-debf1916bc3a">
<img width="350" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/37c6db26-4c44-49ab-9ac1-dea941af75f6">


## Basic Comparisons in Correlation
Then I expanded this mini query to look at the grades for the first and second term to see how _those_ related to the final cumulative grade. This was also helpful for me to see a kind of baseline positive-control-ish on what the range of correlation values could look like. The [STHDA correlation matrix article](http://www.sthda.com/english/wiki/correlation-matrix-a-quick-start-guide-to-analyze-format-and-visualize-a-correlation-matrix-using-r-software) helped me see the process of applying an algorithm to a wider set of data. I also went down a bit of a rabbit hole trying to visualize this one :). It's a pretty shabby and inflexible display, so I need to research the better ggplot version <br/>
<img width="500" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/351f8207-3360-46e6-9eae-6b08f79c0a10">
<img width="200" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/df6fd439-67a6-40dc-a84c-a0f8df795c67">

## Customized Correlation Compare: Correlograms!
After researching a better ggplot method outlined by this [STHDA ggheatmap article](http://www.sthda.com/english/wiki/ggplot2-quick-correlation-matrix-heatmap-r-software-and-data-visualization), I was able to create a display more like the one I want to see for the future!!! I learned a lot by customizing this plot and tweaking variables for positioning, labels, layout, color, etc.
<br/>
<img width="500" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/496fe463-cda5-4202-ae30-e987c4c3ab97">

## Examining P-Value, too!
After learning the mechanics of this kind of display with ggplot, I also found another cool [STHDA corrplot article](http://www.sthda.com/english/wiki/visualize-correlation-matrix-using-correlogram), and ended up learning how to do it using another package!! Corrplot was really cool because the tutorial showed me how it could examine statistical significance simultaneously.
<br/>
<img width="381" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/b5a87010-1a64-4511-b12f-73eca6255e4a">

# Larger Scale Correlogram Ideas
I realized that even if I was able to combine multiple correlation analysis algorithms onto one heatmap/correlogram, it still wouldn't be good enough because even if I normalize the scales of the correlation output values, it's still doesn't make sense to compare the output of different algorithms. For example, say I have Pearson's -1 to 1 scores for the correlation between two numerical variables and then I have Cramer's V 0 to 1 scores for the correlation between categorical variables, even if I can make both of them on a scale from 0 to 1 (say I take the absolute value of Pearson's), it still wouldn't make sense to compare the actual numbers because the underlying mechanism for determining the score is entirely different. 
<br/>
I also realized there was a difference between the numeric scales of the variables. Some of them were valued from 1-5 based on the student's self-evaluation, but some of them were assigned 1-4 based on given categories where "numeric: 1 - <2 hours, 2 - 2 to 5 hours, 3 - 5 to 10 hours, or 4 - >10 hours" -- this made me worried. Does this mess up the correlation algorithm since it's based on its own scale?? When I included the two categories with the quantitative but not exact-same-numeric scale, however, I still had some interesting and sensical results. Also, I finally got some statistically significant results (p<0.10) which also made sense, too!!
<br/>
<img width="350" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/ffc94585-b990-4859-b550-2ccce6abe32c">
<img width="350" alt="image" src="https://github.com/tianningchen/stu-db/assets/129107225/2ba25c2b-0693-434b-bf01-33146a8cd844">
<br/>
Then, I decided to try going back to the data itself and standardizing the _values_ so that categorical variables could be turned into numerical ones. I'm not sure if this is acceptable practice either, but I wanted to see how it would go. However, I ran into a problem trying to change the values. At this point, I had been working on this for a while, so I've decided to pause here for now!!! I might come back later when I have time :)
<br/>


# References
> [Which correlation algorithm to use for which kinds of data](https://www.turintech.ai/four-methods-to-statistically-measure-your-data-correlation/) by TurinTech (python)
* [Correlation algorithms with more detail on process](https://machinelearningmastery.com/how-to-use-correlation-to-understand-the-relationship-between-variables/) by MachineLearningMastery (python)
* [Numerical vs. categorical algorithms](https://stats.stackexchange.com/questions/484299/how-to-check-the-correlation-between-categorical-and-numeric-independent-variabl) by StackExchange (R)
> [Great basic tutorial on correlation matrices](http://www.sthda.com/english/wiki/correlation-matrix-a-quick-start-guide-to-analyze-format-and-visualize-a-correlation-matrix-using-r-software) by STHDA (R)
* [Tutorial ggplot which might be a faster way to do corr matrices](http://www.sthda.com/english/wiki/ggplot2-quick-correlation-matrix-heatmap-r-software-and-data-visualization) by STHDA (R)
* [Youtube follow-along on heatmaps](https://www.youtube.com/watch?v=xerW2TvZHbQ&ab_channel=StatisticsGlobe) by Statistics Globe (R)
* [Correlogram with statistical significance](http://www.sthda.com/english/wiki/visualize-correlation-matrix-using-correlogram) by STHDA (R)
* [Another customization with statistical significance](https://towardsdatascience.com/customizable-correlation-plots-in-r-b1d2856a4b05) by TowardsDataScience (R)
* [Github code on Cramer’s V algorithm](https://github.com/Julien-Yacine/cramer_v_heatmap/blob/master/cramer_v_heatmap.R) by Julien Yacine  (R)
> [How to access a mysql database with code](https://pub.towardsai.net/data-vizualization-with-sql-a-brief-guide-4be81f02c5a0) by TowardsAI (Python)
* [MySQL and R](https://www.projectpro.io/recipes/connect-mysql-r) by Project Pro (R)
> [Good basic tutorial on R](https://www.youtube.com/watch?v=Sd6c5riLQfE&list=PLHfe4A2DV-b2XDFl-9ytrcmQVZ9NNOEQS&ab_channel=RfortheIntimidated) by DataCamp (R)
* [R Cookbook website](http://www.cookbook-r.com/)