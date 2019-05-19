## 1 Download Citation Data
From Kaggle website: https://www.kaggle.com/cityofLA/los-angeles-parking-citations
Zip file 275 MB

## 2 Unzip data
Zip file contains three files:  
A parking-citations.csv 1.3 GB  
B socrata_metadat.json  
C LADOT-Xeroc Crib Sheet Agency Codes 12-31-2015.PDF . 
  
/Users/thefixermac/Development_Data/Workshop/DataScience_Project_3/los-angeles-parking-citations

## 3 Explorer with Pandas
Able to load data into Pandas dataframe, took 30 seconds, and found the following:  
Row count: 9,389,057  
Columns: 19

'Ticket number', 'Issue Date', 'Issue time', 'Meter Id', 'Marked Time', 'RP State Plate',  'Plate Expiry Date',  'VIN',  'Make',  'Body Style',  'Color',  'Location',  'Route',  'Agency',  'Violation code',  'Violation', 'Description', 'Fine amount', 'Latitude', 'Longitude'

#### Meter - Count
Idea to just create dashboard of the meters.  There are 38,003 unique meter ids within dataset.

#### Meter - Top 1,000
First few records:
* 37 -> 49660
* 51 -> 32652
* 53 -> 32605 

Potential issue that the values with the "Meter id", not unique.  The value of "37" does not seem unique.   
A Created dataframe with only records with "Meter ID" of "37". Had 49,660 records contained within.  
B Got the count of the unique values based on the "Location".  
* 7000 HAWTHORN AVE -> 3956
* 1665 SYCAMORE AVE N -> 2338
* 1600 ORANGE DR N -> 2109








