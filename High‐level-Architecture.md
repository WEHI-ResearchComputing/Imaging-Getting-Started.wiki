# Workflow
Bioimaging workflows involve applying a series of image processing steps to glean quantitative data from images. The outcome can be processed images or detailed tables highlighting features like cell morphology, counts, and spatial relationships. While intermediate images are often produced during the process, storage can become a concern due to the vast size of data sets like Lattice Lightsheet (LLS) and Oblique Plane Microscopy (OPM). Often, it's more cost-effective to reprocess data than to store the processed outputs. While this isn't a universal truth, it is observed in numerous instances. The primary aim of a workflow is to methodically apply algorithms, ensuring adaptability to cater to diverse use cases. In this wiki, we have outlined 2+2 workflows: The Interactive and Custom Napari workflows, as well as the Galaxy and Nextflow workflows.

# Baseline: Napari Lattice
The napari plugin allows deskewing, cropping, visualisation and designing custom analysis pipelines for lattice lightsheet data, particularly from the Zeiss Lattice Lightsheet. The napari plugin offers two workflows: the Interactive workflow for non-coders, and the Custom workflow for more flexible usage of the plugin.

## Interactive Workflow Example

| Step | Action               | Description                                                                                                                                                            |
|------|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0    | Setup & Installation | Install `napari-assistant` and `napari-pyclesperanto-assistant` via `napari -> Plugins -> Install/Uninstall Plugins`.                                                  |
| 1    | Preparation          | Use `Crop Preview` under `Crop and Deskew` tab in `napari-lattice` to crop LLS data. **Recommendation:** Start with small cropped volumes for faster processing.       |
| 2    | Begin Processing     | Select image layer and navigate to `Plugins -> clesperanto-Assistant`.                                                                                                |
| 3    | Noise Removal        | Click `Remove Noise`. Set Kernel Radii for x,y,z to 1,1,1. Observe that the `Result of gaussian_blur` layer updates in real-time.                                      |
| 4    | Image Binarization   | In the `clesperanto: Assistant` window, click `Binarize` and select `threshold_otsu` for binary image creation.                                                       |
| 5    | Cell Labeling        | Click `Label` and opt for `Connected component labeling (clesperanto)` to give each cell a unique ID.                                                                  |
| 6    | Workflow Inspection  | View the designed workflow using `Plugins -> napari-workflow-inspector: Workflow Widget`.                                                                              |
| 7    | Optimization         | Delete threshold and labeling layers and apply `Voronoi-Otsu Labelling`. The workflow inspector will update with each modification.                                    |
| 8    | Exporting Workflow   | Under `clesperanto-assistant`, use `Save and load workflows` and then `Export to workflow file` to save as a .yml file.                                                |
| 9    | Applying to LLS Data | Clear/reinitialize in `napari-lattice`. Use the `Workflow` tab to load and apply the saved workflow. Upon completion, a new image layer will be added.                  |
| 10   | ROI (Optional)       | Choose `Crop Data` and highlight your ROI. The ROI bounding box is derived from the shapes layer under `roi` layer list.                                               |
| 11   | Saving Workflow Output | Implement the workflow on your chosen data range and save as .h5 or .tiff. For a timeseries dataset, apply to specific timepoints and channels. Progress can be viewed in the terminal. |

## Custom Workflow Example

| Step | Action                                           | Tools/Functions Used                                 | Description |
|------|--------------------------------------------------|-----------------------------------------------------|-------------|
| 1    | Initialize segmentation tools                    | `pyclesperanto-assistant`                           | Use tools like `gaussian blur` and `voronoi-otsu labelling` for segmentation. |
| 2    | Define the goal for shape measurements          | `napari-workflow API`, `scikit-image regionprops`   | Aim to measure shape properties of labeled objects over time. |
| 3    | Set up the workflow environment                 | `Workflow()` from `napari_workflows`                | Start designing the workflow for segmentation. |
| 4    | Implement gaussian blur                         | `cle.gaussian_blur`                                 | Apply gaussian blur on the input image as the first step in segmentation. |
| 5    | Implement voronoi-otsu labelling                | `cle.voronoi_otsu_labeling`                         | Label the image based on the output of gaussian blur. |
| 6    | Develop custom function for region properties   | `measure_region_properties`, `regionprops_table`    | Custom function extracts properties like area, centroid, etc. from labeled image. |
| 7    | Integrate custom function in the workflow       | `measure_regionprops.measure_region_properties`     | Use the custom function in the workflow, taking voronoi-otsu's output as input. |
| 8    | Save the workflow                               | `_io_yaml_v1.save_workflow`                         | Workflow saved as `regionprops_workflow.yml`. |
| 9    | Prepare for execution                           | `napari-lattice` software                           | Ensure both the `.yml` file and `.py` are in the same folder. |
| 10   | Execute & apply the workflow                    | `napari-lattice`, ROI from Crop and Deskew          | Detailed steps for importing, previewing, applying, and saving workflows using the tool. Outputs include segmented images and a CSV of region properties. |

More detailed page please refer to [Interactive](https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/wiki/5.-Workflows-(Interactive:-no-coding)#workflow) and [Custom](https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/wiki/5.1-Workflows-(Custom-workflow)).

# Our Solution

Our solution allows users to upload multiple images for analysis through a GUI. The backend server receives these images, generates a Nextflow workflow, and submits it to our High-Performance Computing (HPC) system (Milton HPC). The HPC system uses Galaxy for the actual image analysis. Results are retrieved and displayed back to the user through the GUI.

## Components

### Engineered Components

| Engineered Components                     | Functions                                                                          | Description                                                                                                                                               |
|-------------------------------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Front-end Graphical User Interface (GUI)  | - Log in the user.<br>- Upload multiple images.<br>- Specify parameters for the image analysis.<br>- Send a request to start processing.<br>- Display results when they are ready. | A web application built with a framework like React.js, Vue.js or Angular.js, or a desktop application using Python GUI frameworks like Tkinter or PyQt. |
| Back-end Server                           | - Receive the uploaded images and analysis parameters from the GUI.<br>- Save the images to a storage system.<br>- Construct a Nextflow workflow file with the appropriate parameters for each image.<br>- Submit the Nextflow workflow to the HPC for processing.<br>- Receive the results when the workflow is complete.<br>- Send the results back to the GUI for display to the user.  | A Python server using a framework like Flask or Django.                                                                                                   |

### Other Systems Used

| Name                | Functions                                                                              | Descriptions                                                                                    |
|---------------------|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Milton HPC          | High-performance computing system where the actual image analysis will be run.         | Access via WEHI systems.                                                                        |
| Storage System      | This is where the uploaded images are stored for processing.                            | Could be local storage on the server, network attached storage (NAS), or a cloud storage service like AWS S3. |
| Galaxy              | Process the actual image analysis.                                                      | Called by Nextflow as part of the workflow.                                                     |
| Nextflow Workflow   | Handle the parallel processing of multiple images, managing the job submissions to Milton HPC. Each workflow will call Galaxy for the image analysis for each image. | Dynamically generated by the Python back-end server for each batch of images.                    |

## System Workflow

1. User logs into the GUI and uploads multiple images for analysis.
2. The back-end server receives the images and parameters.
3. The server saves the images to the storage system.
4. The server constructs a Nextflow workflow for each image and submits it to the HPC.
5. The Nextflow workflow on the HPC calls Galaxy to perform the image analysis.
6. Upon completion, the server retrieves the results and sends them to the GUI.
7. The GUI displays the results to the user.
