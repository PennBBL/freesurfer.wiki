# Motivation:

To detail a how-to for running FreeSurfer on both a single subject, and a sample of multiple subjects 

For more information see the FreeSurfer website wiki [https://surfer.nmr.mgh.harvard.edu/fswiki](https://surfer.nmr.mgh.harvard.edu/fswiki) or the PNC CFN FreeSurfer wiki [https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline)

# Running FreeSurfer on a Single Subject:  

## Steps:  

1) Set FreeSurfer specific environment variables (Note: these may change depending on the system used and updates to the current systems, check with the IT department if these paths are outdated)  

    export FREESURFER_HOME="/import/monstrum/Applications/freesurfer"  
    export PERL5LIB="/import/monstrum/Applications/freesurfer/mni/lib/perl5/5.8.5"  

2) Create a FreeSurfer specific directory where you want the FreeSurfer output to go.  

    mkdir /import/monstrum/ONM/group_results/freesurfer/  

    export SUBJECTS_DIR=/import/monstrum/ONM/group_results/freesurfer/

3) cd into the FreeSurfer SUBJECTS_DIR (but not into the subject specific directory if there is one i.e. /import/monstrum/ONM/group_results/freesurfer/bblid_scanid)  

    cd $SUBJECTS_DIR  

4) create a variable that gets the subject's MPRAGE nifti or an example dicom  

    mprage=`ls -d /import/monstrum/ONM/subjects/bblid_scanid/MPRAGE/nifti/mprage.nii.gz`  

   OR  

     mprage=`ls -d /import/monstrum/ONM/subjects/bblid_scanid/MPRAGE/nifti/mprage_I0000.dcm`  

5) create a variable that gets the subject's subject id (this will be the name of the directory within the FreeSurfer SUBJECTS_DIR where the FreeSurfer data will be output)  

    subjid=12345_1234  

4) Run recon-all initialize to set up the subject specific FreeSurfer directory  

    recon-all -i $mprage -subjid $subjid  

5) Run recon-all all to run FreeSurfer on that subject (Note: this will take approximately 16-24 hours)  

    recon-all -subjid $subjid -all -qcache  

6) Once FreeSurfer is finished, running, check for any study specific final output directories that the data should be moved to and/or follow-up scripts to run on that subject as needed  


***

# Running FreeSurfer on a Sample of Multiple Subjects:  

## Scripts Overview:  

There are two scripts that run FreeSurfer on a sample of subjects:

1) A wrapper script that loops through each subject, sets the necessary parameters, checks if FreeSurfer has already been run on that subject, and if not, calls the grid submission script and moves on to the next subject
  * Example: /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  

2) A grid submission script which is called by the wrapper script. This script, which is submitted to the grid, runs recon-all on each subject  
  * Example: /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh  

3) A symlink script which is run after FreeSurfer finishes running. This script moves the FreeSurfer output directories to the final output directories specific to the project exemplified. (this script is not necessary for FreeSurfer but illustrates what is the common directory structure for FreeSurfer across most projects on monstrum)  
  * Example: /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh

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

    #for every subject in the subjects folder  
    for i in $slist  
      do  
        echo $i  
        #get bblid_scanid  
        subjid=`basename $i`  
        infile=`ls -d $i/*MPRAGE*ipat2_moco3/dicoms/*_I000000.dcm`  
        #get the working subjects folder for that subject  
        surfpath=`ls -d /import/monstrum/ONM/subjects/"$subjid"/*MPRAGE*ipat2*moco3/freesurfer`    


2)  checks that the subject specific output directory (surfpath) is empty, and if not, prints the statement  
`*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*`  
and moves on to the next subject.  

5)  If the surfpath is empty, then the MPRAGE dicom (infile), subject specific output directory (SUBJECTS_DIR), and subject/timepoint specific subject id (subjid) are passed to the next script in the pipeline (/import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh) which is set up to run on the grid.  

`qsub -V -e $logs -o $logs -q all.q -S /bin/bash /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh $infile $SUBJECTS_DIR $subjid`  

6) The script then moves on to the next subject in the loop and performs the same steps  

**Notes:**  
  * For GO1, GO2, and GO3 FreeSurfer processing on CFN the SUBJECTS_DIR is unique to each subject but not to each timepoint. This SUBJECTS_DIR changes for each subject bblid, as per the directory structure set up on CFN (bblid/datexscanid). See the wiki [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/FreeSurfer-v5.3-CFN-Processing-Pipeline) for more information  


###Run FreeSurfer version 5.3
**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh  

**Requires:**  
  * arguments passed by /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  
    * MPRAGE raw dicom (infile)
    * subject (bblid_scanid) specific output directory (SUBJECTS_DIR)
    * subject/timepoint unique id (subjid)
  * FreeSurfer version specific environments (FREESURFER_HOME and PERL5LIB)  

