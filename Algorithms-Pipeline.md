After reading this description of the pipeline, go to [Command Line Instructions](https://github.com/fetorres/video-query-algorithms/wiki/Command-Line-Instructions).  

The pipeline uses [Temporal Segment Networks (TSN)](https://github.com/yjxiong/temporal-segment-networks) code.

### Environment variables
- TSN_ROOT - the main TSN directory
- TSN_ENVIRON - the name of the conda environment for TSN calculations, if a conda environment is being used.  If not, the virtual environment for TSN code needs to be set up before running this pipeline. Our conda environment is documented [here (conda TSN environment)](https://github.com/PARC-projects/video-query-algorithms/wiki/TSN-conda-environment).


### build_wof_clips.py
Used to build all the RGB and warped optical flow jpeg files, and sort them into clips in a specified directory structure. The code is written to run on a GPU compute server.  

### calcSig_wOF_ensemble.sh

Used to compute features for all clips.  The features are stored in CSV files within a directory tree that branches first for each video and then for each CNN model used to compute features for the video. This script calls `calcSig_wOF.py`, which uses Temporal Segment Networks code to compute global_pool features for CNN defined in Caffe. If other options are desired, call `calcSig_wOF.py` directly, using calls like those in `calcSig_wOF_ensemble.sh`.

### create_db.py

Creates the Postgres "features", "cnn_streams", and "video_clips" tables, as well as load the "cnn_streams" table.  The cnn_streams table is just a lookup table, whose sole purpose is to avoid problems with possibly spelling or capitalizing stream names in different ways.

### load_db.py

Loads the "features" table, given CSV files with features from steps 1 and 2.

### compute_similarities.py

Computes similarity values for the similarity between a given reference clip and all other clips. All of the code in this repository is a work in progress, but this file, in particular, is currently being coded.