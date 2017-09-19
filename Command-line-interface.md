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
mhc2alleles = HLA-DRB1*0101,HLA-DRB1*0103,HLA-DRB1*0401,HLA-DRB1*0404
mhc1alleles = HLA-A*01:01,HLA-A*03:01
n = 2
cutoff_method = default
cutoff = 0.97
sequences = zaire-ebolavirus.gb
path = results
prefix = _
names = 
plots = no
genome_analysis = no
```

Settings explained:

| name   | example value   | meaning  |
|--------|-----------------|----------|
|predictors | tepitope,iedbmhc1 |
|mhc2_alleles | HLA-DRB1\*0101,HLA-DRB1\*0103,HLA-DRB1\*0401 | list of MHC-I alleles |
|mhc1_alleles | HLA-A\*01:01,HLA-A\*03:01 | list of MHC-I alleles |
|preset_alleles | common_human_mhc2 | preset list of alleles |
|n | 3 | minimum number of alleles for promiscuous binders |
|cutoff_method | default | cutoff method default |
|cutoff | 0.97 | percentil cutoff for counting promiscuous binders |
|sequences | zaire-ebolavirus.gb | set of protein sequences in genbank or fasta format |
|path | . | folder to save results to, can be empty for current folder |
|prefix | results | prefix for results folders |
|names | Rv0011c,Rv0019c | protein/sequence/locus tag names to predict in your file, optional |
|plots | yes | make plots of protein binders |
|genome_analysis | no | global analysis for all proteins |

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
sequences = zaire-ebolavirus.gb
path = results
prefix = _
names = 
plots = yes
genome_analysis = no
```

### Outputs

In each results folder you will find csv files with the predictions for each sequence. This is the primary raw output. There is a separate folder for each prediction method. These folders can be re-used as input in the analysis section without re-running predictions.
