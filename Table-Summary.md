# Introduction
This page summarise the different tables available through the nem-data tool. It gives both information on the contents of the tables, where the raw data can be found online and how you should expect the tables to behave when filter by nem-data. The behaviour described here should be taken as the idealised behaviour, or how nem-data is intended to behave, if you observe something different congratulations! This is your opportunity to contribute, raise an issue and help make nem-data better.

# Dynamic Tables
Most tables available through nem-data are dynamic tables, this means they are tables that when queried will return different results depending on the start and end time provided i.e that the contents of the tables change with respect to time.

## Tables: Market Management System Data Model
Many of the dynamic tables are derived from tables in AEMO's Market Management System Data Model (MMSDM), the full summary of these tables is available in this [pdf](http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/v4.27/MMS%20Data%20Model%20Report.pdf). The summary that follows is based partial on this document, but is also interpretive in nature as a precise definition of each table is not always provided. The names of the following sections aim to be as descriptive as possible, with the actual AEMO MMSDM name provided in parenthesis, note nem-data uses the MMSDM name. 

The data contained in each table is briefly summarised by referring to columns they contain, for more detail on each column see the column summary.

Often the columns in these tables are a subset of the MMSDM table's columns, the full set can be accessed using lower level nem_data functions.

### Tables by Settlement Date
The following tables all contain the column SETTLEMENTDATE in the context of these tables this column defines the particular 5 min dispatch interval that a data record applies to, therefore when nem-data queries these tables only records when the SETTLEMENDATE timestamp is between the start (inclusive) and end time (exclusive) will be returned. THE EXCEPTION!!! Some tables do contain this column but do not conform to this generalisation. The table BIDPERDAY_D sets out the price bids for each generator, however there is only one record per day, rather than per 5 min interval, in this case nem-data will return all the bids that apply to the intervals between the start and end time rather filtering based on the actual values in the SETTLEMENTDATE column.

#### Generator and Load Dispatch (DISPATCHLOAD)
This table reports the results of the central dispatch process by 5 min interval and by dispatch unit. 

Columns: SETTLEMENTDATE, DUID, INTERVENTION, DISPATCHMODE, AGCSTATUS, INITIALMW, TOTALCLEARED, RAMPDOWNRATE, RAMPUPRATE, LOWER5MIN, LOWER60SEC, LOWER6SEC, RAISE5MIN, RAISE60SEC, RAISE6SEC, LOWERREG, RAISEREG, SEMIDISPATCHCAP, AVAILABILITY.

#### Regional Dispatch Summary (DISPATCHREGIONSUM)
This table reports the results of the central dispatch process by 5 min interval and by market region.
 
Columns: SETTLEMENTDATE, REGIONID, DISPATCHINTERVAL, INTERVENTION, TOTALDEMAND, AVAILABLEGENERATION, AVAILABLELOAD, DEMANDFORECAST, DISPATCHABLEGENERATION, DISPATCHABLELOAD, NETINTERCHANGE, EXCESSGENERATION, LOWER5MINLOCALDISPATCH, LOWER60SECLOCALDISPATCH, LOWER6SECLOCALDISPATCH, RAISE5MINLOCALDISPATCH, RAISE60SECLOCALDISPATCH, RAISE6SECLOCALDISPATCH, LOWERREGLOCALDISPATCH,RAISEREGLOCALDISPATCH, INITIALSUPPLY, CLEAREDSUPPLY, TOTALINTERMITTENTGENERATION, DEMAND_AND_NONSCHEDGEN, UIGF, SEMISCHEDULE_CLEAREDMW, SEMISCHEDULE_COMPLIANCEMW.

#### Regional Dispatch Price (DISPATCHPRICE)
This table reports the price of various market services by 5 min interval and by market region. 

Columns: SETTLEMENTDATE, REGIONID, INTERVENTION, RRP, RAISE6SECRRP, RAISE60SECRRP, RAISE5MINRRP, RAISEREGRRP, LOWER6SECRRP, LOWER60SECRRP, LOWERREGRRP, PRICE_STATUS.

#### Dispatch Unit Scada (DISPATCH_UNIT_SCADA)
This table reports the scada values of scheduled, semi-scheduled and non-scheduled (where available) units where available. 

Columns: SETTLEMENTDATE, DUID, SCADAVALUE.

#### Dispatch Constraints (DISPATCHCONSTRAINT)
This table reports generic constraints imposed on the dispatch process by 5 min interval, to the best of the authors knowledge it is the definitive information on which constraints were used in each dispatch interval. The definition of the constraints set out in this table can be found in the tables GENCONDATA, SPDREGIONCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and SPDINTERCONNECTORCONSTRAINT. The mapping between tables is from CONSTRAINTID, GENCONID_EFFECTIVEDATE and GENCONID_VERSIONNO to GECONID, EFFECTIVEDATE and VERSIONNO. 

Columns: SETTLEMENTDATE, RUNNO, CONSTRAINTID, INTERVENTION, RHS, MARGINALVALUE, VIOLATIONDEGREE, LASTCHANGED, GENCONID_EFFECTIVEDATE, GENCONID_VERSIONNO, LHS, DISPATCHINTERVAL

#### Capacity Bids (BIDPEROFFER_D)
This table set out the capacity bids used in the central dispatch process. The records are by 5 min interval, by dispatch unit ID and by bid type. It also contains import constraining variables that generators submit along side there bids. 

Columns: DUID, BANDAVAIL1, BANDAVAIL2, BANDAVAIL3, BANDAVAIL4, BANDAVAIL5,BANDAVAIL6, BANDAVAIL7, BANDAVAIL8, BANDAVAIL9, BANDAVAIL10, MAXAVAIL, RAMPUPRATE, RAMPDOWNRATE, BIDTYPE, SETTLEMENTDATE, ENABLEMENTMIN, ENABLEMENTMAX, LOWBREAKPOINT, HIGHBREAKPOINT, INTERVAL_DATETIME.

#### Price Bids (BIDPERDAY_D)
This table set out the price bids used in the central dispatch process. The records are by day, but apply to all dispatch intervals on that date.

Columns: SETTLEMENTDATE, DUID, BIDTYPE, OFFERDATE, VERSIONNO, PRICEBAND1, PRICEBAND2, PRICEBAND3,  PRICEBAND4,  PRICEBAND5,  PRICEBAND6,  PRICEBAND7,  PRICEBAND8, PRICEBAND9,  PRICEBAND10, T1, T2, T3, T4

### Tables by Effective Date
 
#### Regional Constraints (SPDREGIONCONSTRAINT)
This table defines the regional constraints that could potential be applied to a dispatch interval. Filtering by date occurs on the EFFECTIVEDATE column
Note the table just defines constraints as they relate to regions, a full definition of any one constrain may require combining data from GENCONDATA, SPDREGIONCONSTRAINT, SPDINTERCONNECTORCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and DISPATCHCONSTRAINT. 

Columns:


