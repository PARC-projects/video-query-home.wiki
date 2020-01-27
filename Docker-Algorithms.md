For the Algorithms pipeline, we use three Docker containers:  

* Container to compute deep neural net features for a video collection, 
  
* Load_DB Container to load the video data into the Agile Video Query database, and 

* Broker Container for running broker.py (for updating queries).  
  
Before using the containers, make sure that the trained models and prototxt files being used by src/features_GPU_compute/calcSig_wOF_ensemble.sh are in the src/features_GPU_compute/models folder.

### 1. Container to compute deep neural net features

* Build the image for this container from the main video-query-algorithms/ folder:  
```docker build -t avq_compute_dnn_features .``` 
* Start up a new container in interactive mode:
   ```
  docker run -it --name <name, optional> --runtime=nvidia -v <folder with video collections>:/video_data avq_compute_dnn_features
   ```  
  where ```<folder with video collections>``` is the path of the folder containing your video collections. It should have subdirectories that contain the videos. 
   ```
  <folder with video collections>
    |--video_collection_1
      |--video1.mp4
      |--video2.mp4
    |--video_collection_2
      |--video3.mp4
      |--video4.mp4
      etc.
   ```  
   File and subdirectory names cannot contain spaces. If necessary, execute 
   ```find . -type f -name "* *.xml" -exec rename "s/\s/_/g" {} \;``` 
   to remove spaces from names.

* From within the container, follow the documentation at [Compute Video Features](Algorithms-Compute-Video-Features) for steps 
[1. build_wof_clips.py](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Compute-Video-Features#1-build_wof_clipspy) and [2. calcSig_wOF_ensemble.sh](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Compute-Video-Features#2-calcsig_wof_ensemblesh).

* Exit the container. 

* For subsequent sessions restart the container using ```docker start -it <container name>```

### 2. Load_DB container

* Build the image for this container from the main video-query-algorithms/ folder:  
```docker build --file Load_DB_Dockerfile -t avq_load_db .``` 
* Start up a new container in interactive mode:
   ```
  docker run -it --name <name, optional> -v <folder with video collections>:/video_data avq_load_db
   ```  
  where ```<folder with video collections>``` is the path of the folder containing your video collections and the video features computed in step 1 above. It should have subdirectories for videos and a separate subdirectory for video features. 
   ```
  <folder with video collections>
    |--video_collection_1
      |--video1.mp4
      |--video2.mp4
    |--video_collection_2
      |--video3.mp4
      |--video4.mp4
    |--video_features
   ```  

* From within the container, follow the documentation at [Compute Video Features](Algorithms-Compute-Video-Features) for step  
[3. load_db.py](https://github.com/PARC-projects//video-query-home/wiki/Algorithms-Compute-Video-Features#3-load_dbpy). 

* Exit the container. 

* For subsequent sessions restart the container using ```docker start -it <container name>```

### 2. Broker container

* In broker.py, set BASE_URL to the url for the API.

* Build the image for this container from the main video-query-algorithms/ folder:  
```docker build --file Broker_Dockerfile -t avq_broker .``` 
* Start up a new container:
   ```
  docker run avq_broker
   ```  
