# Introduction
The aim of this page is to document each column that nem-data reports with a description of what is measures or means and its units if applicable. These definitions represent a synthesis of publicly available information from AEMO and knowledge gained through active use and analysis of the data sets. This is intended as a living document! Please contribute by updating, correcting and extending the content presented here.

## AEMO Columns
These are columns taken directly from AEMO data sets, the names of these columns should not be reused for custom data columns unless their meaning is precisely preserved.

### AGCSTATUS
The status of a dispatch unit's automatic governor control, a value of 1 is on, 0 is off, however the column may also contain blank values and this implies off or unavailable for this unit [(MMSDM Report)][refs]. This variable impacts dispatch by determining who is eligible to participate in the regulation markets [(FCAS Model in NEMDE)][refs]. 

### Aggregation

### AVAILABILITY
The maximum capacity that could have been supplied by a dispatch unit during a dispatch interval [(MMSDM Report)][refs]. Units in MW. Documentation on how this number is determined could not found, but it does appear to be a dynamic value e.g. wind and PV availability varies with respect to time.  

### AVAILABLEGENERATION
The total energy generation bid as available [(MMSDM Report)][refs]. Units in MW.

### AVAILABLELOAD
The total energy load bid as available [(MMSDM Report)][refs]. Units in MW.

### BANDAVAIL1 to BANDAVAIL10
The capacity bids for the price quantity pairs bid into the market, these can apply to either the energy market or any of the 8 FCAS markets. Units in MW.

### BIDTYPE
The market to which a particular bid applies, either the energy market or one of the 8 FCAS markets. Also used in constraint data sets to specify which market a factor in a constraint applies to. Possible values: 'ENERGY', 'RAISEREG', 'LOWERREG', 'RAISE6SEC', 'LOWER6SEC', 'RAISE60SEC', 'LOWER60SEC', 'RAISE5MIN', or 'LOWER5MIN'. 

### Category
The category of a dispatch unit denotes whether a dispatch unit is a market of non-market unit. Possible values 'Non-Market' or 'Market'.

### Classification
The classification of a generator denotes schedule type, possible values are 'Scheduled', 'Non-Scheduled' or 'Semi-Scheduled.

### CLEAREDSUPPLY
The total target generation and imports for a region at the end of a dispatch interval [(MMSDM Report)][refs]. Unclear if 'imports' includes exports as a negative in the sum or if exports are ignored.

### CONNECTIONPOINTID
Unique identifier for applying constraint factors, each connection point maps to a dispatch unit, it is unclear if this is a one to one mapping or a one to many mapping. The mapping is set out in the 'DUDETAILSUMMARY' table.

### CONSTRAINTID
The unique constraint identifiers, this name only applies to the 'DISPATCHCONSTRAINT' table, in other tables the same values are given the name 'GENCONID', it is unclear why this difference exists. 

### CONSTRAINTTYPE
The inequality type of the constraint. Possible values: '=', '>=', '<=' [(MMSDM Report)][refs].

### CONSTRAINTVALUE
The RHS value of a constraint. 

### DEMAND_AND_NONSCHEDGEN
Total of target scheduled generation (think this includes semi-scheduled), imports (think this includes exports as a negative) and non-scheduled generation [(MMSDM Report)][refs].

### DEMANDFORECAST
"5 min forecast adjust" [(MMSDM Report)][refs]. Unclear what this means.

### DESCRIPTION
"Details of the plant that is not in service" [(MMSDM Report)][refs].

### DISPATCH
Used as a flag to indicate if a constraint is used for dispatch runs of NEMDE, 0 if not used, 1 if used [(MMSDM Report)][refs]. 

### Dispatch Type
Denotes if a dispatch unit is generator or load. Possible values: 'Generator' or 'Load'. 

### DISPATCHABLEGENERATION
The total dispatched generation for a region. Units in MW. [(MMSDM Report)][refs].

### DISPATCHABLELOAD
The total dispatched load for a region. Units in MW. [(MMSDM Report)][refs].

### DISPATCHINTERVAL
### DISPATCHINTERVAL
### DISPATCHMODE
### DUID
### EFFECTIVEDATE
### ELEMENTNAME
### ELEMENTNUMBER
### ELEMENTTYPE
### ENABLEMENTMAX
### ENABLEMENTMIN
### EXCESSGENERATION
### FACTOR
### Fuel Source - Descriptor
### Fuel Source - Primary
### GENCONID
### GENCONID_EFFECTIVEDATE
### GENCONID_VERSIONNO
### GENERICCONSTRAINTWEIGHT
### HIGHBREAKPOINT
### INITIALMW
### INITIALSUPPLY
### INTERCONNECTORID
### INTERVAL_DATETIME
### INTERVENTION
### LASTCHANGED
### LHS
### LIMITTYPE
### LOWBREAKPOINT
### LOWER5MIN
### LOWER5MINLOCALDISPATCH
### LOWER60SEC
### LOWER60SECLOCALDISPATCH
### LOWER60SECRRP
### LOWER6SEC
### LOWER6SECLOCALDISPATCH
### LOWER6SECRRP
### LOWERREG
### LOWERREGLOCALDISPATCH
### LOWERREGRRP
### MARGINALVALUE
### MAXAVAIL
### MTPASA
### NAME
### NETINTERCHANGE
### OFFERDATE
### Participant
### PREDISPATCH
### PRICE_STATUS
### PRICEBAND1
### PRICEBAND10
### PRICEBAND2
### PRICEBAND3
### PRICEBAND4
### PRICEBAND5
### PRICEBAND6
### PRICEBAND7
### PRICEBAND8
### PRICEBAND9
### RAISE5MIN
### RAISE5MINLOCALDISPATCH
### RAISE5MINRRP
### RAISE60SEC
### RAISE60SECLOCALDISPATCH
### RAISE60SECRRP
### RAISE6SEC
### RAISE6SECLOCALDISPATCH
### RAISE6SECRRP
### RAISEREG
### RAISEREGLOCALDISPATCH
### RAISEREGRRP
### RAMPDOWNRATE
### RAMPDOWNRATE
### RAMPUPRATE
### REASON
### Region
### REGIONID
### RHS
### RRP
### RUNNO
### SCADAVALUE
### SEMIDISPATCHCAP
### SEMISCHEDULE_CLEAREDMW
### SEMISCHEDULE_COMPLIANCEMW
### SETTLEMENTDATE
### Station Name
### STPASA
### T1
### T2
### T3
### T4
### Technology Type - Descriptor
### Technology Type - Primary
### TIMESTAMP
### TOTALCLEARED
### TOTALDEMAND
### TOTALINTERMITTENTGENERATION
### UIGF
### VALUE
### VALUEQUALITY
### VARIABLENUMBER
### VARIABLENUMBER
### VARIABLETYPE
### VERSIONNO
### VIOLATIONDEGREE

## Custom Data Columns
Columns used in custom data sets available as tables in nem-data.

# References
[refs]: https://github.com/nick-gorman/nem-data/wiki/Column-Summary#references

MMSDM Report: http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/
FCAS Model in NEMDE:
https://www.aemo.com.au/-/media/Files/Electricity/NEM/Security_and_Reliability/Dispatch/Policy_and_Process/2017/FCAS-Model-in-NEMDE.pdf

