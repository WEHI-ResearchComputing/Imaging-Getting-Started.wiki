## Table of Contents
- Getting Started
- Milton HPC
---
## Getting Started

For students in this project, follow these steps to get started:

1. Finish university mandatory modules for the internship placement
1. Set up WEHI workday & finish mandatory modules and courses
2. The [presentation of previous students](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/Final%20Presentations%20Imaging?csf=1&web=1&e=77fg7d) can be accessed via Teams/Sharepoint.
2. The Bioimaging Team has decided to run their scripts on Nextflow Tower. Read the [Nextflow Tower Wiki](https://github.com/WEHI-ResearchComputing/Imaging-Getting-Started/wiki/Nextflow-Tower-Wiki) to gain a general sense of the program.
3. Read and complete [Onboarding Document](https://figshare.com/articles/online_resource/RDM_0138_RCP_Student_Onboarding_Checklist/23280815)
4. Run [workflow 1 - HDAB counts](https://github.com/BioimageAnalysisCoreWEHI/HDAB_counts_HPC) on Milton [with this data](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/2023%20Semester%202%20Technical%20notes/Data%20for%20Imaging%20Workflows.docx?d=w1b3009814c4242c980b9265d31320482&csf=1&web=1&e=JdAcXO). This helps you get a benchmark on what is needed for other systems. 
5. Run [workflow 2 - Lattice Light Sheet workflow](https://github.com/BioimageAnalysisCoreWEHI/jupyter_milton) on Milton [with this data](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/2023%20Semester%202%20Technical%20notes/Data%20for%20Imaging%20Workflows.docx?d=w1b3009814c4242c980b9265d31320482&csf=1&web=1&e=JdAcXO). This helps you get a benchmark on what is needed for other systems. 
6. Run [OpenSource Workflow](https://github.com/tinaashen/hpcBioImages) on Milton with the [steps in technical notes](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/doc.aspx?sourcedoc={e8d719fa-47ae-4ed0-a03a-d740104a6f38}&action=edit). This workflow performs single-cell segmentation of 2D confocal fluorescence microscopy images which should help you get a benchmark on what is needed for other systems. 
7. If the hyperlink to step 5 (workflow 2) does not work (404 not found), request Rowland to email Lachlan for access.
8. If you encounter any technical problems, visit the [Technical Notes from Semester 2 2023](https://wehieduau.sharepoint.com/:f:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/2023%20Semester%202%20Technical%20notes?csf=1&web=1&e=gXtbOk) or consult the support team.
9. Try out the flask app that Lachlan Whitehead has created with the steps outlined [here](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/doc.aspx?sourcedoc={1adf747b-5e1e-4fbe-b529-4c1b6bb3ed51}&action=edit). This should give you an idea of the type of custom user interface the BioImaging team is looking for. If the link does not work, you can find this in the BioImaging Sharepoint folder under "2023-2024 Summer Technical Notes" with the name "Technical Notes HPC_PORTAL flask app"
10. Watch the [Imaging Student Q&A session](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FImage%20Introduction%2FImaging%20students%20Q%20and%20A%20January%202024%20with%20Lachlan%20Whitehead%20%2D20240110%5F150941%2DMeeting%20Recording%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview) to learn more about where the BioImaging Team is at.


This project work with data produced by [3D Lightsheet Microscopy](https://www.youtube.com/watch?v=afIkWHx3duc). The [presentation of previous students](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Image%20Introduction/Imaging%20-%20Dingcheng%20Lu,%20Cassiel%20Huo,%20Starry%20Liu-20230525_110436-Meeting%20Recording.mp4?csf=1&web=1&e=TTs5gC) can be accessed via Teams. The [Napri Lattice Plugin](https://github.com/BioimageAnalysisCoreWEHI/napari_lattice) can serve as an example. This is an example [workflow](https://github.com/BioimageAnalysisCoreWEHI/napari_lattice/wiki/5.1-Workflows-(Custom-workflow)) and [dataset1](https://zenodo.org/record/7117784), [dataset2](https://zenodo.org/record/3362976).



## Milton HPC
Milton is the HPC used at WEHI. Follow [Milton Setup](https://wehieduau.sharepoint.com/sites/rc2/SitePages/using-milton.aspx?web=1&xsdata=MDV8MDF8fGJhMTA1Y2QwNGRiNDQ0ZTI0Mjk0MDhkYWQxYTU1OWQ4fGFhN2M3MmUyYzVjZjRhNDBhMjJhYTU4NWMwNGNhMDdjfDB8MHw2MzgwNTI4MDUzMzM1MDA1NjR8VW5rbm93bnxWR1ZoYlhOVFpXTjFjbWwwZVZObGNuWnBZMlY4ZXlKV0lqb2lNQzR3TGpBd01EQWlMQ0pRSWpvaVYybHVNeklpTENKQlRpSTZJazkwYUdWeUlpd2lWMVFpT2pFeGZRPT18MXxNVFkyT1RZNE16Y3pNalk1TXpzeE5qWTVOamd6TnpNeU5qa3pPekU1T20xbFpYUnBibWRmVGxScmVGcEhWbWhaTWtWMFRWUkdhazE1TURCTlIxbDRURlJuZWxwRVFYUk9WRVpzVFZSck1VNTZRbXhhVjFadFFIUm9jbVZoWkM1Mk1nPT18MDRhYTYxYmU5YmJiNDAxNDQyOTQwOGRhZDFhNTU5ZDh8NTExMjg2MjFiZmM0NDFiMGE2ZGUzOGQ2YWYzMDNlMmE%3D&sdata=blovM3BzRmQwV1J3YzBhRGExd2NmenpXR2VDMmxDQWVOclV3eUIzcnh5az0%3D&ovuser=0e5bf3cf-1ff4-46b7-9176-52c538c22a4d%2Csudiz%40student.unimelb.edu.au&OR=Teams-HL&CT=1670280871424&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMjEwMjgwNzIwMCIsIkhhc0ZlZGVyYXRlZFVzZXIiOnRydWV9) to get started.

---

Feel free to update and this wiki as you find other useful resources.