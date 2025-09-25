# Fiscal-deficit-and-GDP-Growth
"This project analyzes the relationship between fiscal deficit and economic growth in India (1970–2011) using Johansen's Cointegration Test and VECM. It examines long-term equilibrium and short-term dynamics, highlighting the role of capital formation and employment in transmitting fiscal effects to GDP growth."
📄 Abstract

This project examines the long- and short-term relationship between fiscal deficit and economic growth in India using annual data from 1970–2011. Employing Johansen Cointegration Test and Vector Error Correction Model (VECM), the study analyzes GDP growth, fiscal deficit, gross domestic capital formation, and employment.

Key Findings:

A 1% increase in fiscal deficit reduces GDP by 0.2165% (1970–2011).

Post-economic reforms (1992–2011), the impact intensified: a 1% fiscal deficit increase reduces GDP by 0.4152%.

Capital formation and employment positively influence GDP, while high fiscal deficits have long-term adverse effects.

Short-term dynamics (VECM) are statistically insignificant, indicating limited immediate adjustment.

📊 Objectives

Analyze the long-term relationship between fiscal deficit and economic growth in India.

Explore the short-term dynamics between fiscal deficit and economic growth.

📊 Data Source

Period: 1970–71 to 2011–12

Source: Reserve Bank of India Database on the Indian Economy

Variables: GDP, Fiscal Deficit (FISDEF), Gross Domestic Capital Formation (GDCF), Employment (EMPLM)

Price Adjustment: All variables in 2004–05 prices

Sub-periods for analysis: 1970–1991 and 1992–2011

📈 Methodology

Unit Root Test (ADF): Confirmed stationarity after first difference (I(1))

Johansen Cointegration Test: Found 1 cointegrating equation among variables

Long-Run Model (Log Form):

LGDP = β1 + β2 LFISDEFt + β3 LGDCFt + β4 LEMPLMt + µ


VECM (Short-Run Dynamics):

∆LGDPt = α1 + α2 ∆LFISDEFt-1 + α3 ∆LGDCFt-1 + α4 ∆LEMPLMt-1 + ECMt-1 + εt


Diagnostic Tests: Normality, serial correlation, and heteroskedasticity tests confirmed model robustness

📈 Results
Long-Term Elasticities
Regressor	Whole Period (1970–2011)	Sub-Period 1970–1991	Sub-Period 1992–2011
LFISDEF	-0.2165*	-0.0145	-0.4152*
LGDCF	-0.5656*	-0.8629*	-0.4246*
LEMPLM	1.0989*	0.7243	1.4642*
*Significant at 1% level			

Interpretation:

Fiscal deficit negatively affects GDP; effect intensified post-reforms.

Employment growth strongly supports GDP growth.

Capital formation shows negative elasticity, possibly reflecting inefficient allocation.

Short-Term Dynamics (VECM)

Error correction term and coefficients statistically insignificant

No strong short-term adjustment between fiscal deficit and GDP

Model passed all diagnostic tests (normality, serial correlation, heteroskedasticity)

📊 Key Conclusions

Fiscal deficits have a negative and significant long-term impact on GDP in India.

Effect is more pronounced after 1992 economic reforms.

Short-term impact is statistically insignificant, suggesting slow adjustment to disequilibrium.

Policy implication: persistent fiscal deficits may hinder sustainable economic growth; focus on productive public investment and fiscal discipline is critical.

🛠 Skills & Tools

Applied Econometrics: Cointegration analysis, VECM, impulse response, variance decomposition

Software: Python (Statsmodels, Pandas), R (optional)

Data Analysis & Visualization: Line plots, correlation analysis, dynamic response charts

GitHub: Repository management for project sharing
