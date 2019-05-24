The mock data has been completed that will allow development to start on the Day Of Week (DOW) chart and time of day chart.

### Mock Data
The mock.js file contains two methods that generates mock data. This data is similar to what is found in the SQLite database. 

### app.js
The app.js is run when the page is initialized. It calls the mock.js to generate the mock data and then calls the methods to initialize the charts. The app.js will have to be updated afterwards to ensure that the page is responsive and use the endpoints.

### timedaychart.js
The timedaychart.js is to contain the code to create the time of day chart. To methods have already been defined:
* _initializeTimeDayChart_: to be called when the page first loads or the charts must be redrawn after the browser has been resized.  This method is already called from the app.js with the mock data.
* _updateTimeDayChart_: called when the user changes the selected agency. This method is not currently being called.

### dowchart.js
This js is to contain the code to create the day of week chart; it has two similar methods as the timedaychart:
* _initializeDowChart_: called when the page first loads or chart is redrawn. The method is already called from the app.js with mock data.
* _updateDowChart_: called when user changes the selected agency; it is not currently being called.