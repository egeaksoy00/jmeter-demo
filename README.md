# JMeter Performance Testing Homework

This repository contains Apache JMeter performance testing homework scenarios for `blazedemo.com`.

## Target Website

https://blazedemo.com

## Project Structure

```text
.
├── JmeterTest.jmx
├── sehirler.csv
├── README.md
└── .gitignore


Test Scenarios

Level 1 - Basic Load Test

Simulates 20 users visiting the BlazeDemo homepage.

Configuration:

* Threads: 20
* Ramp-up Period: 10 seconds
* Loop Count: 1
* Request: GET https://blazedemo.com/
* Listener: View Results Tree

Expected result:

* All requests should complete successfully.


Level 2 - Assertion and Timer

Simulates 50 users visiting the homepage and then the reservation page.

Configuration:

* Threads: 50
* Ramp-up Period: 20 seconds
* Loop Count: 1
* Requests:
    * GET /
    * GET /reserve.php
* Timer:
    * Constant Timer: 2000 ms
* Assertion:
    * Response text must contain Virgin America
* Listener:
    * Summary Report

Expected result:

* Error rate should be 0.00%.



Level 3 - CSV Data Set Config

Uses external CSV data to send different flight search parameters.

CSV file:kalkis,varis
Paris,Buenos Aires
Philadelphia,Rome
Boston,London

Configuration:

* Loop Count: 3
* Request: GET /reserve.php
* Parameters:
    * fromPort=${kalkis}
    * toPort=${varis}
* CSV Data Set Config:
    * Filename: sehirler.csv
    * Variable Names: kalkis,varis
    * Ignore first line: True
    * Delimiter: ,

Expected requests:
Paris -> Buenos Aires
Philadelphia -> Rome
Boston -> London


How to Run

Open the .jmx file with Apache JMeter:

jmeter

Then open: 

JmeterTest.jmx

Run the test plan using the green start button.

Notes

This homework demonstrates the following JMeter concepts:

* Thread Group
* HTTP Request
* View Results Tree
* Summary Report
* Constant Timer
* Response Assertion
* CSV Data Set Config
* Ramp-up Period
* Loop Count
