Space Mining Insurance Pricing

Frequency-severity modeling and Monte Carlo simulation for four lines of space mining insurance.

Submitted in March 2026 to the Society of Actuaries (SOA) Research Institute's 2026 Student Research Case Study Challenge by The Blues, Whitman College's first team in the challenge. The 2026 challenge received 100 submissions from 65 universities in 19 countries.

The problem

Cosmic Quarry Mining Corporation, a fictional company, mines across several solar systems. We designed insurance for four of its risks and modeled what they could cost in a year:

Equipment failure
Cargo loss
Workers' compensation
Business interruption
Methods

The analysis uses about 450,000 policy records from the case study dataset, with 20% held out for testing.

Frequency: negative binomial GLMs with an exposure offset, fitted separately for each line.
Severity, first pass: lognormal models for equipment failure and business interruption. For cargo loss and workers' compensation, a lognormal or gamma body with a Pareto tail above the 95th percentile.
Severity, final: gamma GLMs with a log link, using risk drivers such as cargo type, cargo value, route risk, and equipment age.
Aggregate losses: a 10,000-trial Monte Carlo simulation with Poisson claim counts and gamma claim amounts, summarized by mean, standard deviation, P99 (VaR), and TVaR.
Results

Adding risk drivers fixed the largest severity error. The table shows actual / expected severity on the held-out data; 1.00 is a perfect match.

Line	First pass	GLM
Cargo loss	2.00	1.05
Workers' compensation	1.79	0.86
Business interruption	1.02	1.04
Equipment failure	0.99	1.00

Cargo loss drives the portfolio. It makes up about 94% of simulated average losses. Across all four lines, the simulated mean is $5.59 billion and the P99 is $7.07 billion. These totals cover the held-out claim records used in the simulation, not the full portfolio.

Limitations
The four lines are simulated independently and then added together. The report discusses correlated events such as solar storms, but these notebooks do not model them.
The report describes how premiums and capital would be set. It does not give final premium or capital amounts.
Correction to the report: its text names equipment failure and business interruption as the largest exposures. The simulation output shows that cargo loss is the largest.
Repository
File	Contents
Exploratory Analysis.ipynb	Claim distributions, correlation checks, and model selection
3_building_models ().ipynb	Frequency and severity models, validation, simulation, and risk drivers
cleaned_datasets-.../cleaned_datasets/	Frequency and severity data for each line (Excel)

The notebooks can be read on GitHub with their saved outputs, which are the source of the results above. They do not yet run from start to finish as uploaded:

The modeling notebook imports EDA.py, a script version of the exploratory notebook that is not included here.
The uploaded data still has some corrupted labels (for example, Zeta_???5794) and out-of-range values, so it is not the final cleaned version.
The workers' compensation line is named differently in the frequency and severity data, which stops the simulation step.

Tools: Python (pandas, statsmodels, SciPy, scikit-learn, Matplotlib, seaborn) and Google Colab. Cursor AI assisted with coding, and ChatGPT helped identify secondary sources.

Team
Chris Levy Remesha Ngabo, founder and lead. Founded the team at a college with no actuarial program and recruited its members. Directed the project schedule and team reviews, collaborated on the frequency-severity framework, co-authored the report, and published this repository.
Dia Dana, modeling. Led the modeling and simulation code, including the Monte Carlo simulation of aggregate losses.
Ali Abbaka, report. Co-authored the report, kept it clear and well organized, and coordinated meetings.

Thank you to Dia and Ali for their dedication throughout the project.
