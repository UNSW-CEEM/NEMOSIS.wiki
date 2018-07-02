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
The total target generation (scheduled and semi-scheduled) and imports (probably with exports included as a negative) for a region at the end of a dispatch interval [(MMSDM Report)][refs].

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

### DISPATCHMODE
The operational mode for fast start dispatch units [(MMSDM Report)][refs]. Possible values: empty, 0, 1, 2, 3, or 4. A empty value means the dispatch unit is not operating as a fast start generator. Information on the meaning of the operating modes is available here [(Fast Start Inflexibility Profile – Process Description)][refs].

### DUID
The unique identifier for dispatch units. 

### EFFECTIVEDATE
The time a which a record starts to apply, a record may exist before this date but should not effect the dispatch process. 

### ELEMENTNAME
The name AEMO gives an element it is measuring for the purposes of fcas causer pays calculation. Note this column name is nem-data specific name as AEMO publishes the original data file with no header.

### ELEMENTNUMBER
The number AEMO gives an element it is measuring for the purposes of fcas causer pays calculations. This number allows for matching between the 'ELEMENTS_FCAS_4_SECOND' table and the 'FCAS_4_SECOND' table. Note this column name is nem-data specific name as AEMO publishes the original data file with no header.

### ELEMENTTYPE
The type of element being measured for the purposes of fcas causer pays calculations. Possible values are 'GEN', 'SYSTEM', 'LOAD', 'INTERCONNECTOR' or 'AGC'. Note it would appear the interpretation of these values is not straight forward with some 'GEN' types appearing to be dispatch units that are actually loads. While the only elements that appear as type 'LOAD' are potlines. Note this column name is nem-data specific name as AEMO publishes the original data file with no header.

### ENABLEMENTMAX
The maximum energy dispatch value at which the corresponding FCAS bid will have a non zero availability [(GUIDE TO ANCILLARY SERVICES IN THE NATIONAL ELECTRICITY MARKET)][refs].  

### ENABLEMENTMIN
The minimum energy dispatch value at which the corresponding FCAS bid will have a non zero availability [(GUIDE TO ANCILLARY SERVICES IN THE NATIONAL ELECTRICITY MARKET)][refs].  

### EXCESSGENERATION
"MW quantity of excess" [(MMSDM Report)][refs].

### FACTOR
The constraint matrix coefficient used for the given variable in the given constraint. 

### Fuel Source - Descriptor
More detailed of the two fuel source columns, i.e. narrower categories. 

### Fuel Source - Primary
Less detailed of the two fuel source columns, i.e. broader categories.

### GENCONID
The unique identifier for generic constraints applied to the dispatch of the NEM. This is column name used for these values in most tables except 'DISPATCHCONSTRAINT'.

### GENCONID_EFFECTIVEDATE
The column name for the EFFECTIVEDATE values in the 'DISPATCHCONSTRAINT' table. The purpose of this specific naming appears to be to clarify that these effective dates do not apply to the records of the 'DISPATCHCONSTRAINT' table but rather to the records of the 'GENCONDATA' table.

### GENCONID_VERSIONNO
The column name for the VERSIONNO values in the 'DISPATCHCONSTRAINT' table. The purpose of this specific naming appears to be to clarify that these version numbers do not apply to the records of the 'DISPATCHCONSTRAINT' table but rather to the records of the 'GENCONDATA' table.

### GENERICCONSTRAINTWEIGHT
The weighting factor for generic constraint penalties [(MMSDM Report)][refs]. Generic constraints are elastic constraints, meaning they can be violated, however this violation comes at a cost in the objective function. The cost is determined as the GENERICCONSTRAINTWEIGHT multiplied by the MARKET PRICE CAP multiplied by the VIOLATION DEGREE [(Constraint Formulation Guidelines)][refs].

### HIGHBREAKPOINT
The energy dispatch point at which the upper slop of the FCAS trapezium begins to curtail the maximum dispatch of the corresponding FCAS service. Units in MW.

### INITIALMW
The actual output (or consumption for loads) of a dispatch unit at the beginning of a 5 min dispatch interval. 

### INITIALSUPPLY
The total output from scheduled and semi-scheduled generators and imports (probably including exports as a negative) at the start of a 5 min dispatch interval [(MMSDM Report)][refs].

### INTERCONNECTORID
The unique identifier for an interconnector in the NEM [(MMSDM Report)][refs].

