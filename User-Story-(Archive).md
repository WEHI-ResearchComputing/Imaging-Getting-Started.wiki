# Execute Image Analysis Workflows on WEHI RCP Customised Platform

## Overview

As a research scientist at WEHI, I want to utilize the WEHI RCP Customised Platform to perform image analyses efficiently. The platform should provide a user-friendly interface with workflows for common image analyses and allow me to customize and execute Python scripts for more specialized tasks. The platform should also work with Milton to submit SLURM job scripts without using command line.”

## Acceptance Criteria

1. **Access and Platform Overview:**
   - When I navigate to the platform, I see the WEHI logo and a title indicating it as the "WEHI RCP Customised Platform."
   - A brief description informs me that the platform contains user-friendly workflows for common image analyses.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/logo.png" alt="img1" width="50%">
</p>



2. **Workflow Selection:**
   - I can see a selection dropdown with options for different workflows (Normalize Histogram, HDAB Counts, Customized Job).
   - If I choose a workflow, relevant instructions and file format requirements are displayed.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/workflow.png" alt="img1" width="40%">
</p>
<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/dropdown.png" alt="img1" width="35%">
</p>


3. **Customized Job Input:**
   - If I choose the "Customized Job" workflow, I can upload a custom Python script following specified instructions.
   - The script must include a main function, accept input data, and return results in a specific format.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/custon.png" alt="img1" width="80%">
</p>


4. **File Upload:**
   - For workflows requiring image inputs, I can upload images in formats like JPEG, PNG, or TIFF.
   - The platform allows me to click a button to upload files and supports multiple file selections.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/select.png" alt="img1" width="50%">
</p>


5. **Job Scheduling:**
   - I can provide details for scheduling jobs, including job name, execution time, CPU per task, number of nodes, partition type, memory, and GREs.
   - Input fields for time, CPU, nodes, memory, and GREs provide visual representations and ranges.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/jobs.png" alt="img1" width="50%">
</p>


6. **Execute Workflow:**
   - Clicking the "Execute Workflow" button triggers the platform to process the selected workflow.
   - If the workflow is image-based, the output image is displayed, and if it's a customized job, the script's result is presented.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/imageout.png" alt="img1" width="50%">
</p>


7. **View Jobs:**
   - I can view the status of previously executed jobs by clicking the "View Jobs" button.
   - The platform displays a table with relevant details such as job ID, partition, name, user, status, memory, time, and nodes.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/view.png" alt="img1" width="50%">
</p>

8. **References and Directories:**
   - The platform provides links to relevant references and directories for additional information and resources.

<p align="center">
  <img src="https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/custom-platform-images/links.png" alt="img1" width="50%">
</p>

9. **Styling and Layout:**
   - The platform's layout is visually appealing, and components are organized for easy navigation.
   - Buttons and interactive elements have a consistent and intuitive style.

10. **Responsive Design:**
    - The platform is responsive, ensuring a seamless experience on different devices.

## Additional Notes

- The platform communicates with a backend server (`http://127.0.0.1:5000`) for job execution and status retrieval.
- Relevant loading indicators are displayed during job execution.
- The platform provides error alerts for missing workflow selection or file uploads.
- Results for image-based workflows include visual representations of output images, state status, and result data.
- The platform offers links to external resources for further learning and exploration.

## Outcome

Upon completion of this user story, I can efficiently execute image analyses and customized Python scripts on the WEHI RCP Customised Platform, enhancing my research capabilities at WEHI.
