* **/home/peter/utilities2/subtract_rpkm.pl** # July 2017 script take a tab delimited text of RPKMs (with first column text) and returns the same# table but subtracting the first column from the values
* **/home/peter/utilities2/read_number_small_RNA.pl** # June 2017 takes the output file of a small RNA library and reports the number of reads
* **/home/peter/utilities2/prep_with_norm.pl** # August 28, this script take paired file result of "clean_pair.pl" and normalizes the data and gets it ready for trinity
* **/home/peter/utilities2/split_file.pl** #oct 2010.  Splits a fastq file #Jan 2011.  Keep running out of memory, so modifying it to know how long to make it.#Tue 14 Jun 2011 03:09:06 PM PDT updated so it reports the part names with the original file name#April 2013.  Revesied this to work with fasta and fastq files.  The reason it's not as simple as it could be is because I don't want to load the whole file into memory.  So need to do a lot work around that.
* **/home/peter/utilities2/combine-colums-csv.pl** # January 2018 upated to report mutliple data points# July 2017 updated to allow options
* **/home/peter/utilities2/run_clean_single.pl** # March 2019 runs the clean_single.pl script on all the files in the current directory with a specied pattern
* **/home/peter/utilities2/filter_fq_by_length.pl** # June 2019, filter fq by length
* **/home/peter/utilities2/parse_bam.pl** 
* **/home/peter/utilities2/countsamhits.pl** #August 2012.  Takes a SAM formated file as input, returns returns number of reads per transcript, but counting only one read per transcript if it maps to multiple locations on the same read# see the README file associated with this called ./utilities/README_countsamhits
* **/home/peter/utilities2/parse_clustalw_output.pl** ### August 2017. Takes clustalw output and reports stats
* **/home/peter/utilities2/recreate_small_RNA.pl** ### August 2017. Take a small RNA fasta file where the duplicates are identified in the fasta header and creates a new file with unique names for each sequence
* **/home/peter/utilities2/find_unique_pattern.pl** # Nov 2018 finds a particular pattern in a file an returns# all instances, reporting duplicates only once
* **/home/peter/utilities2/parse_blastxml.pl** # Mon 07 May 2012 02:04:14 PM PDT parses output of blast xml
* **/home/peter/utilities2/organize_scripts.pl** #looks though the files specified by a given path and return wiki formated description
* **/home/peter/utilities2/update_firefox_spellcheck.pl** # Takes a list of dictionary files on the command line (if no files provided prints help)# and outputs to the command line a single dictionary file with the words merged
* **/home/peter/utilities2/featurestable2gff.pl** # January 2018 takes as input a file downloaded from NCBI as a features table <send to> <file> <features table> and returns a simple gff file
* **/home/peter/utilities2/ORF2gff.pl** # August 2017 takes ouput of NCBI progam ORFfinder and returns gff formated file#use strict
* **/home/peter/utilities2/filter_fq_by_fa.pl** # Aug 2015 This script takes as input a fasta file and a fastq file and filters out the fastq by the fasta sequences
* **/home/peter/utilities2/parse-gtf.pl** ### August 2014. Takes a genome file, a gtf file and extracts the appropriate sequences into a fasta file
* **/home/peter/utilities2/split_pair.pl** # May 9, 2012 takes a fastq file with paired reads, checks that names all match and produces two files with the paired reads# Thu 10 May 2012 11:00:06 AM PDT modified to remove the /1 or /2 from the end of the file# July 2012, modified from split_pair.pl to account for input sequences that already have /1 and /2# May 2013, tightened up the script, made it recognize two types of input
* **/home/peter/utilities2/combine_goterms.pl** # March 2019 Take go terms exported by biomart and collapses multiple lines with the same# reference to a single line
* **/home/peter/utilities2/u1a10-detect.pl** #Takes a SAM file and report location of U1A10 overlaps#updated Oct 2013 to accept broader range of sam input, still needs lots of work
* **/home/peter/utilities2/parse_embl.pl** # October 2018 Takes a .embl formated file and returns specied sections# I tried using the bioperl Bio::SeqIO but it keeps getting thrown off
* **/home/peter/utilities2/convert_blast2tab.pl** #Takes a blast output as text file and coverts it to a tab delimited file
* **/home/peter/utilities2/parse_gff.pl** # Jan 2019 Take as gff file as input and processes it
* **/home/peter/utilities2/compare_fasta.pl** ### compares the headers between two fasta files### assumes file 1 is the reference so looks for headers of file 1 inside of headers for file 2
* **/home/peter/utilities2/cleanfasta.pl** # Feb 2020, Takes a fasta file and reformats it according to the rules set. Improvement on cleanfile.pl
* **/home/peter/utilities2/randomfastq.pl** #Takes two fastq file (one in each direction), shuffles the sequences and returns files with the sequences randomized
* **/home/peter/utilities2/combine-colums.pl** # January 2018 upated to report mutliple data points# July 2017 updated to allow options
* **/home/peter/utilities2/cleanfile.pl** # this script takes a file as input and and output the same file without white spaces# jan 08.  updated to ignore Fasta title lines# March 2013 updated to do more cleaning
* **/home/peter/utilities2/fq2fa.pl** # Oct 2018 convert fastq to fasta format
* **/home/peter/utilities2/filesize.pl** # takes in a file and formats either fasta or fastq and return the number of reads in the files
* **/home/peter/utilities2/count_bam-gtf.pl** # August 2013.  This script takes as input a .bam file and a gtf.  Reports the number of overlaps# makes use of bedtools (must be installed)# Sept 2016. Updated so a size of a bam file can be added and rpkm is calculated# January 2018 Make sure bedtools is installed.  Also, the gff file cannot have spaces in the ID, replace spaces with "-"
* **/home/peter/utilities2/RepeatMasker/rm-coverage.pl** # take rm .out file and summarizes famillies and classes
* **/home/peter/utilities2/RepeatMasker/rm2gff3.pl** # April 2014 Takes output of RE blast the output
* **/home/peter/utilities2/RepeatMasker/rm2bed.pl** # converts a repeat masker output file to a bed file
* **/home/peter/utilities2/fasta/remove_fasta.pl** # This script take a fasta file and a list of headers and returns fasta without sequences with headers# currently set up only to only report match (opposite of standard, edit lines #42 and #48)
* **/home/peter/utilities2/fasta/cmpalig.pl** # Jan 2014 this script compares two fasta files (such as alignments) using blat # and outputs data using this 
* **/home/peter/utilities2/fasta/format_fasta.pl** # Feb 2016 take a fasta file as input and returns the file reformated as desired
* **/home/peter/utilities2/fasta/rm_title_spaces_fasta.pl** # Oct 2018 Take a fasta file and replaces spaces in the title with "_"
* **/home/peter/utilities2/fasta/sort_fasta.pl** # November 2018 Take a fasta file as input and sorts it by header
* **/home/peter/utilities2/fasta/fas2rm.pl** ##### Takes a fasta file as input and returns a repeatmasker formated file to STOUT
* **/home/peter/utilities2/fasta/rename_fasta.pl** # December 2018 changes the names of a fasta file
* **/home/peter/utilities2/fasta/edit_fasta.pl** # November 2018 Take a fasta file returns the same file with specified edits
* **/home/peter/utilities2/fasta/match_fasta.pl** # November 2018 Takes two fasta file and returns files with matching headers# designed for nucleotide and associate protein in mind# first sequence ($i1) is the reference for what should be output
* **/home/peter/utilities2/fasta/randomfasta.pl** # June 2015 samples random sequences from a fasta formated file
* **/home/peter/utilities2/fasta/checkfile.pl** # This script checks a fasta file for duplicate headers
* **/home/peter/utilities2/fasta/fasta2bed.pl** # July 2014 takes a fasta file and turns it into a simple bed file
* **/home/peter/utilities2/gbrowse/gtf2sqlite.pl** # Wed 16 Nov 2011 09:02:23 AM PST Takes either .gff3 or .gtf file as input and coverts it to an sqlite database for use with gbrowse
* **/home/peter/utilities2/gbrowse/split_bambyori.pl** # May 2016 Takes a bam file as input and returns two bam files with strands separated