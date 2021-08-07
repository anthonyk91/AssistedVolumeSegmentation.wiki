1. Produce an annotation tile and perform manual annotation

Run the script to produce a tile for annotation from the source data:

```
get_annotation_piece --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0 --preferred
```

This will generate an annotation tile and an empty segmentation file to record the annotation in, which is placed in the corresponding `sample_121431/inprogress` folder.  The `--preferred` flag indicates that a tile from the `tiles_of_interest` list in the config file should be chosen, which will select a tile from the list that is not already in the `inprogress` or `annotated` folders.  (If this flag is removed a random tile is chosen).  It is possible to choose a specific tile for annotation by passing `--index 5 1 3` as a parameter with the corresponding tile index.  To annotate tiles for different subdirectories of the project the `--subdir` parameter can be changed.  After producing a tile, the manual annotation is done by running for example:

```
Slicer $CURRENT_PROJECT/sample_121431/inprogress/27_39_27_data.nii.gz $CURRENT_PROJECT/sample_121431/inprogress/27_39_27_annot.seg.nrrd
```
This command is shown in the output when running the `get_annotation_piece.py` script, and can be launched automatically by setting the `--launch` parameter.

Examples of useful annotation tools in Slicer:
* To create an initial segmentation based on thresholding, create a new segment, and define it using
  the Threshold tool.  Choosing automatic threshold, minimum->auto and pressing Set, is a good way
  to get an initial segmentation based on an intensity threshold.  Then choosing apply will create
  a single segment based on the threshold.  This can be tidied up using Islands, Remove small islands.

  In order to create separate segments, it is possible to use Islands, Split islands to segments.
  (do this while the large initial segment is selected).  This will create separate segments based
  on isolated islands.

  A limitation of this approach is that many cell regions are connected, even by a small bridge.
  To create separate segments that have small bridges, first reduce the large segment using the
  Margin tool.  Select Shrink (3x3x3 is probably ok) and apply.  Then choose Islands, Split islands
  to create separate segments.  Each segment is now shrunk, but can be increased in size again
  using Margin, Grow.  (this has to be done separately on each segment).

  Missing segmentations can be defined manually by creating new segments (+ Add), and then drawing
  them manually.  Another useful tool is to draw a large, approximate region around the segment,
  then choose Threshold, and under Masking select Editable area: Inside Segment_x, and choose
  the segment with the larger rough area (then set the threshold and apply).  This can create a
  thresholded segment within the bounds of the rough area.  A useful approach for tidying up small
  pixel islands is to choose Islands, Keep selected island and choose the largest section.  Rough
  edges can be tidied up with Grow, Shrink (or Shrink, Grow).

2. Mark annotation piece as completed

After an annotation is completed, the piece needs to be marked as completed.  This trims the overlapping
boundary with neighbouring pieces, and places the resulting piece in `$CURRENT_PROJECT/sample_121431/completed`.

An example of how this is run is as follows:

```
set_piece_complete --config_file $CURRENT_PROJECT/project_config.yaml --subdir 0 --index 27 39 27 
```

The index number represents the tile number, and can be found from the file name of the tile that
was annotated.

This process can be repeated to produce manual annotations of several tiles, to cover various features present in the input.  If a tile is found that has problematic data, the files for the tile (`x_x_x_data.nii.gz` and `x_x_x_annot.seg.nrrd`) can be moved to the `excluded` folder (represented with the `excluded_piece_path` tag in the project config file).

Next step: [Performing Training](Performing-Training)

