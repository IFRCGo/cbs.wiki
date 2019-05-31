# STATUS
- (2019-03-21) We have decided on which graphs/tables should be put in which pages. This is under the section `PAGES OF MULTIPLE GRAPHS`
- (2019-04-10) We have a react frontend displaying epidemiological data via charts and maps, and other indicators, but NOT according to the below specifications
- (2019-04-10) We have a backend API for retrieving case reports (aggregated on sex, age, and specifying time frame - daily/weekly) and data collector information.
- (2019-05-28) Reorganised most of the pages after discussion with Tine

# OVERVIEW OF ANALYTICS VIEWS
Here we will list the contents of various pages.

In general, we cannot show too much information at once. For example, it
is difficult to show multiple weeks of data, for multiple geographical
areas, for multiple health risks. It is much easier (and cleaner!) to
show 1 week of data, for 1 geographical area, for multiple health risks.

## Country overview, all health risks
![image](https://user-images.githubusercontent.com/1155078/58710933-ba598f80-83bd-11e9-9ff5-aa43342f8888.png)

This page is designed to show an overview of the country **right now**.

We will show:
* The presence of the project
  * Number of reports in totalt
  * Number of active data collectors (also specifying inactive)
  * A map showing the data collectors and their status
* Situation report
  * No. of cases per health risk per period
  * No of cases per healt risk per region for last 7 days (highlighting cells where there have been cases) 


## Health risk overview - all regions

## Health risk per region

# Old sketches and thoughts
[UXPin Page 1](https://preview.uxpin.com/6f7c2440d8ba5f7888d63932bbc82c4138712847#/pages/109294637/simulate/sitemap)
[UXPin Page 2](https://preview.uxpin.com/6f7c2440d8ba5f7888d63932bbc82c4138712847#/pages/109325305/simulate/sitemap)
[UXPin Page 3](https://preview.uxpin.com/6f7c2440d8ba5f7888d63932bbc82c4138712847#/pages/109327655/simulate/sitemap)

[index.md shows documentation before 2019-05-28 reorganisation](https://github.com/IFRCGo/cbs/blob/master/Documentation/Projects/Analytics/index.md)
[graphs.md highlights a number of older graphs that can be used as reference and inspiration](https://github.com/IFRCGo/cbs/blob/master/Documentation/Projects/Analytics/graphs.md)
[archive.md contains non-relevant information that is kept for historical reference](https://github.com/IFRCGo/cbs/blob/master/Documentation/Projects/Analytics/archive.md)
