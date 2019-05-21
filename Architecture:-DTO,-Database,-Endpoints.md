# DTO
#### Agency
Metadata on individual agency that to be used with the agency/year filter.
* Name (string) display name of the agency
* ID (string) unique identifier of the agency
* SummaryCount (list)
  * Count (int) total number of parking citations for the year
  * Year (int) year that the total citations is for

#### AgencyDetails
Details for an individual agency for a specific year.
* ID (string) unique identifier for the agency the details are for
* Year (int) year for which the agency details are for
* SummaryDayOfWeek (List)
  * Day (string)
  * Count (int)
* SummaryHour (List)
  * Hour (string)
  * Count (int)
* Meters (list)
  * Address (string)
  * ID (string)
  * Count (int)
  * Latitude (number)
  * Longitude (number)

#### MeterDetails
Information on an individual meter.
* ID (string) unique identifier for the meter
* Year (int) year for which the details are valid for
* SummaryMake(list)
  * VehicleMake (string)
  * Count (int)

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
* AgencyID_FK (int)
* Count (int)
* Year (int)