## First Contact
The USR_ENTRANTS_NAME was intended to be the name of the researcher who was entering data.  You have uncovered a problem – an AOTA staff member entered her own name instead of the researcher’s name if she was assisting in data entry.  
Each researcher (USR_ENTRANTS_NAME) should have identified his/her institution (USR_INSTITUTION) and the one or more research projects that she/he was involved with (USR_PROJECT_TITLE).  For each research project, the researcher was asked to identify who was the principal investigator (USR_PRINCIPAL_INVESTIGATOR).  Often, the researcher will be the same as the principal investigator.  Sometimes, the principal investigator was someone else. 

###Research Project table: 

The profile_id should correspond to the USR_ENTRANTS_NAME, the researcher who entered the data. It appears that an AOTA staff member was entering info for some researchers and used her name rather than the name of the researcher.  
•	We analyzed the record set and noticed that profile IDs are missing for project IDs 364 through 445, excluding Project ids 365, 366, 393-407,409-410, 424-429, and 436. Would you be comfortable if we excluded the records with missing profile ids?
Yes, you can exclude them unless you want me to check back AOTA. 

For some of the records USR_FUNDING_DATE_END does not provide any values. Did we understand the data correctly that it means that the research project is on-going?
The project would have been ongoing at the time the data were entered.  The project may have been completed by now. 

•	We need to make sure that no erroneous data are present in the data set. We found possible double entry projects, such as: 
Yes, delete any projects with identical information. 

o	313 and 314, 
o	82 and 92 
o	24 and 99
o	80 and 90
o	76 and 88
o	78 and 86
o	75 and 89
o	79 and 85
o	77 and 87
o	81 and 91

Would it be appropriate to remove duplicates?
•	Would you agree to concentrate on geographical visualization relative to the US only? In this case one entry in London and one entry in Canada will be dropped from geospatial analysis & map
Yes, this makes sense for this database. 

•	In addition, would it be advisable to standardize Washington University & Washington University School of Medicine to Washington University?
Yes, this makes sense. 

•	Is it possible to get state codes and/or zip codes for the institutions for geocoding purposes?
I could have a grad student do this, but it would take a little time.  When would you need this? 

•	Please advise which columns should be applied to show research organized by total funding. Would total funding defined by USR_FED_FUNDING_AMT + USR_NIH_FUNDING_AMT suffice?
Yes, that makes sense.

### Researcher profile table:
- Please clarify the meaning of usr_underrepresented field.
This means the researcher self-reports as a member of an underrepresented group in research (likely by racial/ethnic groups as identified by NIH). 

-What is the nature of relationships between Research Project  and Researcher Profile? 
The intention would have been that each researcher (Researcher Profile #)  could have entered one or more research projects (Research Project #).  
Again, as I looked at this further the problem is that AOTA staff member entered her own name as the researcher (USR_ENTRANTS_NAME) instead of the actual researcher. 

We noticed that Indiana University has several profile ids associated with it. Does profile id depict the certain group at the educational institution?
There may be more than one researcher (USR_ENTRANTS_NAME) at each institution. 

- Would it be advisable to remove profile ID=73 since the institution is depicted as ’none’ ?
Yes

- What field(s) represent expertise areas of the researcher? Would diagnosis field be suitable for this role?
Yes, I would have to identify diagnosis as the most important field.  However, ages, practice settings, and ICF relation would be secondary ways to describe expertise. 

Overall:
- Please clarify AddDate fields throughout the dataset. What is significance of these fields?
I believe this is just the date when the info was added to the database. 

- In addition, please share your vision on dependencies between institutes and/or researchers in regards to missing institutes data.
I think if the institution info is missing, the researcher can probably be deleted.  The USR_ENTRANTS_NAME is fatally flawed so please use the USR_PRINCIPAL_INVESTIGATOR field instead.  This means the PROFILE_ID doesn’t have any meaning either. 

Thank you for your patience while I reviewed the powerpoint.  This powerpoint is a comprehensive summary of your team’s work and has extraordinary implications for creating asset maps in occupational therapy research.  There are only a few recommended edits to the powerpoint – see below.  

### Background
Your team could not have known this background, but the context is important in understanding my recommended edits.  The database was an initial attempt to track information on funded research in occupational therapy.  But the database is very incomplete.  Here are some of the reasons why it is incomplete

1)	To enter info on research projects, the investigator had to be a member of AOTA and use their membership log in.  

2)	The invitation to enter data in the database was sent to the occupational therapy program directors.  Many program directors may not have shared this with their researchers. 

3)	Some researchers were not working in occupational therapy departments and thus, may not have been aware of the database.  For example, we know of researchers who are conducting their occupational therapy related research within departments of gerontology or public health

4)	Since there was no public access to the database, I suspect many investigators viewed this as a lower priority in a busy professional life.  

5)	As you analyzed the data, we uncovered some other problems that will need to be addressed in future revisions to the database. 
The most important contribution of this visualization is to help us realize the POTENTIAL for this database as we seek to build research networks in occupational therapy.  Building research networks is a high priority for our profession. The outcome has certainly achieved this goal!!!

We will be having a conference call of our Scientific Advisory Council in the next month or two.  We would like to have this as a main agenda item on the call.  I am hopeful that your team would be available to present this powerpoint and be part of our discussions on how to move this project forward.  Could you kindly let us know if you are interested in participating?

