This document strives to be the "master vocabulary" for unambiguously describing terminology used by both the Red Cross and the CBS Development team to describe the concepts and terms relevant to the implementation of CBS.
Modeled on Eric Evans Domain Driven Design - see also [UbiquitousLanguage in Martin Fowlers bliki](https://martinfowler.com/bliki/UbiquitousLanguage.html)  

***RCRC***
Acronym: Red Cross Red Crescent. Refers to a non-specified RCRC National Society or multiple National Societies. 


**CBS Project**   
This describes one RCRC entry into an area of CBS operations. It has alternatively been described as "a deployment", "an emergency operation", "a project". It is one operation by the red cross, limited by geography and time. For the CBS solution, there must be support for creating a new CBS project and configure it with relevant information, which includes but is not limited to:  
* User rights assignment:
  * Data Collector
  * Data Validator
  * Data Manager
  * Data Coordinator
  * Data Consumer  
  * System Admin
* Define / select subset of **Health Risks** to monitor/report on
* ...


***Health Risk***   
Describes one type of health risk being reported by a red cross volunteer. This COULD be a disease, but quite often it is a symptom (e.g. diarrhoea). There is also a catch-all "Unusual event" (which was used quite a lot by volunteers in the aftermath of an earthquake). Currently the Red Cross use around 50-60 different types of health risks. This list must be expandable e.g. Zika is fairly recent).  

***Case Report***   
A volunteer sends in a case report which contains a health event identifier, along with supplementary data. There are two different variants of a case report. **Single Case Report** reports on one individual case, while an **Aggregate Case Report** reports on a number of people with the same symptoms/situation. 

Single Case Report will include: Health Risk (List), Sex (Male or Female), and Age (Under 5 or Over 5)

 [Number] # [Number] # [Number] (two hash - single event #44 )

|Health Risk |Sex | age |
| ---- | ---- | ----|
| 3| 1 | 1|
| 4| 1 | 2|
| 5| 2 | 1|
| 6| 2 | 2|

Health Risk is defined by Health Risk UID in Health Risk database #33 
Sex is defined as Male =1, Female =2
Age is defined as <5 =1, >5=2

Aggregated Case Report is an expanded Single Case Report that includes Health Risk and intersection of Sex (Male and Female) and Age (Under 5 and Over 5).

An Aggregate Case Report will include the number of individuals along with gender and age bracket(?). Age can be an approximation. Currently the most important age distinction is <5 years vs >5 years. The list of attributes may expand in the future (case in point - Zika might make it relevant to provide information on pregnancy).

[Number] # [Number] # [Number] # [Number] # [Number] (four hash - aggregate event #46)

| Event | Male<5 | Male>5 | Female<5 | Female>5 |
| ---- | ---- | ---- | ---- | ---- |
| 3 | 1 | 0 | 0 | 0 |
| 4 | 0 | 1 | 0 | 0 |
| 5 | 0 | 0 | 1 | 0 |
| 6 | 0 | 0 | 0 | 1 |