
7. Run model training

Once some annotation has been done a segmentation model can be trained.  (The number of annotated tiles
required is not clear, it may be sufficient to use one or two as a start).

To run training, first set the following environment variables to specify how the annotation data
should be accessed, for example:

export ANNOTATION_CONFIG=highres_project/project_config.yaml
export GENERATE_SUBDIR_NUMBER=0

enter the virtual environment for the medical detection toolkit:
cd medicaldetectiontoolkit
. venv/bin/activate

make the annotation source accessible from python (set the folder accordingly):
# todo: change to put everything together in one folder and make accessible?
export PYTHONPATH=/workspace/annotation

then run training, specifying the project folder of the annotation system:
python3 exec.py --mode train --folds 0 --exp_source ../../annotation/mdt_experiment --exp_dir ../../annotation/highres_project/exp_output

This will run the training script and store the trained model under the experiment directory
(specified in exp_dir).

8. Perform inference using the trained model

Next the trained model can be run on additional source data tiles, to produce segmentations.
This can be run using "test" mode of the training tool, which can be run as follows:
# todo: is this correct?
python3 exec.py --mode test --folds 0 --exp_source ../../annotation/mdt_experiment --exp_dir ../../annotation/highres_project/exp_output

9. Perform annotation on generated data

In order to correct the model, the segmentations output from the model can be loaded as
initial annotations, and manually corrected.  To produce an annotation tile using generated annotations,
the following command can be used:

python3 get_annotation_piece.py --config_file highres_project/project_config.yaml --subdir 0

This is a variation on step 5 above, starting with a generated annotation instead of an empty one.
After a piece is generated, it can be loaded in Slicer, modified and saved.

After one or more annotations have been produced, repeat steps 6 to 9 accordingly, until the model
is producing acceptible segmentations.

10. Run inference on all tiles and produce a common segmentation of the dataset.

# todo: how is this done?

# todo: add something about using different subdirs.  can they be trained together? and used for
#       inference with the same model?

