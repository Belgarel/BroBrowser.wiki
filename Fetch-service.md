# Fetch service in C language

## Purpose

To create a a web browser, we have to make HTTP GET requests on several servers on port 80 to get the source code of the page. 

This part of the projet is to create in C language a service like that.
The service should perform a HTTP GET request and display and send the result to the parsing service.

## Methods

To perform an HTTP request in C we have two methods
* cURL library
* Sockets
