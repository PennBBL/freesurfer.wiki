# Motivation:

To detail a how-to for running FreeSurfer Longitudinal on both a single subject, and a sample of multiple subjects 

For more information see the FreeSurfer Longitudinal website wiki [https://surfer.nmr.mgh.harvard.edu/fswiki/LongitudinalProcessing](https://surfer.nmr.mgh.harvard.edu/fswiki/LongitudinalProcessing) or the PNC CFN FreeSurfer Longtidunal wiki [https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Longitudinal-Processing-Pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Longitudinal-Processing-Pipeline)

# Running FreeSurfer on a Single Subject:  

## Steps:  

1) Set FreeSurfer specific environment variables (Note: these may change depending on the system used and updates to the current systems, check with the IT department if these paths are outdated)  

    export FREESURFER_HOME="/share/apps/freesurfer/5.3.0"  
    export PERL5LIB="/share/apps/freesurfer/5.3.0/mni/lib/perl5/5.8.5"  

2) Get the subject's cross-sectional FreeSurfer directory and move into that directory

    export SUBJECTS_DIR=/data/joy/BBL/studies/pnc/processedData/structural/freesurferLongitudinal/fsData/[bblid] 
    cd $SUBJECTS_DIR 

3) Set logs directory where log output will write when longitudinal processing is run  

    logs=/data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurferLongitudinal/logs  

4) Set variables for the name of what the FreeSurfer longitudinal directory from step1 will be which holds the unbiased template from all the timepoints for that subject and other averaged data (templateid) and for each timepoint for that subject (tpNid)  

    templateid=[bblid].long  
    tp1id=[datexscanid] #timepoint 1 ID   
    tp2id=[datexscanid] #timepoint 2 ID  

5)  Run the first step of FreeSurfer longitudinal processing (this will take several hours) which creates an unbiased template from all the timepoints for that subject  (in this example the subject only has two timepoints)  

    recon-all -base $templateid -tp $tp1id -tp $tp2id -all  

6) Once this step is finished running, you can longitudinally process each timepoint, you will need to process each timepoint separately. This step produces output subject data containing tpNid.long.templateid in the name  

    recon-all -long $tp1id $templateid -all  
    recon-all -long $tp2id $templateid -all


## Notes:

 * You will need to have all timepoints cross-sectionally processed in FreeSurfer prior to running these longitudinal steps. Each timepoint must have also been run with the same FreeSurfer version (either version 5.0 or 5.3)  
    

***

# Running FreeSurfer on a Sample of Multiple Subjects:  

## Scripts Overview:  

There are two main wrapper scripts that run FreeSurfer on a sample of subjects:

1) A wrapper script that loops through each subject, sets the necessary parameters, and calls the grid submission script to run the first step of the longitudinal processing pipeline and moves on to the next subject
  * Example:
 
  * This script calls either of the following scripts depending on if there are two or three timepoints for the subject and runs the first step of the FreeSurfer longitudinal processing pipeline on the grid. 

2) A wrapper script that loops through each subject and timepoint, sets the necessary parameters, and calls the grid submission script to run the second step of the longitudinal processing pipeline and moves on to the next subject 
  * Example: 

  * This script calls one script which runs the second step of the FreeSurfer longitudinal processing pipeline on the grid for each timepoint.  



## Output:

 * FreeSurfer data for each subject (mri, stats, surf, label)
  * Example: /import/monstrum/ONM/group_results/freesurfer/[bblid]_[scanid]/
 * Log files (.o and .e) for each subject
  * Example: /import/monstrum/ONM/scripts/structural/freesurfer/logs

## Steps:  

###Set necessary variables and check for existing FreeSurfer data

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  

**Requires:**  
  * FreeSurfer output directory (SUBJECTS_DIR)  
    `export SUBJECTS_DIR="/import/monstrum/ONM/group_results/freesurfer/working_subjects"`
  * List of subjects (slist) (in the form of a wildcard ls statement in the subjects directory)  
     `slist=$(ls -d /import/monstrum/ONM/subjects/*_*) ` 
  * MPRAGE dicom (infile)
  * Full path to log files
     `logs="/import/monstrum/ONM/scripts/structural/freesurfer/logs"`

**Steps:**  

1)  loops through each subject, and creates variables for the subject id (bblid_scanid) (called subjid), the MPRAGE dicom needed for FreeSurfer processing (infile), the subject specific final FreeSurfer output directory (surfpath) (Note: this directory surfpath only is populated after running the /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh script which symlinks the /import/monstrum/ONM/group_results/freesurfer/subjects directory for that subject to their MPRAGE directory (i.e. /import/monstrum/ONM/subjects/"$subjid"/*MPRAGE*ipat2*moco3/freesurfer))  
