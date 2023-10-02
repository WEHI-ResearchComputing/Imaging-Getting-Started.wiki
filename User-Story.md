# Execute Image Analysis Workflows on WEHI RCP Customised Platform

## Overview

As a research scientist at WEHI, I want to utilize the WEHI RCP Customised Platform to perform image analyses efficiently. The platform should provide a user-friendly interface with workflows for common image analyses and allow me to customize and execute Python scripts for more specialized tasks.

## Acceptance Criteria

1. **Access and Platform Overview:**
   - When I navigate to the platform, I see the WEHI logo and a title indicating it as the "WEHI RCP Customised Platform."
   - A brief description informs me that the platform contains user-friendly workflows for common image analyses.

2. **Workflow Selection:**
   - I can see a selection dropdown with options for different workflows (Normalize Histogram, HDAB Counts, Customized Job).
   - If I choose a workflow, relevant instructions and file format requirements are displayed.

3. **Customized Job Input:**
   - If I choose the "Customized Job" workflow, I can upload a custom Python script following specified instructions.
   - The script must include a main function, accept input data, and return results in a specific format.

4. **File Upload:**
   - For workflows requiring image inputs, I can upload images in formats like JPEG, PNG, or TIFF.
   - The platform allows me to click a button to upload files and supports multiple file selections.

5. **Job Scheduling:**
   - I can provide details for scheduling jobs, including job name, execution time, CPU per task, number of nodes, partition type, memory, and GREs.
   - Input fields for time, CPU, nodes, memory, and GREs provide visual representations and ranges.

6. **Execute Workflow:**
   - Clicking the "Execute Workflow" button triggers the platform to process the selected workflow.
   - If the workflow is image-based, the output image is displayed, and if it's a customized job, the script's result is presented.

7. **View Jobs:**
   - I can view the status of previously executed jobs by clicking the "View Jobs" button.
   - The platform displays a table with relevant details such as job ID, partition, name, user, status, memory, time, and nodes.

8. **References and Directories:**
   - The platform provides links to relevant references and directories for additional information and resources.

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
