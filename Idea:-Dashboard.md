## Goal
Able to explorer data for the meters within the different DOT districts with an interactive dashboard. 

## Data
The data is to be for the last 12 months.

## Layout
Outlined below are the different potential charts to use.

#### District Filter
Have the custom D3 control that has a box for each LA DOT District. The shape and location of these boxes is to match a generalized district. Each box is to have the following information:
* Name
* Count of citations based on the current filter
* Within current filter or not. Green if in filter (potentially have different colors based on the number of records) and grey if not in filter.

#### Day Of Week
Bar chart the shows the number of records for the day of week.
* X-Axis: Days of the week
* Y-Axis: Number of records

#### Time of Day
Line chart that shows the number of records based on the time of day.
* X-Axis: Time of day; 0 to 23
* Y-Axis: Number of records

#### Vehicle Information: Color
Bar chart that displays the summary of the top 10 vehicle colors; the 11 color is "other".  The colors are not to change; just the count.
* X-Axis: Color of the vehicle
* Y-Axis: Number of records

#### Top Meters: Revenue
Scatter or bar chart that displays the top 100 meters for the district.  The goal is to have a larger dataset to meet the requirement of the project.  There would be an API call to pull back the data for the meters for each district.
* X-Axis: unique ID for meter
* Y-Axis: total revenue


