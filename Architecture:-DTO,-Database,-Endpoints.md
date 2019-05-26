# DTO
#### Agency
Metadata on individual agency that to be used with the agency/year filter.
* name (string) display name of the agency
* id (string) unique identifier of the agency
* summarycount (list)
  * count (int) total number of parking citations for the year
  * year (int) year that the total citations is for

#### AgencyDetails
Details for an individual agency for a specific year.
* id (string) unique identifier for the agency the details are for
* year (int) year for which the agency details are for
* summarydayofweek (List)
  * day (string) Day of week; 0 Monday, 1 Tuesday, 2 Wednesday, 3 Thursday, 4 Friday, 5 Saturday, 6 Sunday
  * count (int)
* summaryhour (List)
  * hour (string)
  * count (int)
* meters (list)
  * location (string)
  * id (string)
  * count (int)
  * latitude (number)
  * longitude (number)

#### MeterDetails
Information on an individual meter.
* id (string) unique identifier for the meter
* year (int) year for which the details are valid for
* summarymake(list)
  * vehiclemake (string)
  * count (int)

# Rest Endpoint
#### getAgencies
Returns all of the agencies  
Accepts : nothing  
Returns : List - Agency 

#### getAgencyDetails
Returns the metadata for an individual agency for the year provided.  
Accepts : agencyID (string) unique identifier for the agency  
  year (int) year in which to get the details for  
Returns : list - AgencyDetails  
  
#### getMeterDetails
Returns the metadata for an individual meter for the year provided.  
Accepts : meterID (string) unique identifier for the meter to get data for
  year (int) year in which to get the details for  
Returns : list - MeterDetails . 

# Database Schema


#### Agency
* Name (string)
* AgencyID (int)

#### AgencySummary
* AgencySummary_PK (int, primary key)
* AgencyID_FK (int)
* Count (int)
* Year (int)

#### AgencyDayOfWeekSummary
* AgencyDayOfWeekSummary_PK (int, primary key)
* AgencyID_FK (int)
* Year (int)
* Dow (int) Day of week; 0 Monday, 1 Tuesday, 2 Wednesday, 3 Thursday, 4 Friday, 5 Saturday, 6 Sunday
* Count (int) number of records found for that day

#### AgencyTimeOfDaySummary
* AgencyTimeOfDaySummary_PK (int, primary key)
* AgencyID_FK (int)
* Year (int)
* Time (int) Time of day, valid range between 0 and 23.  Where 0 is 12:00 AM to 12:59 AM.
* Count (int) number of records for that time range

#### AgencyTopMeters
* AgencyTopMeters_PK (int, primary key)
* AgencyID_FK (int)
* MeterID (string)
* Year (int)
* Location (string)
* Latitude (float)
* Longitude (float)
* Count (int)

#### MeterDetails
* MeterDetails_PK (int, primary key)
* AgencyID_FK (int)
* MeterID (string) unique identifier for the meter
* Year (int) year for which the details are valid for
* SummaryMake(list)
* VehicleMake (string)
* Count (int)

