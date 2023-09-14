# Welcome to the RestAssuredRestfulBooker wiki!

# Overview
This is basic demo project of Rest assured testing - suighe Restful booking web site.

This repo is an example of REST assured testing. The far end service that this is calling is running here. The sample web resource that has been used is as here - [Restful Booker URL](https://restful-booker.herokuapp.com)
Some of the topics that are included in this demo are
* Use of full set of methods
   * GET
   * POST
   * PUT
   * PATCH
   * DELETE

>  o	GET
* > 1. >  o	POST
* > 1. >  o	PUT
* > 1. >  o	PATCH
* > 1. >  o	Delete
* Basic authentication
* JSON and XML message bodies
* Use of Request Specification
* Path Parameters
* Query parameters
* Headers and Cookies
* Serialize a basic POJO object as a body - jackson databind
* Deserialize into a POJO Object

# To execute the tests 
To run each test simply run as testing test - run a testng test – or create a testng.xml with the detailed filters within it - ensure it points to the correct path..
<configuration>
  <suiteXmlFiles>							<suiteXmlFile>src/test/resources/testng.xml</suiteXmlFile>
  </suiteXmlFiles>
</configuration>
