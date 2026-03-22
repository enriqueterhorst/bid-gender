ID: 1859 | Gender Bias and Intersectionality in Large Language Models: A Standardized Benchmark for Measuring Algorithmic Bias in Hiring AI Systems for Latin America and the Caribbean
Comments advisor 1:
1.	Internal validity and contextualization 
Concern about the tension between the Colombian context used in the examples and the study’s broader regional ambition. Clarification is needed on how generalizable the results are to other countries, whether the benchmark can be adapted by changing inputs (e.g., prompts), or whether deeper methodological adjustments would be required for other national contexts.
2.	Pilot in Portuguese vs. main experiment in Spanish
Request for clearer explanation of the role of the Portuguese-language pilot. It was not entirely clear what the pilot evaluates, when it ends and the main experiment begins, and how the pilot differs methodologically from the Spanish-language experiment.
3.	Scope of the study: candidate selection vs. other AI uses
Observation that the presentation seemed to focus mainly on candidate selection in hiring, while the proposal mentions broader applications of AI in human resources (e.g., evaluation, recommendations, sentiment analysis, or task-related decisions). Clarification is needed on which domains will be included in the experiment.
4.	Clarity on outcome variables
Suggestion to provide a clearer and more structured list of the tasks evaluated, the outcome variables associated with each task, and how those metrics will be interpreted from a bias and equity perspective.
5.	Identification strategy (IV vs. RCT)
Question about the use of instrumental variables. Since the design appears to be a randomized experiment with AI models, it was unclear why a reduced-form or IV approach would be necessary, what exactly would be instrumented, and what the IV strategy adds relative to a standard RCT.
6.	Bias mitigation strategies
Request for more detail on the mitigation strategies mentioned in the proposal. In particular, clarification on what types of mitigation will be tested, whether they rely on randomization, and how the study will evaluate whether these strategies effectively reduce bias.



7. Study registration
Question about where the study will be registered, and whether the registration will take place only in computer science repositories or also in platforms more commonly used in economics or social sciences.

Comments advisor 2:
The advisor noted that the study appears very interesting and solid, and that it aligns well with the tradition of algorithmic audit studies.
1.	Risk of confusing bias with occupational segregation
Concern that the choice of job positions used in the prompts may lead to results that reflect existing labor market patterns rather than algorithmic bias. Labor markets in Latin America are highly segregated by gender, and if the evaluation focuses on typically feminized occupations (e.g., nursing) or typically masculinized occupations (e.g., software development), the results may simply reproduce patterns already present in the training data. In that case, the study could risk “rediscovering” labor market segregation rather than identifying bias inherent to the models.
2.	Importance of prompt design
Suggestion to pay particular attention to the design of the prompts, as small changes in wording can significantly affect the results. The validity of the findings depends on prompts that allow the analysis to generalize beyond very specific cases. One approach could be to systematically vary job types—feminized, masculinized, and neutral—and analyze results both within and across occupational categories.
3.	Interpretation of findings
Question about what can ultimately be learned from the study if the results depend heavily on the specific prompts used. This raises the importance of ensuring that the experimental design allows for conclusions about the general behavior of the models rather than results that apply only to a narrow set of scenarios.
4.	Comparison with regional models
Suggestion to consider including LATAMGPT or other models trained specifically for the region. This could allow the study to assess whether regional models behave differently from global models and whether they capture the social and cultural context of Latin America more effectively.
5.	Clarification of experimental design and interpretation
Suggestion to further elaborate, both theoretically and empirically, on several elements of the experimental design. In particular, additional clarification would be useful on 1) the construction of job resumes and how they will signal the characteristics that will be manipulated, 2) which occupations/jobs will be tested (eg, male or female dominated, high vs low skill occupations, etc.), 3) which LLM prompts will be used, and 4) how results will be interpreted and evaluated against the existing literature on gender discrimination in hiring (from Becker onwards).

Comments advisor 3:
1.	Care responsibilities as a dimension of intersectionality
Question about whether the study considers incorporating care responsibilities, such as marital status, parenthood, or having children, as an additional dimension of intersectionality, beyond gender, age, and ethnicity. Evidence from real recruitment processes suggests that women with children or greater caregiving responsibilities are often penalized, while married men may sometimes be favored. Since language models are trained on historical data, these patterns may also be reproduced in AI systems. Clarification would be helpful on whether the design could include these variables in synthetic résumés or test whether models systematically prioritize profiles of women without children over those with children.
2.	Additional intersectionality variables
Question about whether the study plans to include other intersectional characteristics beyond those already mentioned. Whether variables related to caregiving responsibilities or similar dimensions could be incorporated into the experimental design.
3.	Design of prompts and job tasks
Question about how the prompts will be written for each type of job. Whether the tasks will be tailored to the characteristics of the specific country and whether the study will use real information on skills or task descriptions from actual jobs (for example, extracted from job platforms).
4.	Geographic dimension of intersectionality
Question about whether the study will consider including place of residence within each country, or even within cities.


