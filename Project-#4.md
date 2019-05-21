**1. A brief articulation of your chosen topic and rationale****
Proposal is to use ticket data from Parking Meters in the LA area.


2.** link to your data set(s) and a screenshot of the metadata if it exists.From Kaggle website: **https://www.kaggle.com/cityofLA/los-angeles-parking-citations Zip file 275 MB

Metadata on dataset: https://data.lacity.org/A-Well-Run-City/Parking-Citations/wjz9-h9np

	
3. 3 or 4 screenshots of relevant, “inspiring” visualizations that frame your creative fodder
![test](https://github.com/fionaweston/celts/blob/master/Workspace_Scott/Images/crime_dashboard_-_Google_Search.png)
![test](https://github.com/fionaweston/celts/blob/master/Workspace_Scott/Images/US_Electoral_Map_Sized_by_Electoral_Votes_-_bl_ocks_org.png)
![test](https://spdblotter.seattle.gov/wp-content/uploads/2018/01/2017b.jpg)
![test](https://github.com/fionaweston/celts/blob/master/Workspace_Scott/Images/DayOfWeek_DC.png)

	
A sketch of the final design 	
A link to the primary GitHub repository you’ll be housing your work in




Outlined below are the different potential charts to use.

District Filter
Have the custom D3 control that has a box for each LA DOT District. The shape and location of these boxes is to match a generalized district. Each box is to have the following information:

Name
Count of citations based on the current filter
Within current filter or not. Green if in filter (potentially have different colors based on the number of records) and grey if not in filter.
Day Of Week
Bar chart the shows the number of records for the day of week.

X-Axis: Days of the week
Y-Axis: Number of records
Time of Day
Line chart that shows the number of records based on the time of day.

X-Axis: Time of day; 0 to 23
Y-Axis: Number of records