# Single Filtered Query of Dispatch Targets
This example out lines how to construct a query for dispatch targets of a single dispatch unit (Capital Wind Farm).
* The query is given a name, this will be used when nem-data saves the results as a csv
* A start and end time are given
* The DISPATCH_LOAD table is selected as this contains the dispatch targets data
* The columns 'SETTLEMENTDATE', 'DUID' and 'INTERVENTION' are automatically selected by nem-data as they from the primary key for this table.
* Additionally we select the column 'TOTALCLEARED' to get the dispatch targets for each interval
* The filter for Capital Wind Farm is created by entering its DUID in to the filter entry box, pressing enter and then selecting it from the list below.
* The filter for the intervention flag is automatically opened by nem-data, but will be ignore unless values are added and selected.

The query can be run using the 'Run queries' button. It can also be saved and loaded using the buttons at the top of the window. The file to load this session can be found [here](https://github.com/nick-gorman/wiki_images/raw/master/example_one.pkl).

![Example query](https://github.com/nick-gorman/wiki_images/blob/master/single%20query.JPG)
