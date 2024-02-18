## Table of Contents
- Introduction
- Galaxy
- Napari Lattice
- Nextflow
- Nextflow Tower
- Napari Lattice
- Other tools
---

## Introduction
The core of the project is to make the HPC democratisable for [Imaging](https://imaging.wehi.edu.au/) researchers at WEHI. The project aims to propose a user friendly and easily accessible workflow for analysing 3D Lightsheet Image data using Milton HPC. The Bioimaging Team has attempted to run their scripts on Jupyter Notebook, Nextflow Tower and Python Flask - we have been looking at R/Shiny as Python Flask is preferred but cannot run in Milton. Go to [this page](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/High%E2%80%90level-Architecture) for a high-level architecture overview of the project.

### Short-Term and Long-Term Workflow
The nature of the accessble workflow should be determined by the specific needs of the researchers. Workflow can be categorised into short-term and long-term.
#### Short-Term Workflow
This is characterised by its reactive nature. Here, the workflow is tailored to specific, immediate research needs, often requiring customisation and quick adaptations. The workflow is driven by the unique requirements of each research project, leading to varied and often non-repetitive tasks.

#### Long-Term Workflow
In contrast, this is proactive and more consistent. The workflow is typically established based on regular data coming from instruments, with only minor modifications needed over time. This leads to a more fixed, standardized process.


## R/Shiny App
---

## Nextflow
---
Nextflow is an open-source workflow management system designed to facilitate the development, execution, and sharing of data-intensive and scalable scientific workflows. It allows researchers and data scientists to define complex computational pipelines as code, making it easy to automate and reproduce their data analysis tasks across various computing environments.

Key features of Nextflow include:
- Declarative Workflow Language: Nextflow provides a domain-specific language (DSL) that allows users to define their workflows as code in a declarative manner. This DSL abstracts away the underlying computing infrastructure, making workflows portable and easily adaptable to different environments.
- Scalability and Parallel Execution: Nextflow follows a data-driven model, where tasks are executed as soon as their inputs become available. This enables parallel execution of tasks, taking full advantage of available computing resources and making it suitable for processing large-scale datasets.
- Support for Various Computing Environments: Nextflow allows workflows to be executed on diverse platforms, including local machines, high-performance computing (HPC) clusters, cloud providers (AWS, GCP, Azure), and containerized environments (Docker, Singularity). This flexibility enables seamless workflow deployment in different computational infrastructures.
- Reproducibility and Versioning: Nextflow emphasizes reproducibility by allowing users to specify software dependencies and tool versions required for each task. Workflows can be version-controlled, ensuring that results are consistent across different executions.
- Containerization Support: Nextflow integrates with container technologies like Docker and Singularity, enabling users to encapsulate software dependencies and ensure consistency across different execution environments.
- Community and Collaboration: Nextflow has a growing community of users and contributors who share their workflows and collaborate on the improvement of the platform. This collaborative aspect fosters knowledge exchange and supports the reuse of existing workflows.

### Geting Started With Nextflow
Follow the [installation](https://www.nextflow.io/docs/latest/getstarted.html#installation) to install Nextflow. Here is an [example pipeline](https://www.nextflow.io/example1.html). Refer to the [documentation](https://www.nextflow.io/docs/latest/index.html) as you need.

Pros:
- Flexibility and Portability: Nextflow allows users to define workflows as code, providing greater flexibility and portability across different computing environments.
- Scalability: Nextflow's data-driven model and parallelization capabilities enable efficient processing of large-scale data on various platforms.
- Containerization Support: Nextflow integrates with container technologies like Docker and Singularity, ensuring reproducibility across different environments.
- Versatility: Nextflow is not limited to specific scientific domains, making it suitable for various data analysis tasks beyond bioinformatics.

Cons:
- Command-Line Interface: Nextflow relies on a command-line interface, which might be less intuitive for users without programming experience.
- Initial Learning Curve: Users need to learn the Nextflow DSL and command-line commands to develop and run workflows effectively.
- Development Overhead: Creating workflows as code requires more initial development effort compared to the visual workflow design in Galaxy.
- Limited Built-in Toolset: Unlike Galaxy, Nextflow does not come with an extensive set of pre-built tools; users need to script their own tools or use third-party tools.

## Nextflow Tower
---
Nextflow Tower is the centralized command post for the management of [Nextflow](https://www.nextflow.io/) data pipelines. It brings monitoring, logging, and observability to distributed workflows and simplifies the deployment of pipelines on any cloud, cluster, or laptop.

Users can launch pre-configured pipelines with ease, while the flexible API provides programmatic integration to meet the needs of organizations building on Nextflow Tower. Workflow developers can publish pipelines to shared workspaces and administrators can set up and manage the infrastructure required to run data analysis at scale.

- [Installation Guide](https://help.tower.nf/23.1/enterprise/)
- [Documentation](https://help.tower.nf/23.1/)
- [Official Website](https://cloud.tower.nf/)



---

Feel free to update and this wiki as you find other useful resources.

---
## Archives
This encapsulates the previous students work. As the latest batch of intern, we have collectively agreed that we have made progress and decided to move forward with the tech stack we employ.
---
## [Galaxy](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Galaxy-Wiki)
Galaxy is an open-source, web-based platform that provides a user-friendly environment for performing data analysis, particularly in the fields of bioinformatics and computational biology. It was developed to make complex computational tools and workflows more accessible to researchers who may not have extensive programming experience.

Key features of Galaxy include: 
- Web-based Interface: Galaxy is accessible through a web browser, eliminating the need for complex installations on individual computers. This feature allows users to access the platform from anywhere with an internet connection. 
- Reproducible Workflows: Galaxy allows users to create and share workflows, which are sequences of computational steps. These workflows can be saved, shared, and reused by other researchers, ensuring the reproducibility of data analysis. 
- Tool Integration: Galaxy provides a wide range of computational tools and algorithms for various bioinformatics tasks, such as sequence analysis, genome assembly, protein structure prediction, and more. These tools are integrated into the platform and can be combined to create custom analysis workflows. 
- Data Management: Galaxy includes features for uploading, organizing, and managing data within the platform. This ensures that data used in analyses is readily available and can be easily shared with collaborators. 
- Collaboration: Galaxy allows multiple users to work on the same project simultaneously, facilitating collaboration and enabling researchers to share their analysis processes and results with others. 
- Visualization: Galaxy provides interactive visualizations and charts to help users interpret and analyze their data effectively.

### Getting Started With Galaxy
First, [Install](https://galaxyproject.org/admin/get-galaxy/) Galaxy. Follow [this tutorial](https://training.galaxyproject.org/training-material/topics/imaging/tutorials/imaging-introduction/tutorial.html) to tart using Galaxy for image analysis. Visit [Galaxy Documentation](https://docs.galaxyproject.org/en/master/#about-docs) as you need. 

Pros:
- User-Friendly Interface: Galaxy provides a web-based GUI with drag-and-drop functionality, making it accessible to researchers without programming experience.
- Extensive Toolset: Galaxy offers a wide range of pre-built tools for bioinformatics analyses, making it convenient for users to perform common tasks.
- Collaboration and Sharing: Galaxy facilitates sharing of workflows and datasets among users, promoting collaboration and enabling reproducibility.
- Managed Execution: Workflows are executed on Galaxy servers, reducing the need for users to manage computing resources.

Cons:
- Limited Flexibility: Galaxy's GUI-driven approach may be limiting for users who require more advanced customization and optimization in their workflows.
- Dependent on Galaxy's Ecosystem: Users are tied to Galaxy's toolset and may encounter limitations when using tools not available in Galaxy's environment.
- Server Resource Limitations: Public Galaxy servers may have restrictions on data storage and execution time.

## [Napari Lattice](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Napari-Lattice-Wiki)
Napari-lattice is a Python plugin that offers functionality for deskewing, cropping, visualization, and the creation of custom analysis pipelines specifically tailored for lattice lightsheet data, particularly from the Zeiss Lattice Lightsheet system. This plugin has been optimized to operate efficiently in headless mode.

## Other Tools
Here is a comparison table organised by previous students:
![tools](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/blob/main/Platform%20comparison.png)