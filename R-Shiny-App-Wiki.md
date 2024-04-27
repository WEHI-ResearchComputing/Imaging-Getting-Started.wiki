## Shiny App/RStudio
___
The Shiny App is a library provided by RStudio. It is a platform that allows a web interface to be launched and accessed by a local host. However, we will be focusing on launching the Shiny App on `OnDemand`. In this case, we have 2 ways to launch the web interface: RStudio or the Shiny App itself. 

[Link](https://mastering-shiny.org/basic-app.html) to set up basic shiny program

### 2024 Semester 1 implementation:

- [Here](https://github.com/JadenLing/Scikit-Coins) is the implementation. It is still a demo version, additional features still need to be added, primarily the customisable parameters that differ from workflow to workflow.

- [here](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/doc.aspx?sourcedoc={488b868b-75aa-460e-aea8-ace0ef2cc5e2}&action=edit) is the technical notes for the app.

### For the Summer Intake 2023-2024 implementation:

- Run the app here: https://github.com/tinaashen/shiny-custom/tree/main


## High Level Architecture
---
The high-level architecture depicted in the diagram illustrates the process flow for a user interacting with a Shiny/R interface within an OnDemand environment to submit jobs to a High-Performance Computing (HPC) system, specifically Milton HPC. Here’s an explanation of the steps involved:

1. **User Interaction:**
   - The user logs into the OnDemand platform. OnDemand is a web portal for HPC centers that provides a graphical interface for accessing remote computing resources.

2. **Shiny/R via OnDemand Interface:**
   - Once logged in, the user interacts with a Shiny/R web application interface. Shiny is an R package that enables the creation of interactive web applications directly from R.
   - Within this interface, the user installs necessary packages and launches the application.
   - The user then selects a specific workflow (which likely refers to a set of analysis steps or computations) and inputs the required data.
   - After inputting the data, the user clicks the "RUN" button to initiate the job.

3. **Outside Shiny/R Interface:**
   - Separately, there is a Python workflow directory that includes a Python script for Slurm. Slurm is a job scheduler that allocates resources and manages job queues in an HPC environment. This directory is likely used to set up the environment or provide additional instructions for the HPC jobs that are initiated from the Shiny/R interface.

4. **Job Submission and Results:**
   - The job is submitted into the Milton HPC system. The submission process is managed by the Slurm job scheduler, as indicated by the Python script that is part of the workflow.
   - Once the job is processed by the HPC resources, the outputs are saved into a results directory. This directory is where the user can access the results of their computations or analysis after the job has completed.

The architecture allows a user without deep knowledge of HPC systems to perform complex tasks and computations by interacting with a user-friendly web interface. Behind the scenes, the system handles the intricacies of job scheduling, resource allocation, and output management.

The high level infrastructure:

![High level infrastructure for Shiny/R OnDemand](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/assets/106832655/11a7bfe1-5472-4597-9658-0cda4ac57274)
