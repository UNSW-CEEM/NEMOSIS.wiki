# Introduction
This page summarise the different tables available through the nem-data tool. It gives both information on the contents of the tables, where the raw data can be found online and how you should expect the tables to behave when filter by nem-data. The behaviour described here should be taken as the idealised behaviour, or how nem-data is intended to behave, if you observe something different congratulations! This is your opportunity to contribute, raise an issue and help make nem-data better.

# Dynamic Tables
Most tables available through nem-data are dynamic tables, this means they are tables that when queried will return different results depending on the start and end time provided i.e that the contents of the tables change with respect to time.

## Tables: Market Management System Data Model
Many of the dynamic tables are derived from tables in AEMO's Market Management System Data Model (MMSDM), the full summary of these tables is available in this [pdf](http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/v4.27/MMS%20Data%20Model%20Report.pdf). The summary that follows is based partial on this document, but is also interpretive in nature as a precise definition of each table is not always provided. The names of the following sections aim to be as descriptive as possible, with the actual AEMO MMSDM name provided in parenthesis, note nem-data uses the MMSDM name. 

The data contained in each table is briefly summarised by referring to columns they contain, for more detail on each column see the column summary.

Often the columns in these tables are a subset of the MMSDM table's columns, the full set can be accessed using lower level nem_data functions.

### Tables by Settlement Date
The following tables all contain the column SETTLEMENTDATE in general this 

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

### Regional Constraints (SPDREGIONCONSTRAINT)
This table define the regional constraints that could potential be applied to dispatch interval. 


