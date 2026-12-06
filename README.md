# metashape_batch_process

Time-series photosets of individual coral colonies unlocks the tracking of key morphological and growth related traits (ex. linear extension, volume, surface area, convexity, and interstitial space) using colony-level photogrammetry, with greater precision and accuracy than by hand methods. However, robust experimental designs and replicate structures often require that hundreds of specimens are imaged in single sessions or timepoints. With repeat imaging on the horizion for time series datasets, processing 2D image sets into 3D models by hand in structure from motion (SfM) software graphical user interfaces (GUI) becomes unmanagable. In the Cnidarian Evolutionary Ecology (CEE) Lab at the University of Southern California, we solve this by leveraging custom scripts to batch process hundreds of scaled (and optionally, locally centered) 3D models using command-line Agisoft Metashape. 

Models can be batch processed in two main ways:
1. Locally via script activation in the GUI console (referred to herein as GUI workflow)
2. Remotely via a high performance computing (HPC) system (referred to herein as HPC workflow)

Both the GUI and HPC workflows utilize a template processing script which runs in sequence until all photosets organized within a selected timepoint/project directory have been processed, thus requiring only one Metashape license for batch processing. In other words, each coral outplant or fragment MUST have its own, uniquely named folder of photographs, all housed within a parent directory. 

Models are automatically scaled during processing according to the distances between unique Agisoft Metashape markers in the target region (more below). Outputs include Metashape specific 3D model files (.psz), build reports (.pdf), and shape/accessory files (.jpg, .mtl, .obj) for use in other 3D model viewing and phenotyping softwares, such as MeshLab.
<br>
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
The template scripts utilized for batch processing 3D models with either workflow (GUI or HPC) vary slightly by the photoset type — in the CEE Lab, we collect and process three types of photosets:

1. **SCOUPR**: Manually collected images of corals outplanted to a reef environment, imaged while on scuba with a SCOUPR (Scaling and Color Object for Underwater Photogrammetry Reference) in view. Scalebar stickers adhered to the arms of the SCOUPR allow for automatic scaling during model construction. Please see https://www.protocols.io/view/image-capture-for-3d-photogrammetry-of-stony-coral-c9qkz5uw for in-water image capture details and SCOUPR construction. P.S. SCOUPRs were formally known as "Adjustables". If you see the word "Adjustable" in any script, it can be replaced with "scoupr".

2. **Fragrammeter**: Automatically captured image sets of live coral fragments reared on plugs in an aquaria system or small skeletons, imaged with the custom built Fragrammeter imaging station. Corals are placed within a custom 3D printed holder  during in-air imaging. The holder features Metashape target scalebars and small corner markers which allow for automatic scaling and the construction of a local coordinate system for model alignment across sequential timepoints (ie. centering). Please see https://www.protocols.io/edit/the-fragrammeter-an-open-source-instrument-to-phot-g8qebzvtf for details on the Fragrammeter.
   
3. **Rack:** Manually captured images of up to 10 corals held within a custom rack to increase throughput (can be used both in-water and in-air). This method relies on the ability for coral fragments to be physically moved and momentarily secured in the rack holders. This method is much less commonly used.
<br>
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
When navigating this GitHub, you must FIRST select your image set type (scoupr, fragram, rack) and THEN select your processing method (GUI or HPC). 

The GUI workflow requires only one script, which loops through template processing instructions. It is run by loading the batch processing script into the Metashape GUI ([Tools] > [Run Script...]) and selecting the corresponding scalebar / coordinate system files.  where the XXX is replaced with the name of the image set type (more on this below, ex. scoupr or fragram) 
- **XXX_template_singlemodel.py**: template python script for processing a single model using Metashape on the command-line
- **XXX_batch_processing_mac.py**: batch processing script (designed according to XXX_template_singlemodel.py)

Meanwhile, the HPC processing pipeline physically duplicates the template script and prepares a slurm submission script using the following three scripts. Please see https://www.protocols.io/edit/batch-processing-scaled-3d-models-using-agisoft-me-haiwb2cff for support in setting up and running the HPC workflow.
- **XXX_template.py**: template python script for running Metashape on the command line
- **buildscripts_XXX.sh**: bash commands which duplicate the template script, populate variables, serially replace the photoset name, and generate the final slurm script
- **template_MetashapeJobSubmit.slm**: final script for job submission

In addition to containing the necessary scripts for batch processing, each image type x workflow selection contains printable scalebars, example scalebar text files, example image sets and models.
<br>
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
Scripts were originally written and tested on Metashape 1.8.3 and 2.2.1, however 2.2.1 scripts should work for 2.0+. 
**v2** batch processing release by Maya Gomez (migomez@usc.edu) <br>
**v1** release by Wyatt Million: https://github.com/wyattmillion/Coral3DPhotogram
