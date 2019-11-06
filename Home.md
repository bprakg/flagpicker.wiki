# **# ### # Welcome to the flagpicker wiki!**

This is a Spring Boot app that allows the user to pick different world flags.
Instructions: 
1. It takes 2 kinds of inputs, if continent is provided then it pulls a list of countries and flag. If a country is provided then returns the flag. 
2. Service comes with unit tests
3. Controller, repository patterns have been used in the app. 
4. It uses an elastic search data store for storing continent, country, and flag data.

TO be implemented.
1. Performance and Audit logging enhancement to service.  I would propose using the logging framework like Splunk or elk to get these statistics as well instead of a separate implementation.
2. A metrics service that can provide - number of times certain continent/country flag has been viewed.

## **# USAGE**
Curl command to test the api - curl -X GET \ 'http://localhost:8080/flags?name=Asia' \
"name" is the input to the service, it can be a continent or country.  If a continent is provided then it pulls a list of countries and flags. If a country is provided then returns the flag.

Sample elastic search document looks like this;
{ 
   "continent":"Oceania",
   "country":"Solomon Islands",
   "flag":"🇸🇧"
}

Source code is available here, and it can be run like a normal maven project.

just to run from docker hub run the following; 
 _docker run -p 8080:8080 -t bprakg/flagpicker_

**### basic build**

Additional configuration to build and run

Either set up a docker network or run this elastic search instance - haven't had time to document this in detail.

First run the elast search set up - docker run -it -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" bprakg/elasticsearch:7.4.2

use the following to build
mvn clean install java -jar target/*.jar
if docker available then "mvn clean package docker:build"
