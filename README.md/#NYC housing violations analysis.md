#NYC housing violations analysis 

#Overview
This project analyzes NYC housing maintenance code violations from January 2021 to December 2025. It examines how violations are distributed across buildings and identifies properties with notably high violation counts, combining HPD data with building-specific data from the Primary Land Use Tax Lot Output (PLUTO). 

#Data Used - Sourced from NYC Open Data 
Primary Land Use Tax Lot Output (PLUTO) https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks/about_data
Housing Maintenance Code Violations (2021-2025) https://data.cityofnewyork.us/Housing-Development/Housing-Maintenance-Code-Violations/wvxf-dwi5/about_data
Merged using Borough-Block-Lot (BBL)

#Methodology 
I merged HPD and PLUTO datasets using BBL key, then calculated the total violations per building. Next, I ranked building by violation count to identify outliers and examined the most frequently cited property in detail. 

#Findings
Overall violations are broadly distributed across NYC buildings with the top 10 buildings accounting for around 1% of all violations. A small number of properties, such as Linden Plaza in East New York, record an extreme number of violations--over 10,000 which is double the second most cited property. I also found that Linden Plaza had the most B and C violations which are deemed hazardous and immediately hazardous respectively. 

