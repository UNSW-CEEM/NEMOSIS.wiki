# Single Filtered Query of Dispatch Targets
This example out lines how to construct a specific query in nem-data and filter the results.
* The query is given a name, this will be used when nem-data saves the results as a csv
* A start and end time are given
* The DISPATCH_LOAD table is selected as this contains the dispatch targets data
* The columns 'SETTLEMENTDATE', 'DUID' and 'INTERVENTION' are automatically selected by nem-data as they from the primary key for this table.
* Additionally we select the column 'TOTALCLEARED' to get the dispatch targets for each interval
* The filter for Capital Wind Farm is created by entering its DUID in to the filter entry box, pressing enter and then selecting it from the list below.
* The filter for the intervention flag is automatically opened by nem-data, but will be ignore unless values are added and selected. 

![Example query](https://github.com/nick-gorman/wiki_images/blob/master/single%20query.JPG)
