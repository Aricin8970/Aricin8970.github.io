---
layout: page
title: STAT 3110 Final Project: Religious Beliefs & Happiness"
permalink: /projects/finalProject/
categories: [Statistics, Final Project]
---

**A statisitcal exercise finding correlation between religious Beliefs and Happiness**
I’m incredibly religious and this is actually the same question I used for my final project in Psychology Lab so I had a bit of a head start. The main question driving my final project was **Is there a positive correlation between the strength of religious
beliefs/affiliation and overall happiness?**
To make sure this was accurate I was only focusing on the necessary variables. I controlled for service attendance, physical health, marriage, and 
socio-demographic factors. The data I used was the 2024 General Social Survey (GSS) collected by NORC at the University of Chicago and the key variables included self-reported general happiness,
strength of religious affiliation (How involved they were), service attendance, and things like
health, marital status, income, age, education, and sex were all considered and/or
controlled.
The method used was Ordered Logistic Regression because happiness is measured
across three naturally ranked tiers without guaranteed equal spacing between categories.
Treating happiness as a continuous number doesn’t work as well (and it pretty subjective
when something like happiness is already subjective), but this model estimates a single
proportional odds ratio for each variable, showing how stronger religious affiliation shifts
the odds of falling into a higher happiness tier while holding all other factors constant.
Contrary to what I discovered on my Psychology Lab Research Project, I found that
stronger religious affiliation is significantly correlated with higher happiness after
controlling for all the other mentioned variables, suggesting a meaningful positive
relationship between religious commitment and subjective wellbeing. As explained on the
poster, holding all other variables constant, the predicted probability of being "Very happy"
doubles from 22% (no affiliation) to 44% (strong affiliation), while "Not too happy" drops
from 20% to 10%. I also created a confusion matrix that shows 76.4% overall classification
accuracy (1,132 of 1,482 cases), with errors occurring mostly between adjacent tiers
("Pretty happy" vs. "Very happy").
There are a couple limitations to the project however and one of them is that the
data set is a survey, which means some subjectivity right from the jump. Of course, the
results demonstrate correlation, not causation as there are many other uncounted
variables that could influence the results and assuming religious automatically means
happiness every single time may be misleading. However, the evidence is conclusively in
favor that religious affiliation correlates to higher levels of happiness.


## Dataset
- Source: https://catalog.data.gov/dataset/safe-drinking-water-information-system-sdwis
- Description: [This dataset covers around 160,000 public water systems all around the U.S. and it included monitoring, enforcement, and violation data that was collected by states and then reported to the EPA.]

## Full Essay & Code
- [Click here to read the full essay (PDF)](/assets/files/finalprojectwriteup.pdf)
- [Juypter Notebook Code](/assets/files/DS_Studio_2_Project_3-1.html)

## Results
![Water Violation Poster](/assets/files/Screenshot091634.png)
