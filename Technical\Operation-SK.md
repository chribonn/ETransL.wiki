# Technical: Operation SK

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-04 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|

___
<div style="page-break-after: always"></div>


## Quick overview

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/SK-001.PNG "Operation SK Example")

Operation *SK* does nothing. It allows the developer to insert a column gap in the template file. ETransL will stop processing a row when it encounters a column with no title / operation. 

While the Title needs to be unique, anything you type underneath the SK command is ignored. This makes it possible to use this operation for documentation purposes. 


## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-SK.PNG "Operation SK Flowchart")

## Solution walk through

* *Do nothing*