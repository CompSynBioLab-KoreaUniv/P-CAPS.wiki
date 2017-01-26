# Settings  

Before launching P-CAPS by shiny server, you should check up your system.

1. Install shiny-server
2. Copy download file to home folder(/home/pCAPS). This folder will conserve .
3. Change P-CAPS main folder mode to 664.
4. Make db folder in the P-CAPS main folder(/home/pCAPS/db) and copy default_hmm.mod file in src folder to db folder.
5. Download protein DB(Uniref90) to db folder(/home/pCAPS/db) 
6. Make BLAST DB on db folder.
7. Set environment variable of each scripts.
   If you install each tool in default path, you can write like below one.  
   
    + Environment variables (/home/pCAPS/scripts)  
        + RNAmmer
           + tool_path = [UPPER_PATH]/rnammer-1.2.src/rnammer

        + tRNAscan-SE
           + tool_path = [UPPER_PATH]/trnascan/bin/tRNAscan-SE
           + tool_bin_path = [UPPER_PATH]/trnascan/bin
           + python_code_dir = [MAIN_FOLDER]/scripts/others

        + Prodigal
           + tool_path = [UPPER_PATH]/Prodigal-2.6.3/prodigal

        + GenemarkS
           + tool_path_1 = [UPPER_PATH]/genemark_suite_linux_64/gmsuite/gmsn.pl
           + tool_path_2 = [UPPER_PATH]/genemark_suite_linux_64/gmsuite/gmhmmp
           + python_code_dir = [MAIN_FOLDER]/scripts/others

        + filtering_cds.sh
           + python_code_dir = [MAIN_FOLDER]/scripts/others

        + BLASTp
           + tool_path = [UPPER_PATH]/ncbi-blast-2.5.0+/bin/blastp
           + uniref_path = [MAIN_FOLDER]/db/uniref90.fasta
 
        + InterProScan
           + tool_path = [UPPER_PATH]/interproscan-5.21-60.0/interproscan.sh

        + annotate_gff.sh
           + python_code_dir = [MAIN_FOLDER]/scripts/others
           + uniref_path = [MAIN_FOLDER]/db/uniref90.fasta

        + others/printgc.sh
           + PROBUILD_PATH = /[UPPER_PATH]/gmsuite/probuild


So, These settings must be completed before starting P-CAPS server.
