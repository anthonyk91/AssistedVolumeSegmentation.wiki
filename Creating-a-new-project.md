The following steps can be used to create a new project.  We will assume that the AVS code is installed in `~/workspace/AssistedVolumeSegmentation` and we will be creating our project under `~/workspace/avs_projects/`.

1. Create a project directory and a sample project config:

```
mkdir ~/workspace/avs_projects/highres_data
cd ~/workspace/avs_projects/highres_data
cp ~/workspace/AssistedVolumeSegmentation/sample_project_config.yaml project_config.yaml
```
Edit the project config file to set various parameters, for example to specify where the source data is located.  The project config file
is commented to describe each of the parameters.

2. Create overview of a sample

example:
python3 get_data_overview.py --config_file sample_project_defined/project_config.yaml --subdir 0

This specifies a "subdir" number, which (seems to) correspond with a data source
specification in the project config file.  There is a list of source directories and
corresponding names (subdir names?), which can be referred do by an index, which is
the subdir number used in the above parameters.

This produces an overview volume, which is the source data with reduced resolution.
In this case this is written to sample_project_defined/sample_121343/overviews/sample_stack.nii.gz
It also creates an initial coverage annotation, which is used to define the valid
regions, which will be used for annotation and segmentation.  In this case this is
generated in sample_project_defined/sample_121343/overviews/sample_stack.seg.nrrd

3. Perform coverage annotation

The next step is to manually define the valid regions within the volume.  Slicer can
be run from the command line with the data and initial coverage annotation file,
which allows changes to be saved directly into the coverage file.  (or the files can
be opened manually in Slicer).

example launch command (full paths removed):
Slicer sample_project_defined/sample_121343/overviews/sample_stack.nii.gz sample_project_defined/sample_121343/overviews/sample_stack.seg.nrrd

We want to annotate one segment object that defines the covered region.  This is done
in the "Segment Editor" mode (chosen from the drop down menu).  It may also help to
change to "Red slice only" view (or similar) to get a larger view rather than viewing
from each dimension.

It is probably good to browse the data first to find which regions are well defined,
you can zoom in using ctrl+mouse wheel, and move up/down slices using the mouse wheel.

-> looking at sample_121343 it seems that the reduced resolution overview is not
great for identifying well defined regions, as the downsampling makes the necessary
detail hard to see.  so maybe it is necessary to define valid regions differently.

another option is to define validity along with cell annotation.  eg define coverage
as the whole sample region (as previously), and then add an extra step before cell
annotation to define valid regions.  or add a special annotation object to define
valid regions.

For now we can focus on working with valid data, for example using high resolution data,
or working on lower resolution data assuming it is ok.

Todo: Manual annotating currently seems to have an inconvenience, where if Slicer is run with the sample
 coverage segmentation, it suggests to save the file again later under a different name, eg
 saving it as sample_stack_1.seg.nrrd instead of sample_stack.seg.nrrd .  This doesn't seem to
 occur for tile annotations, so maybe it is a property of the sample seg file that has been
 created

4. Find the annotation piece map

Run the script to generate the annotation tile map from the coverage segmentation

python3 find_annotation_pieces.py --config_file sample_project_defined/project_config.yaml --subdir 0

An optional task that can be performed after finding the annotation piece map is to produce a copy
of the source data using tiles just within the defined region.  This creates tiles of the source
data, stored in sample_project/sample_121431/sources (or whatever the name of the subdir folder is).
This is generally a fair bit smaller in storage size than the original source.  This is done by
running:

python3 map_source_data.py --config_file sample_project_defined/project_config.yaml --subdir 0

(If the size of the tiles has not been checked yet it may be best to create an annotation piece
from step 5 and view it, to see if the size of the tile is suitable for annotation.  If the size
needs changing, just update the project_config file, delete any tiles in the inprogress or sources
folders and run step 4. again).