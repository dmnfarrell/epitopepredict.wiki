Installing the package provides the command epitopepredict in your path. This is a command line interface to the library without the need for any Python coding. It provides pre-defined functionality with settings specified in a text configuration file. Using this you can make mhc predictions with your chosen alleles and predictors. You can also choose to do additional analysis of the results. Since it may take some time to predict many sequences/many alleles the analysis can be run on existing predictions.

#### Table of Contents  
* [Usage](#usage)  
* [Configuration](#configuration-file-settings)
* [Examples](#examples)
* [Outputs](#outputs)

### Usage

Usage largely involves setting up the config file and having your input files prepared. Running the command `epitopepredict -c <yourfilename>.conf` will create a new config file for you to work from if it doesn't exist. Just edit this with a text editor and then to execute:

```
epitopepredict -c <yourfilename>.conf -r
```

### Configuration file settings

The advantage of configuration files is in avoiding long commands that have to be remembered or are prone to mistakes. Also the config files can be kept to recall what setting we used or to copy them for another set of files. The current options available in the file are shown below.

```
[base]
predictors = tepitope,iedbmhc1
mhc2_alleles = HLA-DRB1*0101,HLA-DRB1*0103,HLA-DRB1*0401,HLA-DRB1*0404
mhc1_alleles = HLA-A*01:01,HLA-A*03:01
preset_alleles =
mhc1_length = 11
mhc2_length = 15
n = 2
cutoff_method = default
cutoff = 4
sequence_file = zaire-ebolavirus.gb
path = results
overwrite = yes
verbose = no
names = 
plots = no
genome_analysis = no
[paths]
iedbmhc1_path = 
iedbmhc2_path =
```

Settings explained:

| name   | example value   | meaning  |
|--------|-----------------|----------|
|predictors | tepitope | name of predictor can be: tepitope, iedbmhc1, iedbmhc2, netmhciipan, mhcflurry|
|mhc1_alleles | HLA-A\*01:01,HLA-A\*03:01 | list of MHC-I alleles |
|mhc2_alleles | HLA-DRB1\*0101,HLA-DRB1\*0103,HLA-DRB1\*0401 | list of MHC-II alleles |
|preset_alleles | common_human_mhc2 | preset list of alleles (see below) |
|mhc1_length | 11 | length of n-mers for MHC-I prediction |
|mhc2_length | 15 | length of n-mers for MHC-II prediction |
|n | 3 | minimum number of alleles for promiscuous binders |
|cutoff_method | default | cutoff method default |
|cutoff | 0.97 | percentile cutoff for counting promiscuous binders |
|sequence_file | zaire-ebolavirus.gb | set of protein sequences in genbank or fasta format |
|path | results | folder to save results to, can be empty for current folder |
|overwrite | no | overwrite the previous results |
|names | Rv0011c,Rv0019c | protein/sequence/locus tag names to predict in your file, optional |
|plots | yes | make plots of protein binders |
|genome_analysis | no | global analysis for all proteins |
|iedbmhc1_path | | folder where the IEDB tools are installed, not required unless you use them|

### Preset allele lists

For convenience these are lists of common alleles that you can use without having to type allele names into the config file. Use `epitopepredict -p` to see the available presets

The current selection is:

|name | description |
|-----|-------------|
|mhc1_supertypes | 6 MHC-I supertypes |
|us_caucasion_mhc1 | 30 most common US caucasion MHC-I |
|mhc2_supertypes | 7 MHC-II supertypes |
|human_common_mhc2 | 14 most prevalent HLA-DR alleles worldwide |
|bovine_like_mhc2 | 8 HLA-DR alleles chosen to approximate bovine response |

### Examples

#### MHC-II binding predictions for preset alleles of proteins in a genbank file

Using preset allele lists saves you the trouble of writing the alleles out. You can get the built-in presets by using -p at the command line. If you provide MHC-I alleles for a class II predictor like tepitope the program will give an error.

```
[base]
predictors = tepitope
presetalleles = common_human_mhc2
n = 2
cutoff_method = default
cutoff = 0.97
sequence_file = zaire-ebolavirus.gb
path = results
names = 
plots = yes
genome_analysis = no
```

### Outputs

In each results folder you will find csv files with the predictions for each sequence. This is the primary raw output. There is a separate folder for each prediction method. These folders can be re-used as input in the analysis section without re-running predictions.