##Comments on the PowerPoint presentation

### Topical Analysis - Slides 5-7

The Word Cloud provides an interesting visualization of research keywords.  The Keywords Network is particularly helpful as we seek to create research networks within the profession.  It affirms connections in areas I thought would be there and identified others networks that are a little surprising. This is part of our strategic plan so I can envision this being helpful as we identify logical starting points for this work. 

Our areas of inquiry are more broad than the predominant keywords depicted.  This highlights some challenges we have in our current database.  We can begin to ask why we have good records for some keywords, but are missing data for other important areas. 


### Geospatial Analysis - Slides 8-9

This visualization is helpful in seeing where our major research universities are.  Two things might improve the map.  

The exterior color representing the number of PIs at the institution is rather hard to see.  Is there another way to represent this information? 

I'm guessing the visualization would be more helpful if the timeline would be broken into two maps - for example, 1982-1999 and 2000-2016.  This way we would have a little better sense of more recent funding and projects. 

### Temporal Visualization - Slides - 10-12

Note that the funding from projects comes from both AOTF and other governmental and non-governmental sources. 

This visualization is extremely helpful (especially if the database was complete).  It depicts the change in our research priorities over time.  

### Burst Analysis - Slides 13-14

This analysis is a rich profile of the brevity and longevity of research projects.  It will provide valuable information to identify topics that should have a longer timeline and search for the continuity of research in the profession. 

### Bipartite Network map and Blondel Community Detection - Slides 15-17

This type of analysis will be the most helpful in creating networks of individuals PIs.  One question I would have of the users is whether the time period should go back to 1982.  It would depend on whether the interest is in identifying the nodes over time or whether the focus should be more current. 

### Cumulative Network of Agenda vs Diagnosis – Slides 18-27
These visualizations require some time to interpret.  The easiest ones to interpret of course are the ones with fewer years.   I wonder if the Agenda-Diagnosis visualization would be easier to interpret if the years were broken up by decade for example – 1982-1989, 1990-1999 and so on. 

### Comments for Tableau 

I am very grateful for all of your work on this project!  It is the important beginning of one of our strategic goals. I will be in touch as soon as a meeting of our scientific advisory council is set up.  I am guessing it will either be the end of May or end of June.   

Here is a brief summary

Name of Study Explorer
Could you rename it as Occupational Therapy Research Study Explorer (rather than AOTA)?  

Study Explorer

I can envision the Study Explorer as being a very useful tool!  We have a number of problems in the excel data OR in the visualization OR both, but that does not diminish the potential of this visualization.  I am going to point out the problems I was finding on the Study Explorer page, but see below in red for the types of questions that will be relevant for each tab of the visualization.   I have **** the tabs that I think will be the most useful in the future.  

Visualizing Research in Specific Categories

For example, if I was asked to identify occupational therapy research related to Diagnosis: Brain Injury in Age Bracket: Older Adults (age 65-79) I can see that there have been 8 projects entered.  Here are my questions:
1.	Is it possible to click on more than one category at a time?  For example, what if I wanted to identify Diagnosis: Brain Injury in Age Bracket: Older Adults (age 65-79) and Oldest Old (80+)?

2.	There are two Florida International University projects listed, but FIU is not seen on the map.  

Missing Institutions and Errors in Institutions for PI
1.	On the map, there are not geographic dots for all the institutions that are listed by the projects. 
 
2.	I noticed that quite a few of the Institution Names have ‘Null’ recorded.  Could this be the reason why there are few institutions on the map than I expected?  Could you check on this as I don’t remember this much missing data. 

3.	Some PIs have the incorrect institution identified.  Here are a couple of examples, but there are many more:

a.	1982 and 1983  PI: Carolyn Baum   Institution: Should be Washington University, not University of Pittsburgh

b.	1995  PI: Dorothy Edwards  Institution: Should be Washington University, not University of Pittsburgh

c.	2013  PI: Jan Stube  Institution:  University of North Dakota – is correctly identified in the list, but doesn’t show up on the map.

d.	2015   PI: Corey McGee    Institution: Should be University of Minnesota, not Null.  But I see the problem in the excel spreadsheet for this one – there was no institution information for this profile ID.  This same thing happened with a number of other projects. 

### Types of Questions that might be answered using the Visualizations
Study Explorer 
What institutions are doing research related to ____ and ____?
Could we build a research network related to _____ in the ____ part of the U.S.?

Study Year Diagnosis: What is the temporal progression of occupational therapy research by diagnosis? 

View Studies by Filter: What specific projects have been conducted related to ____ and ____? 

Diagnosis by Institution: For _____ institution, what are the predominant research focus areas by diagnosis? 

Study Year Age Diagnosis: 

For _____ diagnosis, what have been the research focus areas by age? 

For _____ diagnosis, what age groups have been studied over time? 

Age Brackets: What age brackets have the most occupational therapy research? 

Diagnosis: What diagnoses have the most occupational therapy research? 

Agenda: What types of research are most common in occupational therapy research? 

Study Year Age: How has the focus of research by age category changed over time? 

Study Listing: What projects have been conducted by different filters?

Study by Location: What are the overall number of projects in each institution? 

