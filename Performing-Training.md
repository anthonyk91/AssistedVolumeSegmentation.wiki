
7. Run model training

Once some annotation has been done a segmentation model can be trained.  (The number of annotated tiles required is not clear, it may be sufficient to use one or two as a start).

Before training, it is necessary to check/update the `data_stats` values in the `project_config.yaml` file for the project.  This can be done by running:

```
python3 -m find_stats --config_file=$CURRENT_PROJECT/project_config.yaml --subdir 0
```
(currently it requires a subdir to be specified and will only collect stats on that subdir, this [will be updated](https://github.com/anthonyk91/AssistedVolumeSegmentation/issues/7) to collect stats from all of the subdirs together)

To run training, first set the following environment variable to specify how the annotation data should be accessed, for example:

```
export ANNOTATION_CONFIG=$CURRENT_PROJECT/project_config.yaml
```

Create a folder for holding the output of the experiments, including saved models, and run training, specifying the project folder of the annotation system:

```
mkdir $CURRENT_PROJECT/exp_output
python3 -m exec --mode train --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/exp_output
```

This will run the training script and store the trained model under the experiment directory (specified in exp_dir).  Training will be performed using the annotated tiles from all of the project subdirectories, as they are considered as part of the same data distribution.  The `--folds 0` parameter specifies that one set of training will be run (additional folds are used to produce multiple training models for testing). If you want to look into more details of how the MDT program works there is more information in the [project repository](https://github.com/MIC-DKFZ/medicaldetectiontoolkit).

8. Perform inference using the trained model

Next the trained model can be run on additional source data tiles, to produce segmentations.
This can be run using "test" mode of the training tool, which can be run as follows:

```
export GENERATE_SUBDIR_NUMBER=0
python3 -m exec --mode test --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/exp_output
```
This will produce a number of generated tiles, which can be used for observing the output from the trained model and correcting the output to produce new annotations.  The number of tiles that will be produced is set by the `generate_number_tiles` parameter in the `project_config.yaml` file.  The environment variable `GENERATE_SUBDIR_NUMBER` specifies which data subdir should be used to produce generated segmentations from.

9. Perform annotation on generated data

In order to correct the model, the segmentations output from the model can be loaded as initial annotations, and manually corrected.  To produce an annotation tile using generated annotations, the following command can be used:

```
python3 -m get_annotation_piece --read_generated --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0
```

This is a variation on step 5 above, starting with a generated annotation instead of an empty one. After a piece is generated, it can be loaded in Slicer, modified and saved, and then marked as completed when finished.

After one or more annotations have been produced, repeat steps 6 to 9 accordingly, until the model
is producing suitable segmentations.

10. Run inference on all tiles and produce a common segmentation of the dataset.

The next step is to run the trained model on the full source data, producing annotations for each tile and storing the results into a common array, which is recorded in an HDF5 file.  This can be run as follows:
```
export GENERATE_FULL=1
python3 -m exec --mode test --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/exp_output
```
This will generate an annotation for each tile and record it in a common array in HDF5 format, for example `$CURRENT_PROJECT/sample_121431/generated_data.h5`.  This will run on each subdir of the data and produce a separate output file for each subdir.  Currently generating full output is supported for semantic segmentation with one class.