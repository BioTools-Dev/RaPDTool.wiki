# Welcome to the RaPDTool wiki!

## ### RaPDTool is an experimental tool to carry out various bioinformatic tasks in a simple way, namely:

**     **Taxonomic profiling****

**       ****Metagenomic binning******

  **     ****Estimation of Completeness and Redundancy******

**         ****Estimation of taxonomic neighborhoods on individual genomic composites******


# Quick Start

**Inputs**

All you need to begin whith RaPDTool is a **_metegenomic assembly_** and a _**reference database**_ (_-i_ and _-d_ options)

The reference database can be downloaded from

              https://figshare.com/ndownloader/files/30851626  (NCBI Prokaryotic type material genomes with standing in nomenclature )
                    
              https://figshare.com/ndownloader/files/30863182   (GTDB r202 )

Use one of these databases depending on your goals. NCBI type material contains a more curated but less diverse taxonomic corpus. GTDB proposes an alternative but interesting taxonomy especially for new genomes.

**Dependencies**

Make sure you have _**all dependencies installed and functional**_. The best way to do this is under conda environment, type

      $  conda install focus metabat2 binning_refiner miComplete mash 

or by installing the dependencies individually

**Software**

Clone this repository to the directory of your choice:

      $  git clone https://github.com/ayixon/RaPDTool.git 

Copy the input files (**_assembly_** and **_database_**) to the RaPDTool/ directory and and move into it with the _cd_ command

     
**Once there, run**

     ./rapdtool.py -i INPUT.fasta  -d  DATABASE.msh -r OUTPUT_FOLDER

The first time the software is executed some R and binning refiner dependencies are installed which may take a while. This only happens once.
