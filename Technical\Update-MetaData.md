# Technical: Update MetaData

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-03 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|



___
<div style="page-break-after: always"></div>


## Quick overview

This module is invoked by all Operations except *SK* (which does nothing). The invocation takes place before the actual operation is evaluated. 

It evaluated the **MetaData** string and replaces any reference to a Title within the Template with its data.  The RegEx pattern the solution looks for is '<;<(.+)>;>'. References to other Titles are identified as `<;<Title>;>` with *Title* indicating the name of the value to look up. There can be multiple Titles.

The module looks up Titles that precede the one being processed.  If a Title is not found, it is treated literally and a warning is written to the log file.

### Example

![Update MetaData Example](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/Update-MetaData-001.PNG)

`
<;<Fare_1912>;> x <;<Inflation>;>
` 

Before Operation *CO* is evaluated, Update MetaData module will replace *<;<Fare_1912>;>* and *<;<Inflation>;>* with the results obtained in those Titles.

If the result of Title *Fare_1912* was 7.63 and the result for *Inflation* was 29.98, the MetaData string would be updated as shown below before the module related to Operation *CO* is called. 

`
7.63 x 29.98
` 

## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-UpdMetaData.PNG "Update MetaData Flow Diagram")


## Solution walk through

* While MetaData contains the RegEx pattern '<;<(.+)>;>'
  * Extract the Title from each MetaData pattern match
  * Search the Title in the list of previously computed entries for this row
  * If a match is found substitute that patter with the value associated with that Title
  * If no match is found write to the log file that the pattern will be treated literally

Return to the calling module the adjusted MetaData string.