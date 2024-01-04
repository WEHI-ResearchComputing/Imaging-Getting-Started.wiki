# Nextflow Tower/Sequra: A Comprehensive Open-Source Solution for Bioinformatics
Nexflow Tower/Sequra is a web-accessible open-source framework specifically designed to facilitate data analysis within the realms of bioinformatics and computational biology. It aims to offer researchers lacking in-depth programming knowledge the ability to engage with complex computational procedures and workflows. *Note: [Nextflow Tower](https://cloud.tower.nf/) is being rebranded to [Seqera Platform](https://seqera.io/)! All WEHI RCP Bioimaging members should have access to Nextflow Tower, [click here to see more details about access to Nextflow Tower](https://wehieduau.sharepoint.com/sites/rc2/SitePages/Nextflow-Tower.aspx).


## WEHI Workspaces
Currently, the following workspaces are available:
* WEHI_Genomics_Lab: For members of the Advanced Genomics Facility
* WEHI_Bahlo_Lab: For members of the Bahlo Lab
* WEHI_BAC: For members of the Bioimage Analysis Core
* WEHI: A general-purpose workspace that is visible to anyone in WEHI. Use this if you need to share your Nextflow executions with someone in WEHI, and there is no lab-specific workspace that you all share. Sensitive or private pipelines or data should not be used in this workspace.

If none of the above workspaces suits you, because you represent a different lab or need to set up a project-specific workspace, email [Research Computing](mailto:Research.computing@wehi.edu.au).


## Privacy Considerations
When choosing to use Nextflow Tower, please be aware that Nextflow Tower captures and stores the log files from Nextflow, which may contain:
* Input and output filenames
* Command output (standard out)
* Error messages (standard error)
* Sample identifiers
* Custom logging commands (view operators)
* Pipeline code including process names and configuration
* Pipeline parameter values
* Any reports you have configured with Tower: (https://help.tower.nf/latest/reports/overview/)[https://help.tower.nf/latest/reports/overview/]
 

Only use Nextflow Tower if it is safe for:
* All members of the workspace (generally, an entire lab) to be able to access these logs
* Research Computing Platform to have access to these logs (RCP administers each workspace)
* BioCommons administrators to have access to these logs (BioCommons runs the Nextflow Tower server)
* Copies of the logs to be stored outside of WEHI, since Tower stores a copy of these logs