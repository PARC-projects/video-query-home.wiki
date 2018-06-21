TODO:
- Top-level description
- Getting Started step-by-step example

----

## Welcome to the video-query-home wiki!

Software for agile example-driven search of video datasets. 

_**How it works:**_ The user provides an example of a
video clip of interest, and the software searches for and returns examples of similar clips. 
The user then gives feedback
on which results match the user's intended search goal. Based on the user's feedback, the software performs another 
round of search. After a reasonable number of rounds, the design intent is for the software to be able to 
query the entire dataset for all matching clips and achieve a high degree of accuracy. 

The collaborative search approach
is more agile than conventional supervised learning of video actions.  It does not require an upfront specification
of the actions of interest, nor a large upfront investment in labeling data. The collaborative search can also help a user discern what aspects of the video clips
are important to match, since the user can experiment while giving feedback. 

_**Software architecture:**_ The front end is an Angular 6.x web application. It calls the RESTful Video Query API, 
which uses Video Query Algorithms to perform deep learning calculations. 
The API can also be used independently of the front end. 

![High level software architecture](https://github.com/PARC-projects/video-query-home/blob/documentation/high-level-architecture.png)

## Getting started

Clone the following three Video Query repositories on appropriate servers:
- [Video Query Client](https://github.com/PARC-projects/video-query-client-web)
- [Video Query API](https://github.com/PARC-projects/video-query-api)
- [Video Query Algorithms](https://github.com/PARC-projects/video-query-algorithms)

Then follow the instructions below for setting up and running each server:

- [Web Client](Web-Client)
  - [Setup](Web-Client-Setup)
- [API](Api)
  - [Setup](Api-Setup)
  - [Database](Api-Database)
- [Algorithms](Algorithms)
  - [Pipeline](Algorithms-Pipeline)
  - [Command Line](Algorithms-Command-Line)
  - [Database](Algorithms-Database)
  - [Conda](Algorithms-Conda)
  - [Broker](Algorithms-Broker)