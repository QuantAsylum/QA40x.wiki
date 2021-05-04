The QA40x can be controlled by an application you write using a REST API. REST defines a method of connecting which relies in internet primitives to set and query the state of the QA402, initiate acquisitions, and perform maths (such as THD or SNR) on those acquisitions. Because REST is so pervasive, just about any computer language that can speak internet protocols can control the QA40x hardware.

The full REST API is available when you load the URL http://localhost:9402 with the QA40x application running.

# A Simple Example

For this simple example, we're going to use cURL, which is a command line program that allows you to quickly send and receive data using various internet protocols. 