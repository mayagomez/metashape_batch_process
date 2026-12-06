# metashape_batch_process

Time-series photosets of individual coral colonies unlock the tracking of key morphological and growth related traits (ex. linear extension, volume, surface area, convexity, and interstitial space) using photogrammetry. However, robust experimental designs and replicate structures often require that hundreds of specimens be imaged in single sessions. With repeat imaging on the horizon for time series datasets, processing 2D image sets into 3D models one-at-a-time in structure from motion (SfM) software graphical user interfaces (GUI) becomes unmanagable. In the Cnidarian Evolutionary Ecology (CEE) Lab at the University of Southern California, we solve this by leveraging custom scripts to batch process hundreds of scaled (and optionally, locally centered) 3D models using command-line Agisoft Metashape. 

Models can be batch processed using two system options, differing slightly in their workflow:
1. Locally via script activation in the GUI console (referred to herein as GUI workflow)
2. Remotely via a high performance computing (HPC) system (referred to herein as HPC workflow)

Both the GUI and HPC workflows utilize a template processing script which runs in sequence until all photosets organized within a selected timepoint/project directory have been processed, thus requiring only one Metashape license for batch processing. In other words, each coral outplant or fragment MUST have its own, uniquely named folder of photographs, all housed within a parent directory. 

Models are automatically scaled during processing according to the distances between unique Agisoft Metashape markers in the target region (more below). Outputs include Metashape specific 3D model files (.psz), build reports (.pdf), and shape/accessory files (.jpg, .mtl, .obj) for use in other 3D model viewing and phenotyping softwares, such as MeshLab.
<br>
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
The template scripts utilized for batch processing 3D models with either workflow (GUI or HPC) also vary slightly by the photoset type — in the CEE Lab, we collect and process three types of photosets:

1. **SCOUPR**: Manually collected images of corals outplanted to a reef environment, imaged while on scuba with a SCOUPR (Scaling and Color Object for Underwater Photogrammetry Reference) in view. Scale bar stickers adhered to the arms of the SCOUPR allow for automatic scaling during model construction. Please see https://www.protocols.io/view/image-capture-for-3d-photogrammetry-of-stony-coral-c9qkz5uw for in-water image capture details and SCOUPR construction. P.S. SCOUPRs were formally known as "Adjustables". If you see the word "Adjustable" in any script, it can be replaced with "scoupr".

2. **Fragrammeter**: Automatically captured image sets of live coral fragments reared on plugs in an aquaria system or small skeletons, imaged with the custom built Fragrammeter imaging station. Corals are placed within a custom 3D printed holder  during in-air imaging. The holder features Metashape target scale bars and small corner markers which allow for automatic scaling and the construction of a local coordinate system for model alignment across sequential timepoints (ie. centering). Please see https://www.protocols.io/edit/the-fragrammeter-an-open-source-instrument-to-phot-g8qebzvtf for details on the Fragrammeter.
   
3. **Rack:** Manually captured images of up to 10 corals held within a custom rack to increase throughput (can be used both in-water and in-air). This method relies on the ability for coral fragments to be physically moved and momentarily secured in the rack holders. This method is much less commonly used.
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
When navigating this GitHub, you must FIRST select your image set type (scoupr, fragram, rack) and THEN select your processing system (GUI or HPC). There you will find the necessary scripts for batch processing, printable scale bars, example scale bar text files, and example image sets and models. Note that the "XXX" in the names of the scripts discussed below are placeholders for the image set type.

The GUI workflow requires only one script, which loops through template processing instructions for all photosets in a directory. To run, simply load the batch processing script (**XXX_batch_processing_mac.py**) into the Metashape GUI ([Tools] > [Run Script...]) and select the parent folder, output location and corresponding scale bar file (plus the _coordinate system files for fragram photosets). The single model template script (**XXX_template_singlemodel.py**) can be used to process single models by pasting the entire text into the Metashape console (be sure to change the required paths first: source photoset, output directory and scale bar file)

Meanwhile, the HPC processing pipeline physically duplicates the template script and simultaneously prepares a slurm submission script using the following three scripts. Once configured, processing models is quite simple and releases resources from your local machine. However, the intital HPC set up and getting oriented can be a bit confusing. We've made an accompanying protocols.io in hopes to make this process a bit easier for others. Please see https://www.protocols.io/edit/batch-processing-scaled-3d-models-using-agisoft-me-haiwb2cff for support in setting up and running the HPC workflow, but not that all HPCs are different and it will likely need some modification for your system.
- **XXX_template.py**: template python script for running Metashape on the command line
- **buildscripts_XXX.sh**: bash commands which duplicate the template script, populate variables, serially replace the photoset name, and generate the final slurm script
- **template_MetashapeJobSubmit.slm**: final script for job submission

<br>
<br>
<> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> <> 
<br>
<br>
Scripts were originally written and tested on Metashape 1.8.3 and 2.2.1, however 2.2.1 scripts should work for 2.0+. 
**v2** batch processing release by Maya Gomez (migomez@usc.edu) <br>
**v1** release by Wyatt Million: https://github.com/wyattmillion/Coral3DPhotogram
