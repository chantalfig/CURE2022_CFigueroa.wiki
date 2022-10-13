# Project 2. Impact of the number of citations on database long term availability 

## Research Aim: 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases. 

## Research Questions

1. How many databases have a very high number of citations (more than 100 citations), a medium range of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations? 

**Hypothesis**: (hint: What do you think is the range of citations for most databases?): Most citations have a medium range of citations (100 to 10 citations). 

**Methods**: Evaluate number of databases with high number of citations (more than 100) versus medium number (100 to 10 citations) versus low number (less than 10). 

**Potential visualizations**: bar graph and/or histogram

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago)?

**Hypothesis**:(hint: What is the category of databases that should have the most citations?): Databases with a very high number of citations (more than 100 citations) are older databases (published more than 10 years ago). 

**Methods**: Evaluate whether databases with a very high number of citations (more than 100 citations) are indeed older databases (published more than 10 years ago). 

**Potential visualizations**: box-plot or histogram 

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

**Hypothesis**: Databases with a high or medium number of citations are equally susceptible to be discontinued than databases with low or no citations. 

**Methods**: Evaluate whether databases with high or medium number of citations are indeed equally susceptible to be discontinued as databases with low or no citations. 

**Potential visualizations**: scatterplot?

## Dataset Description: 

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in WayBack Machine. 

## Variables included: 
- db_id: unique identifier for the database in JL_DB dataset 
- resource_name: Name of the database
- first_publications: Date of the first article publication of the database
- total_citations: Number of citations for the article(s) describing the database
- available_2022: TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year: If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine. 









