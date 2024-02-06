# Notes from Lecture 

* We are going to be using Bulk RNASeq data due to it's decent coverage, mature tech and appropriate dataset sizes to run on my computer.

* The work flow for processing Bulk RNASeq data for differential expression is as follows 
> 1. Alignment & Assembly. Processing of FASTQ files
> 2. Quantification to generate counts for the data. 
> 3. Normalization & Filtering
> 4. Modelling

* We want a dataset that has already been aligned, assembled and quantified. SO it should have count data

* Choose a dataset of interest to you

* GEO is a good source for selecting the dataset. It is reliable, has many different types of data. Since the dataset needs to be pulled using r code, GEO having the most developed existing tools to pull datasets from it also makes it the best option.