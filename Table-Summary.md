# Introduction
This page summarise the different tables available through the nem-data tool. It gives both information on the contents of the tables, where the raw data can be found online and how you should expect the tables to behave when filter by nem-data. The behaviour described here should be taken as the idealised behaviour, or how nem-data is intended to behave, if you observe something different congratulations! This is your opportunity to contribute, raise an issue and help make nem-data better.

# Dynamic Tables
Most tables available through nem-data are dynamic tables, this means they are tables that when queried will return different results depending on the start and end time provided i.e that the contents of the tables change with respect to time.

## Tables: Market Management System Data Model
Many of the dynamic tables are derived from tables in AEMO's Market Management System Data Model (MMSDM), the full summary of these tables is available in this [pdf](http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/v4.27/MMS%20Data%20Model%20Report.pdf). The summary that follows is based partial on this document, but is also interpretive in nature, as precise definitions of each table are not always provided. The names of the following sections aim to be as descriptive as possible, with the actual AEMO MMSDM name provided in parenthesis, note nem-data uses the MMSDM name. 

### Generator and Load Dispatch (DISPATCHLOAD)     
