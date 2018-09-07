### Welcome to the Video Query Algorithms wiki!

#### Overview  
Video Query (Client, API and Algorithms) enables agile, user-in-the-loop mining of video datasets. Rather than requiring an upfront specification of actions and investment in labeling data for those actions, Video Query embraces early exploration of evolving questions and ideas. The effort spent increases only as the user iterates to, focuses down on, and validates a particular line of inquiry. Video Query enables agile browsing through a large dataset, in order to discover and zoom in on relevant data in a dynamic and interactive way.  

The Video Query Algorithms repository provides algorithms and code for 
* building a database of embedded CNN features from videos, 
* brokering search requests from the Video Query application,
* searching the database for video clips similar to a provided reference, and 
* updating the weighted criteria for selecting matches.  

Video Query API uses Video Query Algorithms to search for and propose matching video clips. Video Query Client is a frontend that uses endpoints at Video Query API.  Video Query API can also be used independently of Video Query Client. The broker in Video Query Algorithm polls the API for the process state of queries, and acts on those queries which are waiting for a new or revised set of matches.

#### Setup

After cloning this repository, you will be required to set the following Environment Variables to run this project

- API_CLIENT_USERNAME = a valid username for the API
- API_CLIENT_PASSWORD = password for user API_CLIENT_USERNAME
- [TSN_ROOT](Algorithms-Pipeline#environment-variables)
- [TSN_ENVIRON](Algorithms-Pipeline#environment-variables)
- BROKER_THREADING = True or False
  *  True:  each time the broker queries the API for new jobs, a new broker thread is also launched. this is the default.
  *  False: broker only checks once for jobs, then stops after executing any waiting jobs. Subsequent jobs won't be run until broker.py is manually run again, once per job.  This setting is for debugging.
- COMPUTE_EPS = a small number, e.g. 0.000003
- RANDOM_SEED = random integer for seeding the python random numbers. Setting this enables checking for reproducibility.  Example: "export RANDOM_SEED=73459912436"

One way to set these is to execute 
 
```bash set_environ.sh``` in Linux or  
```source set_environ.sh``` in MacOS,  

using a set_environ.sh file in your local video-query-algorithms main directory. Here is an example of 
a set_environ.sh file used for development:

```
#!/usr/bin/env bash
export TSN_ROOT='/data/torres/temporal-segment-networks'
export TSN_ENVIRON='TSN'
export API_CLIENT_USERNAME='your_username'
export API_CLIENT_PASSWORD='your_password'
export BROKER_THREADING='True'
export COMPUTE_EPS=.000003
export RANDOM_SEED=73459912436
```


#### Pages

 - [Algorithms pipeline](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Pipeline)
 - [Command line instructions to compute features and load into API database](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Compute-Video-Features)
 - [Database](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Database)
 - [Conda environment](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Conda)
 - [Broker](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Broker)

