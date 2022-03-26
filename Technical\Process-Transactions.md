# Technical: Process Transactions

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-03 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|



___
<div style="page-break-after: always"></div>


## Quick overview

The module performs the transformation. Each row in the transactions file will correspond to an appended entry in the transformation file.  Any errors or warnings are written to the log file.

It can be further subdivided into three:

1. PreProcessing tasks
2. Operations executions
3. PostProcessing tasks

## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-ProcessTransactions%20-%20Pg1.PNG "Process Transactions Flow Diagram Page 1 of 2")

***

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-ProcessTransactions%20-%20Pg2.PNG "Process Transactions Flow Diagram Page 2 of 2")

## Solution walk through
