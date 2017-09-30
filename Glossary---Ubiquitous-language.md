This document strives to be the "master vocabulary" for unambiguously describing terminology used by both the Red Cross and the CBS Development team to describe the concepts and terms relevant to the implementation of CBS.
Modeled on Eric Evans Domain Driven Design - see also [UbiquitousLanguage in Martin Fowlers bliki](https://martinfowler.com/bliki/UbiquitousLanguage.html)  

**CBS Project** (term accepted by Anine)  
Ths describes one red cross entry into an area of operations. It has alternativel been described as "a deployment", "an emergency relief effort", "a project". It is one operation by the red cross, limited by geography and time. For the CBS solution, there must be support for creating a new CBS project and configure it with relevant information, which includes but is not limited to:  
* User rights assignment
* Define / select subset of **Health Events** to monitor/report on
* SMS Gateway configuration
* ...


***Health Risk*** (proposed. "event" has been used by RC personnel)  
Describes one type of health risk being reported by a red cross volunteer. This COULD be a disease, but quite often it is a symptom (e.g. diarrhoea). There is also a catch-all "Unusual event" (which was used quite a lot by volunteers in the aftermath of an earthquake). Currently the Red Cross use around 50-60 different types of health risks. This list must be expandable e.g. Zika is fairly recent).  

***Case Report*** (proposed. Used by Anine)  
A volunteer sends in a case report which contains a health event identifier, along with supplementary data. There are two different variants of a case report. **Single Case Report** reports on one individual case, while an **Aggregate Case Report** reports on a number of people with the same symptoms/situation. Typically a Single Case Report will include gender and age, or age bracket(?). An Aggregate Case Report will include the number of individuals along with gender and age bracket(?). Age can be an approximation. Currently the most important age distinction is <5 years vs >5 years. The list of attributes may expand in the future (case in point - Zika might make it relevant to provide information on pregnancy).