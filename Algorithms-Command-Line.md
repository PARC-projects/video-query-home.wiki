## Steps

- [set up environment variables](https://github.com/PARC-projects/video-query-algorithms/wiki/Command-Line/_edit#set-up-environment-variables)
- [build_wof_clips.py](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#build_wof_clipspy)
- [calcSig_wOF_ensemble.sh](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#calcsig_wof_ensemblesh)
- [create_db.py](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#create_dbpy)
- [load_db.py](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#load_dbpy)
- [compute_similarities.py](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#compute_similaritiespy)
  - [compute_similarities](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#compute_similarities)
  - [compute_score](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#compute_score)
  - [determine_matches](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#determine_matches)
  - [optimize_weights](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line#optimize_weights)

### set up environment variables
If these variables have not already been set:  
For MacOS,
`source set_environ.sh`  
For Linux, `bash set_environ.sh`

### build_wof_clips.py

```bash
python tools/build_wof_clips.py SRC_FOLDER OUT_FOLDER --num_worker NUM_WORKER  --new_width 340 --new_height 256 2>local/errors.log
```

*	SRC_FOLDER
    * Folder with videos we will use to build clips.
    * e.g. `Videos/`
*	OUT_FOLDER
    * The output folder that will be populated with the frames and warped optical flow images. There is a subdirectory for each video, holding the jpg frames and optical flow images for that video sorted into clips.
    * e.g. `Video_clips/`
    * Produces a subdirectory structure of the form  
      `OUT_FOLDER/{video name}/clip_{clip number}/{img, flow_x, or flow_y}_{frame number}.jpg`
*	NUM_WORKER
    * The number of CPU's to spread the work across. 16 seems to be a good number if there are 16 or more videos and 16 or more CPU cores available, and fewer GPUs.  Higher is not always faster, as getting files on and off the GPUs can be rate limiting.  There will not be more CPU processes than the number of videos, so NUM_WORKER greater than the number of videos has no effect.
    * default = `16`
*	errors.log can be substituted with a more specific name.  The program will not overwrite an existing file.
*	Run in the temporal segment networks directory within the [conda TSN environment](https://github.com/PARC-projects/video-query-algorithms/wiki/TSN-conda-environment) (or equivalent virtualenv).

### calcSig_wOF_ensemble.sh

```
bash calcSig_wOF_ensemble.sh SRC_FOLDER_2 OUT_FOLDER_2 NUM_WORKER
```
* SRC_FOLDER_2
    * The folder with jpeg RGB and warped optical flow images. Normally this folder is the same as OUT_FOLDER from step 1.  The folder is structured as SRC_FOLDER_2/{video names}/{clip folders}/*.jpg.
* OUT_FOLDER_2
    * The root folder for the computed features. 
    * e.g. `Video_features/`   
    * the subdirectory structure is  
      `OUT_FOLDER_2/{video name}/{CNN model name}/{feature type}_{feature name}_features.csv`
* NUM_WORKER
    * The number of GPU processes.  Can be greater than the number of GPUs as long as the jobs fit in the GPU memory.  
    * NUM_WORKER <= min(number of clips per video, number of CPU cores) is the guideline.

### create_db.py

```bash
python create_db.py
```

In the app, the models and migrations do this job.  I am keeping create_db.py here because it is a record of the db spec I am using.

### load_db.py

``` bash
python load_db.py
```

This program loads the "video_clips" and "features" tables.  Currently, the parent directory for the features needs to be typed into load_db.py, but I will change that so it is an argument of load_db.py.  Normally parent_dir is the same as OUT_FOLDER_2 from step 2.

### compute_similarities.py

```bash
python compute_similarities.py
```

> ^ Will run the code for a default video name and reference clip hardcoded in "main". I am using this for testing, it is not meant to be something the app does.

`compute_similarities.py` contains the following functions.

#### compute_similarities

*Input*

```python
compute_similarities(ref_video, ref_clip, search_set='all', streams=('rgb','warped_optical_flow'), feature_name='global_pool', clip_duration=10)
```

*Output*

``` python
avg_similarities = {
  video_clip_id: {
    stream_type: [<avg similarity>, <number of items in ensemble>]
  }
}
```

#### compute_score

*Input*

```python
compute_score(similarities, weights={'rgb':1.0, 'warped_optical_flow':1.5})
```

*Output*

```python
scores: {
  <video_clip_id>: score
}
```

Where `<video_clip_id>` is the id primary key in the video_clips table.

#### determine_matches

*Input*

``` python
determine_matches(scores, threshold=0.8)
```

*Output*

```python
match_indicator: {
  <video_clip_id>: <True or False>
}
```

#### optimize_weights

*Input*

```python
optimize_weights(similarities, user_matches, streams=('rgb', 'warped_optical_flow'))
```

*Output*

```python
scores: {
   <video_clip_id>: score
}
new_weights: {
  <stream>: weight
}
threshold_optimum
```

* `<video_clip_id>` is the id primary key in the video_clips table.
* There should be an entry for every item in streams.
* The real value of computed threshold to use to separate matches from non-matches
