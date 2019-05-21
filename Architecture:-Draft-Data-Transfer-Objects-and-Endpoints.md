## Draft 1: Data required for Dashboard -> One object per year
All of the data for the charts in a single object of Agency. There would be a list of these objects returned to the UI.  Have to fetch new list of agencies for a new year.

Agency
 - Name (string) display name of the DOT agency
 - Count (int) total records
 - Year (int) year that this object represents
 - SummaryDayOfWeek (List)
   - Day (string)
   - Count (int)
 - SummaryHour (List)
   - Hour (string)
   - Count (int)
 - Meters (list)
   - Address (string)
   - ID (string)
   - Count (int)
   - Latitude (number)
   - Longitude (number)
   - SummaryMake (list)
     - VehicleMake (string)
     - Count (int)

## Draft 2: Data Required for Dashboard -> Meters Separate Call
The list of meters for display on the map is large, 100 records. Break out from the agency data for better loading performance.

AgencyInfo

Agency
 - Name (string)
 - Count (int)
 - Year (int)
 - SummaryDayOfWeek (List)
   - Day (string)
   - Count (int)
 - SummaryHour (List)
   - Hour (string)
   - Count (int)

MeterInfo
 - Agency (string)
 - Year (int)
 - Meters (list)
   - Address (string)
   - ID (string)
   - Count (int)
   - Latitude (number)
   - Longitude (number)
   - SummaryMake (list)
     - VehicleMake (string)
     - Count (int)
 
## Draft 3: Data Required for Dashboard -> Multiple Calls 
Break out the data for when user selects agency and then for meters.

Rest -> getAgencies()  
Agencies (list) list of all of the agencies; used to power the agency filter
 - Name (string) display name of the agency
 - ID (string) unique identifier of the agency
 - SummaryCount (list)
   - Count (int) total number of parking citations for the year
   - Year (int) year that the total citations is for

Rest -> getAgencyDetails(agencyID, year)  
AgencyDetails: details for the selected agency
 - ID (string) unique identifier for the agency the details are for
 - Year (int) year for which the agency details are for
 - SummaryDayOfWeek (List)
   - Day (string)
   - Count (int)
 - SummaryHour (List)
   - Hour (string)
   - Count (int)
 - Meters (list)
   - Address (string)
   - ID (string)
   - Count (int)
   - Latitude (number)
   - Longitude (number)
 
Rest -> getMeterDetails(meterID, year)  
MeterDetails
 - ID (string) unique identifier for the meter
 - Year (int) year for which the details are valid for
 - SummaryMake(list)
    - VehicleMake (string)
    - Count (int)


