# Democratising-Imaging

This repo will contain introductory wiki for the [Imaging Project](https://wehi-researchcomputing.github.io/student-imaging). This wiki serves as a central hub for documentation, guides, and resources related to the project. It provides valuable information to help contributors and users understand the project and get involved.


## Overview of the project

The primary motivation behind this project is to make the HPC democratisable for [Imaging](https://imaging.wehi.edu.au/) researchers at WEHI. We can distinguish between two types of users: technical users who are adept in Python and UNIX, and non-technical users who are less familiar with coding. Technical users can directly engage with Milton HPC (The high performance computing system at WEHI), however, non-technical users face challenges in utilising these resources efficiently due to their lack of coding expertise. Therefore, the project seeks to bridge this gap by providing a user-friendly interface, facilitating job submission and workflow management, thus empowering non-technical users to leverage HPC capabilities effectively.

## 2024 Semester 1 Implementation
To achieve this goal, the Bioimaging Team has attempted to run their scripts on Jupyter Notebook, [Nextflow Tower](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Nextflow-Tower---(Sequra)-Wiki) and Python Flask. The Python Flask app is most preferable since it serves as the middle ground between Jupyter Notebook (user-friendly) and Nextflow Tower (customisable workflows at a central location). However, the Python Flask app cannot be run on Milton due to resource exhaustion. Hence, we are looking at an R/Shiny app to serve as an easy to use interface while also keeping it highly customisable.

Watch our Final Presentation [here](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/Final%20Presentation%20-%20Imaging%20-%20Semester%201%202024.mp4?csf=1&web=1&e=sSUNdd&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&referrer=Outlook.Web&referrerScenario=email-linkwithembed)

## Main Pages:
1. [Onboarding Checklist for WEHI Students](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Onboarding-Checklist-(new)) to follow progress of Semester 1 2024 interns
2. [Overview of Domain](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Overview-of-Domain-(new))
3. [User Story](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/User-Story)
5. [Custom Platform](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/R-Shiny-App-Wiki) running on R/Shiny on Open OnDemand as per 2024 Semester 1 (move to onboarding checklist and then remove later)
6. [Box of Archive](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Box-of-Archives) containing work done by previous interns but no longer relevant to the project

## Notes:

- The code in this [GitHub](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started) is outdated, this is a previous implementation of a Galaxy app which the 2023 Semester 2 intake did. The most up to date work can be found in the 2024 Semester 1 intake in the [R/Shiny wiki](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/R-Shiny-App-Wiki)