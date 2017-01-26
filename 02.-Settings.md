# Settings  

Before launching P-CAPS by shiny server, you should check up your system.

1. Install shiny-server
2. Copy download file to home folder(`/home/pCAPS`). This folder will conserve result files.
3. Change P-CAPS main folder mode to 664.  
   >> At this phase, you may need to set additional permissions on the folder. 
5. Download protein DB(Uniref90) to db folder(`/home/pCAPS/db`) 
6. Make BLAST DB on db folder.
7. Set environment variable of each scripts.
   If you install each tool in default path, you can write like below one.  
   
    - Environment variables  
        #####**`/home/pCAPS/scripts/run`**  
           + **01_run_rnammer.sh**
             + tool_path = [UPPER_PATH]/rnammer-1.2.src/rnammer

           + **02_run_trnascanse.sh**
             + tool_path = [UPPER_PATH]/trnascan/bin/tRNAscan-SE
             + tool_bin_path = [UPPER_PATH]/trnascan/bin
             + python_code_dir = [MAIN_FOLDER]/scripts/others

           + **03_run_prodigal_meta.sh / 03_run_prodigal_single.sh**  
             + tool_path = [UPPER_PATH]/Prodigal-2.6.3/prodigal

           + **04_run_genemarks_long.sh / 04_run_genemarks_short.sh**  
             + tool_path_1 = [UPPER_PATH]/genemark_suite_linux_64/gmsuite/gmsn.pl
             + tool_path_2 = [UPPER_PATH]/genemark_suite_linux_64/gmsuite/gmhmmp
             + python_code_dir = [MAIN_FOLDER]/scripts/others

           + **05_filtering_cds.sh**  
             + python_code_dir = [MAIN_FOLDER]/scripts/others

           + **06_run_blastp.sh**  
             + tool_path = [UPPER_PATH]/ncbi-blast-2.5.0+/bin/blastp
             + uniref_path = [MAIN_FOLDER]/db/uniref90.fasta
 
           + **08_run_iprscan.sh**  
             + tool_path = [UPPER_PATH]/interproscan-5.21-60.0/interproscan.sh

           + **09_annotate_gff.sh**  
             + python_code_dir = [MAIN_FOLDER]/scripts/others
             + uniref_path = [MAIN_FOLDER]/db/uniref90.fasta  
    
           + **10_run_busco.sh**  
             + BUSCO_PATH = [UPPER_PATH]/BUSCO_v2.0  

          
        #####**`/home/pCAPS/scripts/others`**  
           + **printgc.sh**
             + PROBUILD_PATH = /[UPPER_PATH]/gmsuite/probuild


So, These settings must be completed before starting P-CAPS server.