### INTERVAL_DATETIME
The 5 min dispatch interval that a capacity bid will apply to [(MMSDM Report)][refs]. It is unclear why this column name is used instead of 'SETTELMENTDATE' which is used to record the dispatch interval in most other tables.

### INTERVENTION
Flags if there was manual market intervention by AEMO in this dispatch interval. A value of 1 is used for intervention records and 0 for non-intervention records [(MMSDM Report)][refs]. 

### LASTCHANGED
The date time when this record was last changed [(MMSDM Report)][refs].

### LHS
The actual sum of the left hand side of a dispatch constraint for a corresponding dispatch interval [(MMSDM Report)][refs].

### LIMITTYPE
"The limit type of the constraint e.g. Transient Stability, Voltage Stability" [(MMSDM Report)][refs].

### LOWBREAKPOINT
The energy dispatch point at which the lower slop of the FCAS trapezium begins to curtail the maximum dispatch of the corresponding FCAS service. Units in MW.

### LOWER5MIN
The volume of the LOWER5MIN FCAS service a dispatch unit is enabled for in a 5 min dispatch interval. Units in MW.

### LOWER5MINLOCALDISPATCH
The volume of the LOWER5MIN FCAS service enabled in a region for a 5 min dispatch interval. Units in MW.

### LOWER5MINRRP
The price at the regional reference node for the LOWER5MIN FCAS service. Units in $ per MW per h. Actual price seen by dispatch units after any adjustments [(MMSDM Report)][refs].

### LOWER60SEC
The volume of the LOWER60SEC FCAS service a dispatch unit is enabled for in a 5 min dispatch interval. Units in MW.

### LOWER60SECLOCALDISPATCH
The volume of the LOWER60SEC FCAS service enabled in a region for a 5 min dispatch interval. Units in MW.

### LOWER60SECRRP
The price at the regional reference node for the LOWER60SEC FCAS service. Units in $ per MW per h. Actual price seen by dispatch units after any adjustments [(MMSDM Report)][refs].

### LOWER6SEC
The volume of the LOWER6SECFCAS service a dispatch unit is enabled for in a 5 min dispatch interval. Units in MW.

### LOWER6SECLOCALDISPATCH
The volume of the LOWER6SEC FCAS service a dispatch unit is enabled for in a 5 min dispatch interval. Units in MW.

### LOWER6SECRRP
The price at the regional reference node for the LOWER6SEC FCAS service. Units in $ per MW per h. Actual price seen by dispatch units after any adjustments [(MMSDM Report)][refs].

### LOWERREG
The volume of the LOWERREG FCAS service a dispatch unit is enabled for in a 5 min dispatch interval. Units in MW.

### LOWERREGLOCALDISPATCH
The volume of the LOWERREG FCAS service enabled in a region for a 5 min dispatch interval. Units in MW.

### LOWERREGRRP
The price at the regional reference node for the LOWERREG FCAS service. Units in $ per MW per h. Actual price seen by dispatch units after any adjustments [(MMSDM Report)][refs].

### MARGINALVALUE
"$ Value of binding constraint" [(MMSDM Report)][refs]. Consider using this value with caution, unclear if AEMO uses the same pricing methodology for constraints as 'marginal load'.  

### MAXAVAIL


### MTPASA
### NAME
### NETINTERCHANGE
### OFFERDATE
### Participant
### PREDISPATCH
### PRICE_STATUS
### PRICEBAND1 to PRICEBAND10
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

#### MMSDM Report: http://nemweb.com.au/Data_Archive/Wholesale_Electricity/MMSDM/2018/MMSDM_2018_05/MMSDM_Historical_Data_SQLLoader/DOCUMENTATION/MMS%20Data%20Model/
#### FCAS Model in NEMDE:
https://www.aemo.com.au/-/media/Files/Electricity/NEM/Security_and_Reliability/Dispatch/Policy_and_Process/2017/FCAS-Model-in-NEMDE.pdf
#### Fast Start Inflexibility Profile – Process Description: 
https://aemo.com.au/Datasource/Archives/Archive1081
#### Guide to Ancillary Services in the National Electricity Market:
http://www.aemo.com.au/Electricity/National-Electricity-Market-NEM/Security-and-reliability/Ancillary-services
#### Constraint Formulation Guidelines:
http://www.aemo.com.au/-/media/Files/Electricity/NEM/Security_and_Reliability/Congestion-Information/2016/Constraint_Formulation_Guidelines_v10_1.pdf


