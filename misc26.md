**Where is the journalism (within reason)?**

**Stats**
Aside from LR and the basics we do etc. what should / could be covered?
- p-values and statistical significance
- confidence intervals

For notebook2 in statsmodels one: Sec 3 questions has True for Q3 and Q5; false 

READING
- Ellenberg, Jordan. Everyone is obese. *How not to be wrong*. 2014. p. 50-61. [Library hard copy]
*Very good introduction, although the digression on maths teaching (p. 56-8) can (should!) be ignored. Essentially it deals with a case of extrapolating beyond the data and assuming a linear (rather than curved) fit.*

- Hand, David. Statistical methods. *Statistics. A very short introduction*, p. 98-109. [Library online]
*Really nice overview that relates LR to adaptations and variants. Not great for a class that is focussing on just considering LR. Better for me (!)*

- Page, Scott E. Linear Models, *The Model Thinker*. Basic Books, NY, 2021, p. 83-94. [No]
*Interesting, but written for people with stats training I feel. And short. Avoid.*

- Spiegelhalter, David. Modelling relationships using regression. *The art of statistics*, 2021. p. 121-40. [Library online]
*Up to p. 132 is very good. You could stop there since then he moves on to multiple regression. Overall it's good but not at all essential*

- Wheelan, Charles. The miracle elixir; The mandatory warning label. *Naked statistics*, 2013. p. 185-224. [Library hard copy]

- Yates, Kit. Reading between the lines, *How to expect the unexpected*, Quercus, 2023, p. 221-67. [No]
*No. It's more a consideration of linear and -non-linear and variants, than a proper consideration of LR*


Still needed: prediction intervals, CI, evaluation summary from model, uncertainty

**Concepts covered**

Yes
- Python and pandas
- Descriptive statistics (inc basics)
- Correlation vs causation
- y = mx+c (including the intercept)

No
- Statistical charts (box plots, histograms)
- Hypothesis testing
- Note: we ignore Regression to the Mean (beyond perhaps etymology)

Week 11: Buzzfeed mostly

**PREPARATORY WORK**

Throw simple LR forward (from WS 10)
with perc_poor ~ perc_nocars + perc_students. 

Plus this multiple regression story breakdown
https://investigate.ai/ap-regression-unemployment/simple-regression-with-census-data-statsmodels-with-formulas/

And logistic regression from Soma
https://investigate.ai/regression/logistic-regression-quickstart/ 

Turn to ML in the context of investigating things.

Simple Machine Learning here of some kind?

- Notebook 5: Turnout 2026 Senedd election ~ Income or deprivation
Senedd results
https://stats.gov.wales/en-GB/topic/88/deprivation?page_number=1&page_size=20


- 

**CONTENT**
- Notebook 4: Brexit ~ multiple (n = 237)
- 

**JOURNALISM**

- 

**PRACTICE**
Can IMD scores classify into Reform-voting or non-Reform-voting?

- 

**HOMEWORK**

- 

**WORKSHOP**

- 

**RESOURCES**

- https://investigate.ai/regression/
- https://github.com/jstray/lede-algorithms (Week 3)
- https://journalistsresource.org/home/regression-analysis-primer-for-journalists/ (ok, but students don't need)
- https://medium.com/@mayaunnikrishnan95/use-of-linear-regression-in-data-journalism-examples-and-best-practices-9623b8f45c25 (good for ideas of application)
- https://www.gov.uk/government/publications/local-news-provision-and-local-public-service-performance/local-news-provision-and-local-public-service-performance#quantitative-findings

**Logistic regression**


**WORK**
Is a company more likely to break environmental regulation when it has a poor financial record. Input: financial performance either on a scale, or as a category from a threshold. 
Output: did the company offend or not (observed result in the training data).
Model: will take financial performance and return a probability the company will offend.
Note. This is what the food safety algorithm did: will it offend, and at which likelihood?

Note: we might look at the absences data (Asa, first assignment). For example: "More than half of FSM-eligible secondary pupils in Wales are persistently absent" (Asa). 