# Assisted Volume Segmentation

This page gives an overview of how these tools can be used to perform assisted segmentation of volumetric data, where no initial labelling is provided, and the user can provide some annotations and use it to train a model to segment the data.

The basic overview of the process is that there is some data in 3D volume format (an array of voxels) that needs to be segmented, which may be quite large volumes (such as 3000 voxels cubed), and may include multiple samples.  The general process is as follows:
1. Generate overview: The Assisted Volume Segmentation (AVS) tools are first used to produce an overview, which is a reduced volume representation of a sample.  
2. Annotate overview: The overview is loaded into [3D Slicer](https://www.slicer.org/), and the user performs an annotation to define the region of interest of the sample.  An example of a slice of an overview annotation is as follows:
<center><img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/overview_annotation.png" alt="overview annotation slice" width=300></center><br>

3. Perform tile annotation: The AWS tools are used to extracted one or more pieces from the source data and an empty annotation, and this is loaded into Slicer to produce an annotation of the piece.  This can be repeated to cover a number of initial annotated tiles.  Annotation can be performed as instance segmentation or semantic segmentation.
<img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/instance_slice.png" alt="instance annotation slice" height=300>
<img src="https://github.com/anthonyk91/AssistedVolumeSegmentation/blob/main/assets/instance_3d.png" alt="instance annotation 3d" height=300><br>

4. Perform training: The data is fed into the [Medical Detection Toolkit](https://github.com/MIC-DKFZ/medicaldetectiontoolkit) to perform training of a segmentation model from the source data.

5. Generate annotations: A number of tiles with generated annotations are produced using the model.  These are manually corrected to improve the segmentation, and then saved as annotated tiles.

6. Repeat annotation and training: Repeat the process of annotation, for example correcting generated annotations, or selecting additional samples, to repeat steps 3-5.

7. Generate full segmentation: The trained model can be applied on a larger set of data to produce a full segmentation.

##  Installation

Install 3D Slicer, by following the [installation instructions](https://download.slicer.org/).

Find a suitable project directory and clone the AVS git repository:
```
# for example we will assume we are in the ~/workspace directory at this point.
git clone https://github.com/anthonyk91/AssistedVolumeSegmentation.git
cd AssistedVolumeSegmentation
export AVS_PATH=`pwd`
```
Next the python virtual environment needs to be created, and to install the dependent packages.  We will create a projects folder and create the virtual environment folder under it.  This assumes that `venv` is installed with python.  The current approach has been tested on python3.9, there should be some flexibility with python versions however the package versions in `requirements.txt` may need editing.
```
# go back to the ~/workspace directory for example, and create a projects folder
cd ..
mkdir avs_projects
cd avs_projects
# now create the virtual environment and activate it
python3 -m venv venv
. venv/bin/activate
# install the packages.  we will use the requirements file that has been tested on python3.9
pip3 install -r $AVS_PATH/requirements.txt
# add a path to the AVS directory so it is accessible in the python path from the virtual environment. this creates a .pth
# file containing the path to the AssistedVolumeSegmentation directory, and then moves it to the venv/lib/python3.?/site-packages path
echo $AVS_PATH > AssistedVolumeSegmentation.pth
mv AssistedVolumeSegmentation.pth `python3 -m site --user-site`
```
Get the [MedicalDetectionToolkit project](https://github.com/MIC-DKFZ/medicaldetectiontoolkit) (MDT).  This can be done either by cloning or downloading a zip.  The MDT project is only necessary for installing on a machine used for running training/inference of models (it is not needed for annotation.  Installing MDT will require CUDA to be installed.

To install MDT we need to check out a specific commit, and apply a patch, which can be done as follows:
```
cd $AVS_PATH/3rdparty

# use either method 1, by git clone:
git clone https://github.com/MIC-DKFZ/medicaldetectiontoolkit.git
git -C medicaldetectiontoolkit checkout 87f279e
rm -rf medicaldetectiontoolkit/.git

# or method 2, by zip:
# wget https://github.com/MIC-DKFZ/medicaldetectiontoolkit/archive/87f279e.zip
# unzip 87f279e.zip
# ln -s medicaldetectiontoolkit-87f279eca3a33920a535f82ae40014fec6e82418 medicaldetectiontoolkit


# now apply patch
patch -p0 < mdt_torch1x.patch

# and install the package
cd medicaldetectiontoolkit
python3 setup.py install
```

Next we can continue with [Creating a new project](Creating-a-new-project)