## 1 Download Citation Data
From Kaggle website: https://www.kaggle.com/cityofLA/los-angeles-parking-citations
Zip file 275 MB  
  
Metadata on dataset: https://data.lacity.org/A-Well-Run-City/Parking-Citations/wjz9-h9np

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

## 4 Explorer: Meter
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

#### Meter: Violation Type
With the subset of the data, checked the violation type with the following results:
* PREFERENTIAL PARKING -> 49379
* PREF PARKING -> 195
* OVNIGHT PRK W/OUT PE -> 83
* OVERNIGHT PARKING -> 2
* 5204 -> 1                      1
  
Article on Preferential Parking: https://www.kcet.org/agenda/whats-the-story-behind-las-preferential-parking-districts

_Conclusion_  
Does not appear that the "Meter ID" can be used to determine that a meter was there. The "Marked Time" looks to be NULL and the violation type is "Preferential parking" which is parking permits for residents.   
  
Have to determine a different method to get records just for meters.

## 5 Explorer: Get Valid Meters 
Attempt other approaches to get at the meters as meter ID and location do not return meters.

#### Meter: Violation Code
The 'Violation Description' of "METER EXP." with the 'Violation code' of "88.13B+" appears to be a way to filter the data just for parking meters.

Created dataframe where the 'Violation code' that had 1,620,587 records.

#### Summary of Meter ID with subset of violation code
Appears that using the violation code provides a method to filter for meters. 
* WP8204 -> 2686
* V27610 -> 2296
* WP8202 -> 1689
* V6125 -> 1688
* V6128 -> 1648

#### Unique values on location
The location appears to be similar; different but that could be data entry issues; unique values for meter "WP8204":
* 20 WASHINGTON BLVD E -> 2578
* 16 WASHINGTON BLVD E -> 96
* 22 WASHINGTON BLVD E -> 57
* 14 WASHINGTON BLVD E -> 34
* 15 WASHINGTON BLVD E -> 1
* 18 WASHINGTON BLVD E -> 1
* 23 WASHINGTON BLVD E -> 1

#### Summaries other columns for individual meter (top 5)
"Make"
* TOYT -> 386
* FORD -> 296
* CHEV -> 244
* NISS -> 230
* HOND ->180

"Color"
* BK -> 671
* WT -> 550
* GY -> 528
* SL -> 408
* BL -> 222

## 6 Explorer Agency Data
PDF contains information on the different agencies.  Potentially subset the data to a single agency.

#### Hollywood
Create a dataframe of just Hollywood; agency code 4.  Had 28,309 records.

#### Hollywood: Meters
Found that there were only 78 records that had violation code for expired meter.



## Ideas
#### Top Meters
Prepare the data to have summarized information of the 250 top meters.  The summarized information for the charts could include:
* Day of week (calculate from date column)
* Time of day 
* Color of cars 
* Types of cars

#### Top Meters by DOT
Filter the data by the DOT agencies and then get the top filters for them (same as above). Able to create interesting filter D3 control.  For example, there are 7 DOT agencies; able to create "square" map to allow the user to filter by these agencies.  Don't have to use map control; just use shapes that look like the correct location; like the election 2016 website.














