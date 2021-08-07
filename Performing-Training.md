
1. Run model training

Once some annotation has been done a segmentation model can be trained.  (The number of annotated tiles required is not clear, it may be sufficient to use one or two as a start).

Before training, it is necessary to check/update the `data_stats` values in the `project_config.yaml` file for the project.  This can be done by running:

```
find_stats --config_file=$CURRENT_PROJECT/project_config.yaml --subdir 0
```
(currently it requires a subdir to be specified and will only collect stats on that subdir, this [will be updated](https://github.com/anthonyk91/AssistedVolumeSegmentation/issues/7) to collect stats from all of the subdirs together)

To run training, first set the following environment variable to specify how the annotation data should be accessed, for example:

```
export ANNOTATION_CONFIG=$CURRENT_PROJECT/project_config.yaml
```

Create a folder for holding the output of the experiments, including saved models, and change to the `medicaldetectiontoolkit` path, which is necessary for running experiments.  The training output path should correspond with the path given under `generator_output_path` in `project_config.yaml`.  Then run training, specifying the project folder of the annotation system:

```
mkdir $CURRENT_PROJECT/training_output
cd $AVS_PATH/3rdparty/medicaldetectiontoolkit
python3 -m exec --mode train --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/training_output
```

This will run the training script and store the trained model under the experiment directory (specified by `--exp_dir``).  Training will be performed using the annotated tiles from all of the project subdirectories, as they are considered as part of the same data distribution.  The `--folds 0` parameter specifies that one set of training will be run. If you want to look into more details of how the MDT program works there is more information in the [project repository](https://github.com/MIC-DKFZ/medicaldetectiontoolkit).

If a second stage of training is performed, for example after training one model then producing updated annotations and then training a second model, it is possible to specify a different training output directory, such as using `--exp_dir $CURRENT_PROJECT/training_output2`.  Note that if a different training folder is used the `generator_output_path` in `project_config.yaml` should be updated accordingly, so that the appropriate output folder can be used, for example for creating annotations from generated tiles.

2. Perform inference using the trained model

Next the trained model can be run on additional source data tiles, to produce segmentations.
This can be run using "test" mode of the training tool, which can be run as follows:

```
python3 -m exec --mode test --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/training_output
```
This will produce a number of generated tiles, which can be used for observing the output from the trained model and correcting the output to produce new annotations.  The number of tiles that will be produced is set by the `generate_number_tiles` parameter in the `project_config.yaml` file.  Note that this cannot be set too high as it will use a lot of memory, as the output of each generated tile is held in memory until all tiles are produced, to perform output using an ensemble of models.  If more generated tiles are required, it is better to run the process multiple times.

If preferred tiles are specified under `tiles_of_interest` in the `project_config.yaml` file, these tiles will be used for generation (skipping any that are already in `inprogress` or `annotated`).  Otherwise random tiles will be chosen.  The environment variable `GENERATE_SUBDIR_NUMBER` can be used to specify which subdir tiles will be selected from (eg `GENERATE_SUBDIR_NUMBER=0`).


3. Perform annotation on generated data

In order to correct the model, the segmentations output from the model can be loaded as initial annotations, and manually corrected.  To produce an annotation tile using generated annotations, the following command can be used:

```
get_annotation_piece --read_generated --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0
```

This is a variation on the previously described step 1 in [Performing Annotation](Performing-Annotation), starting with a generated annotation instead of an empty one. After a piece is generated, it can be loaded in Slicer, modified and saved, and then marked as completed when finished.

After one or more annotations have been produced, repeat the steps including marking the annotation pieces as completed (see [Perform Annotation](Perform-Annotation) ), and performing training/inference above, until the model
is producing suitable segmentations.

4. Run inference on all tiles and produce a common segmentation of the dataset.

The next step is to run the trained model on the full source data, producing annotations for each tile and storing the results into a common array, which is recorded in an HDF5 file.  This can be run as follows:
```
export GENERATE_FULL=1
python3 -m exec --mode test --folds 0 --exp_source $AVS_PATH/mdt_experiment --exp_dir $CURRENT_PROJECT/exp_output
```

This will generate an annotation for each tile and record it in a common array in HDF5 format, for example `$CURRENT_PROJECT/sample_121431/generated_data.h5`.  This will run on each subdir of the data and produce a separate output file for each subdir.  If only a single subdir should be used to produce output for, the environment variable `GENERATE_SUBDIR_NUMBER` can be set before running, eg `GENERATE_SUBDIR_NUMBER=0`. (Currently generating full output is supported for semantic segmentation with one class.). The generated data in the `generated_data.h5` file can then be used for further analysis of the segmented regions.

The full generated data array can be too large to open as a visualisation, so it is possible to produce a reduced version as an overview.  This can be done with the following command:
```
get_data_overview --config_file $CURRENT_PROJECT/project_config.yaml --generated_data $CURRENT_PROJECT/sample_121431/generated_data.h5 --generated_data_output $CURRENT_PROJECT/sample_121431/generated_data_overview.seg.nrrd
```
This will produce a downsampled version of the generated data as a segmentation file, which can then be opened in Slicer for visualising the generated output.  It is also possible to open the overview volume with it for comparison (eg `$CURRENT_PROJECT/sample_121431/overviews/sample_stack.nii.gz`, see [Creating a new project](Creating-a-new-project), as they should correspond.
