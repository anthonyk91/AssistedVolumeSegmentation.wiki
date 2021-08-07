The following steps can be used to create a new project.  We will assume that the AVS code is installed in `~/workspace/AssistedVolumeSegmentation` and we will create a folder for projects under `~/workspace/AssistedVolumeSegmentation/projects/`.

1. Create a project directory and a sample project config (correcting paths as necessary):

```
# we will create a projects folder under the AVS folder
mkdir projects
cd projects

export PROJECTS_PATH=$AVS_PATH/projects
mkdir $PROJECTS_PATH/highres_data
export CURRENT_PROJECT=$PROJECTS_PATH/highres_data
cp $AVS_PATH/sample_project_config.yaml $CURRENT_PROJECT/project_config.yaml
```
(the environment variables like `$CURRENT_PROJECT` are mostly shown just for convenience)

Edit the project config file to set various parameters, for example to specify where the source data is located.  The project config file
is commented to describe each of the parameters.

2. Create overview of a sample

An overview is a reduced resolution representation of the source data, which can be loaded into memory to annotate the region of interest.  The command for generating an overview is as follows.  This assumes we have activated the virtual environment, which makes the convenience scripts like `get_data_overview` available to run.

```
get_data_overview --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0
```
This specifies a "subdir" number, which corresponds with a data source specification in the project config file (the number corresponds with the order in the list).

This produces an overview volume for the sample, which is the source data with reduced resolution. In this case this is written to `$CURRENT_PROJECT/sample_121431/overviews/sample_stack.nii.gz`.  It also creates an initial coverage annotation, which is used to define the valid regions, which will be used for annotation and segmentation.  In this case the (empty) annotation file is generated in `$CURRENT_PROJECT/sample_121431/overviews/sample_stack.seg.nrrd`.

3. Perform coverage annotation

The next step is to manually define the valid regions within the volume.  Slicer can be run from the command line with the data and initial coverage annotation file, which allows changes to be saved directly into the coverage file.  (or alternatively the files can
be opened manually in Slicer).

example launch command:
```
Slicer $CURRENT_PROJECT/sample_121343/overviews/sample_stack.nii.gz $CURRENT_PROJECT/sample_121343/overviews/sample_stack.seg.nrrd
```
it is also possible to do this launch directly from the `get_data_overview` script (and also `get_annotation_piece`) by passing `--launch` as a parameter.

We want to annotate one segment object that defines the covered region.  This is done in the "Segment Editor" mode (chosen from the drop down menu).  It may also help to change to "Red slice only" view (or similar) to get a larger view rather than viewing
from each dimension.

Perform annotation to define the region of interest by creating one segment and marking all of the region of interest within the segment.  This can be done by manual drawing such as using "Paint" and "Erase" tools (a sphere brush can help), or by defining individual layers at a time using "Level tracing" to define the boundary of the region of interest, along with "Fill between slices" to interpolate between layers (this is a fast method if it works on the data).  If you are unable to draw regions to define the segment, check that the "Master volume" is set to the data volume, and that under "Specify geometry" (the cube button to the right of Master volume) the "Source geometry" is set to the data layer.

When an annotation has been produced, save the annotation by clicking Save, ensure that the annotation data is chosen (eg `sample_stack.seg.nrrd`) and save the file (it is not necessary to save the scene file, but can be useful in some cases).  If the segmentation file name has been changed (Slicer does this in some cases) its easiest to change it back to `sample_stack.seg.nrrd`, but just make sure that the saved overview annotation corresponds with the filename in the `project_config.yaml` file (and note it expects the same filename for each subdirectory).

An example of an annotated overview is as follows, showing a slice and a 3D representation:

<img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/overview_annotation.png" alt="overview annotation slice" height=300>
<img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/overview_3d.png" alt="overview annotation 3d" height=300><br>

4. Identify tiles of interest

In order to choose appropriate tiles to annotate, it helps to identify significant features in the data, and select these regions for annotation or for verifying generated data.  Using the overview visualisation of the data, a number of areas of interest in the data can be chosen.  It is good to select typical features, different variations of features in the data, boundary regions, and also unusual features, to select an informative set of tiles for annotating and verifying.

To identify a position of interest, go to the Segment Editor view in slicer (or any other view where you can see the coordinates displayed), with the overview volume loaded (eg from the previous step).  Move the mouse to a position with a feature of interest, and the coordinates of the position in the volume will be displayed in the bottom left corner, as follows.

<img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/interest_coords.png" alt="identifying coords of a feature of interest" height=200><br>

Two sets of coordinates are shown, here either (679.6, 2458.5, 1076.0) or (277, 1003, 439).  The first coordinates are in voxel coordinates in the source volume, and the second are in coordinates in the reduced overview volume.  Either can be used, as long as the setting for `tiles_of_interest_units` in the `project_config.yaml` file is set correctly (ie `"source"` or `"overview"`).  Features of interest can be recorded in the project config file under `tiles_of_interest:`.  Each position recorded represents a tile, ie the corresponding tile that the specified position is within.  The subdirectory number is also recorded for each position, and notes for each tile can also be recorded as comment, for example:
```
tiles_of_interest:
 - 0 518 271 249 # corner region, with some large cells
 - 0 351 555 831 # less dense region
 - 0 683 412 342 # large cells
```

5. Find the annotation piece map

After the covered region has been defined, a map of the tiles that are within the covered region is produced.  Run the following script to generate the annotation tile map from the coverage segmentation:

```
find_annotation_pieces --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0
```

An optional task that can be performed after finding the annotation piece map is to produce a copy of the source data using tiles just within the defined region.  This creates tiles of the source data, stored in `$PROJECTS_PATH/highres_data/sample_121431/sources` (or whatever the name of the project and subdir folder is). This is generally a fair bit smaller in storage size than the original source.  This can be done by running:

```
map_source_data --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0
```

(If the size of the tiles has not been checked yet it may be best to create an annotation piece from step 5 under Performing Annotation and view it, to see if the size of the tile is suitable for annotation.  If the size needs changing, just update the project_config file, delete any tiles in the inprogress or sources folders and run step 4. again).

Next step: [Performing Annotation](Performing-Annotation)
