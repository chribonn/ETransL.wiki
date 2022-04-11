# Technical: Operation IC

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-04 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|

___
<div style="page-break-after: always"></div>


## Quick overview

ETransL retains a **Transaction Counter** (starting at 1 and imcrementing by 1) for each row in the transaction file that is processed. 

This can be used to generate a unique reference for the batch.

The **Transaction Counter** is incremented outside of the function. 

## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-IC.PNG "Operation IC Flowchart")

## Solution walk through

* Assign the system maintained **Transaction Counter** to **Return Value**
* Perform the *Apply Padding* function on **Return Value**. Store the result back in **Return Value**
* Return to the calling module **Return Value**