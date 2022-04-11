# Technical: Operation RW

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-04 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|

___
<div style="page-break-after: always"></div>

## Quick overview

This Operation Code references the row of the transaction file. 

This can be used to generate a unique reference for the batch.

## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-RW.PNG "Operation RW Flowchart")

## Solution walk through

* Assign the row number of the transaction file that is currently being processed to **Return Value**
* Perform the *Apply Padding* function on **Return Value**. Store the result back in **Return Value**
* Return to the calling module **Return Value**