# Introduction
This page summarise the different tables available through the NEMOSIS tool. It gives both information on the contents of the tables, where the raw data can be found online and how you should expect the tables to behave when filtered by NEMOSIS. The behaviour described here should be taken as the idealised behaviour, or how NEMOSIS is intended to behave, if you observe something different congratulations! This is your opportunity to contribute, raise an issue and help make NEMOSIS better.

# AEMO Tables
## Dynamic Tables
Most tables available through NEMOSIS are dynamic tables, this means they are tables that when queried will return different results depending on the start and end time provided i.e the contents of the tables change with respect to time.

### Tables: Market Management System Data Model
Many of the dynamic tables are derived from tables in AEMO's Market Management System (MMS) dataset, the full summary of these tables is available in this [pdf](http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/v4.27/MMS%20Data%20Model%20Report.pdf). The summary that follows is based partial on this document, but is also interpretive in nature as a precise definition of each table is not always provided. The names of the following sections aim to be as descriptive as possible, with the actual AEMO MMSDM name provided in parenthesis, note NEMOSIS uses the MMS name. 

The data contained in each table is briefly summarised by referring to columns they contain, for more detail on each column see the column summary.

Often the columns in these tables are a subset of the MMS table's columns, the full set can be accessed using lower level NEMOSIS functions.

#### Tables by Settlement Date
The following tables all contain the column SETTLEMENTDATE in the context of these tables this column defines the particular 5 min dispatch interval that a data record applies to, therefore when NEMOSIS queries these tables only records when the SETTLEMENDATE timestamp is between the start (exclusive) and end time (inclusive) will be returned. Some tables do contain this column but do not conform to this generalisation and details of exceptions are given on a per table basis.

