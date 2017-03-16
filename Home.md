# tradeshift-backend
## Introduction
This project is about retrieving and displaying food mobile facilities around a specific location on Google map.  
This project should consist of backend and front end sub-projects.  
The initial design is about to build a back end RESTful service and a front end web page.  
**Anyway, too much time was spent on researching Google App Engine and fixing plenty problems caused by Google App Engine, so the back end and front end were not constructed separately. They are now both in tradeshift-backend project in short term.**

## Development Schedule
I can only work on this project for one day each week. I need to spend another day of the weekend staying with my family.  
I guess that can explain why this project last for so long a time until the closure.  

    Design and Setup Dev Env: 0.5 day  
    Implementation of Back End: 1 day  
    Unit Test: 0.5 day  
    Implementation of Front End: 1 day     ------ I never worked with google map and spent some time researching that.  
    Integration Test & Bug Fix: 0.5 day  
    Researching Google App Engine and Deployment: 2 day
Totally 5.5 days resource was consumed by this project.   
2 days were spent on implementation of back end and front end.  
1 day was spent on unit and integration test.   
0.5 day was spent on setup and design.   
2 days were spent on all problems about Google App Engine, which was beyond my expectation.  
The project covers totally ***2702*** lines code.

## Architecture
### Framework & Env:  

    Spring MVC;
    HTML + Jquery + Google Map;
    JDK 1.7;
    
### Build tools:

    Maven;
    Google App Engine;

### Workflow:  
![workflow diagram](https://cloud.githubusercontent.com/assets/23112701/23986324/81fa7c7e-0a5e-11e7-9c49-13053c535406.png)

### Project structure:  
![Project structure](https://cloud.githubusercontent.com/assets/23112701/23986332/88292d3e-0a5e-11e7-8272-b7a4be108013.png)

## Features
### Home Page  
When you load the website page, a google map located at an initial location of "San Francisco" will be displayed. Anyway, the initial location can be changed and stored.

### Search  
You can select a location type out of "All", "Establishments", "Addresses" and "Geocodes". You have to select a search radius. When you input the address, an auto-completed and recommended list of addresses will be displayed. You can select one address from the list and execute the search.  

### Result Display  
All mobile food facilities within the area with the address you input as a center and the search radius you selected as a radius will be displayed on the map. The map zoom will be auto-changed based on the search radius to give a best view.  
Each result will be displayed as a marker, you can click the marker to get more details of the marker.  
Each time you search a different address or with a new radius, all markers on the map will be reloaded and the map zoom will also be updated to give a best view.

## Test Cases
The following test data will give out gradually declined results.  

    address: 3000 3rd Street, San Francisco, CA, United States
    radius: 1, 5, 7

    address: Taraval Street, San Francisco, CA, United States
    radius: 1, 3, 7

    address: 3007 20th Avenue, San Francisco, CA, United States
    radius: 1, 2, 3, 7, 9

    address: SSF Centennial Trail, South San Francisco, CA, United States
    radius: 1, 7, 15

## Open Issues
### Cache  
**All mobile food facilities retrieved from the external RESTful service will be stored locally in the *customized cache***.  
The customized cache is very simple and does not think too much of multithreading neither distribution. These problems are what we can do something to improve the project.

### Data Store  
**Why do I not use a data store instead of request a restful service?**  
Using a datastore will make things more complicated. That means I have to build a datastore myself or rent a cloud datastore. Definitely, that will bring up a lot of work.

### Concurrency 
**We don't need to take account of this for now at least. And there is too much to talk about this.**

### Distribution 
**We don't need to take account of this for now at least. And there is too much to talk about this.**

### Latency & Capacity
**We don't need to take account of this for now at least. And there is too much to talk about this.**

### Security
**No security policy was implemented in this project for now.**

### Log & Exception Handler
**Standard log and exception handler was implemented in this project.**

### Test   
**Unit test, integration test, system test, performance test.**

### Architecture & Design
**I definitely believe that the project can be designed better.**

### Google App Engine  
Google App Engine has a strict security policy on your code and limited usage of JDK classes.  
For now, Google App Engine can only support java no more than 7.  
Actually, I spent two days to solve problem caused by Goole App Engine.
