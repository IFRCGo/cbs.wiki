Richard: 

#1 

A general thought about the system. We currently have our volunteers texting the system when they are running low on credit. I then maintain this in a separate excel sheet, and text them back with recharge code. I wonder if this could/should be implemented in the system. Maybe volunteers could text "9999" (or "$"!)and then they would pop up in the system saying "you need to text this person a recharge code". It could even be done within the system, with the eagle texting back the recharge code (automatically!) if we "fed" the system with a bunch of recharge codes beforehand.

#2

one more thought: when we register data collectors, we should also register the network they use (ie telenor, movitel, vodacom). because different areas of different countries have better coverages with different providers. so when we text them a recharge code, we need to make sure we are texting them the code from the correct telecom provider

#3

Today's daily complaint :wink:

A. the column titles "Males ≥ 5" and "Females ≥ 5" are bad because they contain "≥". This is bad because:
1. People who are not so math-happy might not understand ,, ≥
2. ≥ is going to break some programs if we send the data to other people who want to feed it into their own systems

Proposal 1:
"Males_5_to_100", "Females_5_to_100", "Males_0_to_4", "Females_0_to_4"??

Proposal 2:
"Males_5_and_older", "Females_5_and_older", "Males_0_to_4", "Females_0_to_4"??

B. Column names shouldn't have any spaces in them. They should be replaced with underscores instead

C. The file names of the excel export are not very friendly to automatic sorting on my computer. It would be better if it had: YYMMDD in front of it. e.g. "190502-case-reports-2019-May-02.xlsx"



#4

the front end needs to be ****light*****
we have *great* internet here in mozambique (literally, the IT guys are doing an amazing job) but once you get away from base camp there can be issues. so literally every KB counts.
@karolikl this makes me think that maybe we should have an (additional) analytics page that is just tables, so that we can try to make the page load as small as possible. not for right now, but thoughts for the future.

it would be great if there was the option to load a super light analytics page that only contained HTML tables, no images, no frameworks... not sure if that is possible? (


#5

other general mozambique thoughts regarding the excel output. We need five more columns:
- "days old" (i.e. 0 for data received on the day of the export)
- "date" (i.e. no time)
- "year-week"
- "week"
- "Total"

this will let us create living documents that can directly use the new data, without needing much manipulation. Those 3 columns are the main pain points right now in mozambique.