##### Generator and Load Dispatch (DISPATCHLOAD)
This table reports the results of the central dispatch process by 5 min interval and by dispatch unit. 

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [INTERVENTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#intervention), [DISPATCHMODE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#dispatchmode), [AGCSTATUS](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#agcstatus), [INITIALMW](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#initialmw), [TOTALCLEARED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#totalcleared), [RAMPDOWNRATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rampdownrate), [RAMPUPRATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rampuprate), [LOWER5MIN](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower5min), [LOWER60SEC](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower60sec), [LOWER6SEC](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower6sec), [RAISE5MIN](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise5min), [RAISE60SEC](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise60sec), [RAISE6SEC](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise6sec), [LOWERREG](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lowerreg), [RAISEREG](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raisereg), [SEMIDISPATCHCAP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#semidispatchcap), [AVAILABILITY](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#availability).

#### Generator and Load Trading (TRADINGLOAD)
This table provides a summary of the dispatch results (as reported in DISPATCHLOAD), aggregated to the 30 min trading interval level by averaging. The SETTLEMENTDATE reported is for the 30 min trading interval ending at the given time. When querying this table ensure the SETTLEMENTDATEs for the trading intervals of interest are included between the start and end time.

Columns: As per the table DISPATCHLOAD

#### Interconnector Dispatch (DISPATCHINTERCONNECTORRES)
This table reports the results of the central dispatch process by 5 min interval and by interconnector.

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [INTERCONNECTORID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#interconnectorid), [INTERVENTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#intervention), [METEREDMWFLOW](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#meteredmwflow), [MWFLOW](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#mwflow), [MWLOSSES](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#mwlosses).

#### Interconnector Trading (TRADINGTRADINGINTERCONNECT)
This table provides a summary of the interconnector dispatch results (as reported in DISPATCHINTERCONNECTORRES), aggregated to the 30 min trading interval level by averaging. The SETTLEMENTDATE reported is for the 30 min trading interval ending at the given time. When querying this table ensure the SETTLEMENTDATEs for the trading intervals of interest are included between the start and end time.

Columns: As per the table TRADINGTRADINGINTERCONNECT

##### Regional Dispatch Summary (DISPATCHREGIONSUM)
This table reports the results of the central dispatch process by 5 min interval and by market region.
 
Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [REGIONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#regionid), [INTERVENTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#intervention), [TOTALDEMAND](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#totaldemand), [AVAILABLEGENERATION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#availablegeneration), [AVAILABLELOAD](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#availableload), [DEMANDFORECAST](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#demandforecast), [DISPATCHABLEGENERATION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#dispatchablegeneration), [DISPATCHABLELOAD](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#dispatchableload), [NETINTERCHANGE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#netinterchange), [EXCESSGENERATION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#excessgeneration), [LOWER5MINLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower5minlocaldispatch), [LOWER60SECLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower60seclocaldispatch), [LOWER6SECLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower6seclocaldispatch), [RAISE5MINLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise5minlocaldispatch), [RAISE60SECLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise60seclocaldispatch), [RAISE6SECLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise6seclocaldispatch), [LOWERREGLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lowerreglocaldispatch), [RAISEREGLOCALDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raisereglocaldispatch), [INITIALSUPPLY](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#initialsupply), [CLEAREDSUPPLY](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#clearedsupply), [TOTALINTERMITTENTGENERATION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#totalintermittentgeneration), [DEMAND_AND_NONSCHEDGEN](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#demand_and_nonschedgen), [UIGF](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#uigf), [SEMISCHEDULE_CLEAREDMW](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#semischedule_clearedmw), [SEMISCHEDULE_COMPLIANCEMW](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#semischedule_compliancemw).

#### Region Trading (TRADINGREGIONSUM)
This table provides a summary of the region dispatch results (as reported in DISPATCHREGIONSUM), aggregated to the 30 min trading interval level by averaging. The SETTLEMENTDATE reported is for the 30 min trading interval ending at the given time. When querying this table ensure the SETTLEMENTDATEs for the trading intervals of interest are included between the start and end time.

Columns: As per the table DISPATCHREGIONSUM

##### Regional Dispatch Price (DISPATCHPRICE)
This table reports the price of various market services by 5 min interval and by market region. 

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [REGIONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#regionid), [INTERVENTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#intervention), [RRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rrp), [RAISE6SECRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise6secrrp), [RAISE60SECRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise60secrrp), [RAISE5MINRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raise5minrrp), [RAISEREGRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#raiseregrrp), [LOWER6SECRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower6secrrp), [LOWER60SECRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lower60secrrp), [LOWERREGRRP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lowerregrrp), [PRICE_STATUS](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#price_status).

#### Price Trading (DISPATCHPRICE)
This table provides a summary of the region dispatch results (as reported in DISPATCHPRICE), aggregated to the 30 min trading interval level by averaging. The SETTLEMENTDATE reported is for the 30 min trading interval ending at the given time. When querying this table ensure the SETTLEMENTDATEs for the trading intervals of interest are included between the start and end time.

Columns: As per the table DISPATCHPRICE

##### Dispatch Unit Scada (DISPATCH_UNIT_SCADA)
This table reports the scada values of scheduled, semi-scheduled and non-scheduled (where available) units where available. 

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [SCADAVALUE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#scadavalue).

##### Dispatch Constraints (DISPATCHCONSTRAINT)
This table reports generic constraints imposed on the dispatch process by 5 min interval, to the best of the authors knowledge it is the definitive information on which constraints were used in each dispatch interval. The definition of the constraints set out in this table can be found in the tables GENCONDATA, SPDREGIONCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and SPDINTERCONNECTORCONSTRAINT. The mapping between tables is from CONSTRAINTID to GENCONID_EFFECTIVEDATE, GENCONID_VERSIONNO to GECONID  and EFFECTIVEDATE and VERSIONNO.

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [RUNNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#runno), [CONSTRAINTID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#constraintid), [INTERVENTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#intervention), [RHS](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rhs), [MARGINALVALUE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#marginalvalue), [VIOLATIONDEGREE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#violationdegree), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged), [GENCONID_EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid_effectivedate), [GENCONID_VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid_versionno), [LHS](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lhs).

#### Capacity Bids (BIDPEROFFER_D)
This table set out the capacity bids used in the central dispatch process. The records are by 5 min interval, by dispatch unit ID and by bid type. It also contains important constraining variables that generators submit along side there bids. 

Columns: [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [BANDAVAIL1, BANDAVAIL2, BANDAVAIL3, BANDAVAIL4, BANDAVAIL5,BANDAVAIL6, BANDAVAIL7, BANDAVAIL8, BANDAVAIL9, BANDAVAIL10](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#bandavail1-to-bandavail10), [MAXAVAIL](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#maxavail), [RAMPUPRATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rampuprate), [RAMPDOWNRATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#rampdownrate), [BIDTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#bidtype), [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [ENABLEMENTMIN](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#enablementmin), [ENABLEMENTMAX](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#enablementmax), [LOWBREAKPOINT](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lowbreakpoint), [HIGHBREAKPOINT](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#highbreakpoint), [INTERVAL_DATETIME](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#interval_datetime).

##### Price Bids (BIDPERDAY_D)
This table set out the price bids used in the central dispatch process. The records are by day, but apply to all dispatch intervals on that market day. Note the definition of a market day in the NEM, as starting at 04:00 AM, means that a record with SETTLEMENTDATE "2017/01/01 00:00:00" applies to all intervals between (inclusive) "2017/01/01 04:05:00" and "2017/01/02 04:00:00". 

Columns: [SETTLEMENTDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#settlementdate), [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [BIDTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#bidtype), [OFFERDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#offerdate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [PRICEBAND1, PRICEBAND2, PRICEBAND3,  PRICEBAND4,  PRICEBAND5,  PRICEBAND6,  PRICEBAND7,  PRICEBAND8, PRICEBAND9,  PRICEBAND10](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#priceband1-to-priceband10), [T1](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#t1), [T2](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#t2), [T3](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#t3), [T4](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#t4)

#### Tables by Effective Date
The filtering by date for these tables occurs on the EFFECTIVEDATE column. The most recent effective dates applicable are returned, including multiple versions if they exist. For longer query windows (i.e greater time between start and end time), the multiple effective dates for the same record maybe returned, as different records will apply to different times within the window.
 
##### Regional Constraints (SPDREGIONCONSTRAINT)
This table defines constraint matrix coefficients for regions, the absence of factor implies a zero coefficient,
Note the table just defines constraints as they relate to regions, a full definition of any one constrain may require combining data from GENCONDATA, SPDREGIONCONSTRAINT, SPDINTERCONNECTORCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and DISPATCHCONSTRAINT.

Columns: [REGIONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#regionid), [EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#effectivedate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [GENCONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid), [FACTOR](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#factor), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged), [BIDTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#bidtype).

##### Connection point constraints (SPDCONNECTIONPOINTCONSTRAINT)
This table defines constraint matrix coefficients for connection points, the absence of factor implies a zero coefficient.
Note the table just defines constraints as they relate to regions, a full definition of any one constrain may require combining data from GENCONDATA, SPDREGIONCONSTRAINT, SPDINTERCONNECTORCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and DISPATCHCONSTRAINT.

Columns: [CONNECTIONPOINTID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#connectionpointid), [EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#effectivedate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [GENCONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid), [FACTOR](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#factor), [BIDTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#bidtype), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged).

##### Interconnector constraints  (SPDINTERCONNECTORCONSTRAINT)
This table defines constraint matrix coefficients for interconnectors, the absence of factor implies a zero coefficient.
Note the table just defines constraints as they relate to regions, a full definition of any one constrain may require combining data from GENCONDATA, SPDREGIONCONSTRAINT, SPDINTERCONNECTORCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINT and DISPATCHCONSTRAINT.

Columns: [INTERCONNECTORID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#interconnectorid), [EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#effectivedate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [GENCONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid), [FACTOR](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#factor), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged)

##### Generic Constraints (GENCONDATA)
This table defines general information about constraints applied to the central dispatch process. It maps to SPDREGIONCONSTRAINT, SPDCONNECTIONPOINTCONSTRAINTS and SPDINTERCONNECTORCONSTRAINT with the columns GECONID, EFFECTIVEDATE and VERSIONNO. Note the RHS values given in this table may not always be the ones used in dispatch, some RHS values are dynamically determined, for actual RHS values used in dispatch see the table DISPATCHCONSTRAINT.

Columns: [GENCONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genconid), [EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#effectivedate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [CONSTRAINTTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#constrainttype), [CONSTRAINTVALUE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#constraintvalue), [DESCRIPTION](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#description), [GENERICCONSTRAINTWEIGHT](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#genericconstraintweight), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged), [DISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#dispatch), [PREDISPATCH](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#predispatch), [STPASA](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#stpasa), [MTPASA](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#mtpasa), [LIMITTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#limittype), [REASON](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#reason)

#### Dispatch Unit Detail (DUDETAIL)
This table provides source of information on dispatch units that is used in the central dispatch process, other dispatch unit information can be found in the table DUDETAILSUMMARY. Other useful information on the units that is not directly relevant to dispatch is more likely to be found in the [Registration Master List]().

Columns: [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [EFFECTIVEDATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#effectivedate), [VERSIONNO](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#versionno), [CONNECTIONPOINTID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#connectionpointid), [REGISTEREDCAPACITY](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#registeredcapacity), [AGCCAPABILITY](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#agccapability), [DISPATCHTYPE](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#dispatchtype), [MAXCAPACITY](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#maxcapacity),[LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged),[STARTTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#starttype). [NORMALLYONFLAG](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#normallyonflag).

##### Dispatch Detail Unit Summary (DUDETAILSUMMARY)
This table provides a second source of information on dispatch units that is used in the central dispatch process. Other useful information on the units that is not directly relevant to dispatch is more likely to be found in the [Registration Master List](). This table is by START_DATE and END_DATE rather than EFFECTIVEDATE, but the behaviour is similar. The difference in behaviour is that records with an END_DATE before the start time specified are excluded from the results. 

Columns: [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid), [START_DATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#start_date), [END_DATE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#end_date), [DISPATCHTYPE](https://github.com/UNSW-CEEM/NEMOSIS/wiki/Column-Summary#dispatchtype), [CONNECTIONPOINTID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#connectionpointid), [REGIONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#regionid), [STATIONID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#stationid), [PARTICIPANTID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#participantid), [LASTCHANGED](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#lastchanged), [TRANSMISSIONLOSSFACTOR](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#transmissionlossfactor), [STARTTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#starttype), [DISTRIBUTIONLOSSFACTOR](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#distributionlossfactor), [SCHEDULE_TYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary/#schedule_type), [MAX_RAMP_RATE_UP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary/#max_ramp_rate_up), [MAX_RAMP_RATE_DOWN](https://github.com/nick-gorman/nem-data/wiki/Column-Summary/#max_ramp_rate_down).

### Causer Pays Data
##### Four Second FCAS Data (FCAS_4_SECOND)
This table is used in the determination of recovery payments for regulation services, more information is available from AEMO [here](https://www.aemo.com.au/Electricity/National-Electricity-Market-NEM/Data/Ancillary-Services/Ancillary-Services-Market-Causer-Pays-Data). This data maps to Elements_FCAS table by ELEMENTNUMBER column and the Variables_FCAS by VARAIBLENUMBER column. Note NEMOSIS complies this table from current and historical data published by AEMO, however there is a 13 month gap in data availability between the current and historical data sets and this may result in NEMOSIS failing to compile data from this table. If your local data cache is regularly update with AEMO's current data set then this would allow you to close the availability over a 13 month period.

Columns: [TIMESTAMP](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#timestamp), [ELEMENTNUMBER](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#elementnumber), [VARIABLENUMBER](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#variablenumber), [VALUE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#value), [VALUEQUALITY](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#valuequality)


## Static Tables 
While these tables may be periodically updated by AEMO, they do not contain a time based column and hence will not be filtered by any start and end time supplied. If you require the most up to date tables from AEMO delete or rename the corresponding tables from your local data cache and NEMOSIS will download the most recent versions. Note the names provided in parenthesis below are NEMOSIS names not AEMO names.

##### FCAS Elements (ELEMENTS_FCAS_4_SECOND)
This table defines the element numbers used in the 4 second FCAS data. Note it appears AEMO has deleted the market names from this data set and no publicly available mapping of element numbers to market names appears to exist. More information is available from AEMO [here](https://www.aemo.com.au/Electricity/National-Electricity-Market-NEM/Data/Ancillary-Services/Ancillary-Services-Market-Causer-Pays-Data)

Columns: [ELEMENTNUMBER](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#elementnumber), [ELEMENTNAME](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#elementname), [ELEMENTTYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#elementtype), [NAME](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#name).

##### FCAS VARIABLES (VARIABLES_FCAS_4_SECOND)
This table defines the variable numbers used in the 4 second FCAS data. More information is available from AEMO [here](https://www.aemo.com.au/Electricity/National-Electricity-Market-NEM/Data/Ancillary-Services/Ancillary-Services-Market-Causer-Pays-Data) 

Columns: [VARIABLENUMBER](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#variablenumber), [VARIABLETYPE](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#variabletype).

##### Generators and Scheduled Loads (Generators and Scheduled Loads)
This table provides registration data for generators and loads in the NEM. It is derived from excel sheet provide by AEMO [here](https://www.aemo.com.au/Electricity/National-Electricity-Market-NEM/Participant-information/Current-participants/Current-registration-and-exemption-lists). Note NEMOSIS uses the Generators and Scheduled Loads tab, but drops duplicate entries for the same DUID values, this removes unit level information such as capacity, but enables the data set to more easily combined with MMS datasets.
AEMO also removes retired generators from this data set which can be problematic for historical analysis, we are looking to overcome this issue by hosting historical versions of the Registration and Exemption file on GitHub but this has not been implemented yet.    
 
Columns: [Participant](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#participant), [Station Name](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#station-name), [Region](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#region), [Dispatch Type](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#dispatch-type), [Category](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#category), [Classification](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#classification), [Fuel Source - Primary](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#fuel-source---primary), [Fuel Source - Descriptor](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#fuel-source---descriptor), [Technology Type - Primary](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#technology-type---primary), [Technology Type - Descriptor](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#technology-type---descriptor), [Aggregation](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#aggregation), [DUID](https://github.com/nick-gorman/nem-data/wiki/Column-Summary#duid).

# Custom Tables
Custom tables are a space within the tool for contributors to host tables derived from the AEMO datasets, these datasets can include an any level of analysis and allow other researchers to easily reuse each other's data processing procedures. Contributors can build new custom tables in a forked version of NEMOSIS and then added the custom table to master version of NEMOSIS by submitting a pull request. A description of the table and analysis can then be added to the wiki.

## Plant statistics (PLANTSTATS)
This table provides plant performance statics for dispatch units on a monthly basis, results will be returned for all months in the time window given, but providing a start or end time part way through a month will truncate the analysis. The table reports dispatch units volumes, dispatch Volume Waited Average Price (VWAP), trading VWAP, capacity factor, capacity factor during the intervals where the nodal demand was above the 90 the percentile and nodal peak 

### Columns summary: 
Month, the month and year the results apply to. DUID, the dispatch unit the results apply to. Volume, the MWh produced by the plant during the month. Dispatch VWAP, the volume weighted average price on a 5 min dispatch interval basis, i.e calculated from the dispatch SCADA and dispatch price. Trading VWAP, the volume weighted average price on a 30 min trading interval basis, i.e calculated from trading price and the 30 min average of the units dispatch SCADA.

## FCAS 4s to SCADA map (FCAS_4s_SCADA_MAP)
The table attempts to match the FCAS 4 s SCADA data element number to a market name (either DUID or INTERCONNECTORID), this is done by matching the output profile of the 4 s SCADA and the 5 min SCADA. The technique is still under development to maximise the number of correct matches but is available for users to test. 