**Steps:**   

1) creates variables from the arguments passed to the script.  

    export FREESURFER_HOME="/import/monstrum/Applications/freesurfer"  
    export SUBJECTS_DIR=$2  
    export PERL5LIB="/import/monstrum/Applications/freesurfer/mni/lib/perl5/5.8.5"  

    mprage=$1  
    subjid=$3  

2) runs recon-all -i (initial set up) to create each subject's unique subject/timepoint FS directory structure (SUBJECTS_DIR from previous script: /import/monstrum/ONM/group_results/freesurfer/working_subjects/$subjid)  

`recon-all -i $mprage -subjid $subjid `  

3) runs recon-all -all -qcache (all standard FreeSurfer processing) on each subject/timepoint.  

`recon-all -subjid $subjid -all -qcache`  
   
**Notes:**   
  * runs on sge and each subject takes approximately 16-24 hours to run this FreeSurfer process
  * -qcache argument usage from recon-all --help:
    * Produce the pre-cached files required by the Qdec utility, allowing rapid
analysis of group data.  These files are created by running mris_preproc,
which creates smoothed surface data files sampled to the 'fsaverage'
common-space surface. By default, the surface data for thickness, curv, sulc,
area and jacobian_white are smoothed at 0, 5, 10, 15, 20, and 25 mm FWHM.
If just one set of surface data needs to be processed, then the option
-measure <surfmeas> can follow -qcache, where <surfmeas> is one of: thickness,
curv, sulc, area, jacobian_white or any surface measure. Multiple instances
of -measure <meas> is supported.  The -measuredir option allows
specifying a directory other than the default of surf. Another option is
-fwhm <num> where <num> is a value in mm.  Also, -target <name> allows
specifying a common-space target other than fsaverage (the default).
qcache is also a target for make, eg. recon-all -make qcache
  * See also: http://surfer.nmr.mgh.harvard.edu/fswiki/Qdec  

###Move FreeSurfer processed data to final output directories
**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh  

**Requires:**  
  * subject (bblid_scanid) specific output directory from FreeSurfer (workingdir) (previously SUBJECTS_DIR)  
  * subject (bblid_scanid) specific final output directory (symlinkdir)  

**Steps:**   

1) Set directories for working directory (current FreeSurfer output directory) and symlink dir  
 
    symlinkdir=/import/monstrum/ONM/group_results/freesurfer/subjects  
    workingdir=/import/monstrum/ONM/group_results/freesurfer/working_subjects  

2) loop through each FreeSurfer output directory (workingdir) and set subject specific variables for subject id (bblid_scanid) (subid) and their mprage directory (mprage)  

    for i in `ls -d $workingdir/*_*`;do  
       echo $i  
       subid=`echo $i | cut -d "/" -f 8`  
       workdir=$(ls -d "$i" 2>/dev/null)  
       mprage=$(ls -d /import/monstrum/ONM/subjects/"$subid"/*MPRAGE_TI1110_ipat2_moco3 2>/dev/null | grep -v "um0" | tail -n 1)  

3) check to make sure the mprage directory and working directory exist. If they don't exist, then print out "no mprage and/or no freesurfer working directory" to the screen and move to the next subject. If the mprage directory and working directory exist, check that there is no freesurfer directory under the mprage directory ($mprage/freesurfer). If there is not, then move the working directory (current FreeSurfer output directory) into the $mprage/freesurfer directory. If there is already a mprage/freesurfer directory and it's not empty, then print out "freesurfer directory mprage/freesurfer exists" and move to the next subject  

       if [ ! -z $workdir ] && [ ! -z $mprage ]; then  
              if [ ! -e "$mprage"/freesurfer ]; then  
                     mv $workdir "$mprage"/freesurfer  
              else  
                     echo freesurfer directory "$mprage"/freesurfer exists  
              fi  
       else    
              echo no mprage and/or no freesurfer working directory for $subid    
       fi  

4) Check that the mprage/freesurfer directory exists, and that the symlink subject directory (/import/monstrum/ONM/group_results/freesurfer/subjects/$subid) does not exist. If this is not true, print "no freesurfer folder for $subid). If this is true, then create a symlink between the mprage/freesurfer directory and the symlink directory. Now the final FreeSurfer output data exists in the subject's MPRAGE directory, and in the FreeSurfer subjects directory   

    direc=$(ls -d "$mprage"/freesurfer 2>/dev/null)  
        echo $direc    
        echo $symlinkdir/$subid	  
        if [ ! -z $direc ] && [ ! -e $symlinkdir/$subid ]; then  
            echo $direc $symlinkdir/$subid  
            ln -s $direc $symlinkdir/$subid  
        else   
            echo no freesurfer folder for $subid  
        fi  


