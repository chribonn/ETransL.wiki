# Technical: Apply Padding

## Revisions

| Date    	| Author 	| Doc Ver 	| Comments               	| Applies to v 	|
|---------	|--------	|---------	|------------------------	|--------------	|
| 2022-03 	| ACB    	| 1.0     	| First Draft                   | 0.9x         	|
|         	|        	|         	|                        	|              	|
|         	|        	|         	|                        	|              	|



___
<div style="page-break-after: always"></div>


## Quick overview

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/Apply-Padding-001.png "Apply Padding Examples")

This module is invoked by all Operations except *SK* (which does nothing). The invocation takes place after the actual operation is evaluated. 

It adds the character or characters in the direction defined by the Padding parameter.  

Padding is made up of *direction=L\R, default R* concatenated to *padding characters, default space*.

## Flow Diagram

![Image](https://github.com/chribonn/ETransL/blob/main/TECHDOCS/FlowChart-ETransL-ApplyPadding.PNG "Apply Padding Flow Diagram")

## Solution walk through

* If *String Length*, the padded string length, isn't greater than zero, return *Input String*, the string to be padded unaltered.
* If *Padding Characters* isn't defined assume a **<space>** character.
* While the length of *Input String* is less than *String Length*
  - Concatenate *Padding Characters* to *Input String* depending on the *Padding Direction*
* If length of *Input String* is greater than *String Length* and *Input String* is Numeric write a WARNING to the logfile
* Crop *Input String* to *String Length*. If *Padding Direction* is L remove excess characters from the left side, otherwise crop from the right.
* Return *Input String* tot he calling module.