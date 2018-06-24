# Introduction
nem-data is a simple tool for creating custom data sets using publicly available information about the Australian National Electricity Market (NEM).

# Using nem-data
The quickest way to get started using nem-data is to download the latest release of the graphical user interface as an executable file. Want to dig into the source code or use the underlying python functions in your own development? Then download the full repository. 

## How it works
When a query is made using nem-data the relevant data files are automatically downloaded and the program builds a composite csv and feather based data cache on your computer. This means the first time you query a particular table or request data from a particular month the request will execute slowly, any repeated access to the same data will be much quicker.

## The Graphical User Interface
### Setting up
After downloading the graphical user interface the first thing to do is create two new folders one for nem-data to build the data cache in and one where you like the outputs from nem-data saved. When you open the interface provide the paths of these folders in the space provided, see Figure 1.
### Making a query
Making a query is simple: 
1. Name the query
2. Provide a start time and an end time. nem-data filters results so that only data relevant to the dispatch of the NEM between the start and end time is returned


 
