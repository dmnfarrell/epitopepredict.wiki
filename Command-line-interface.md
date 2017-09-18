Installing the package provides the command epitopepredict in your path. This is a command line interface to the library without the need for any Python coding. It provides pre-defined functionality with settings specified in a text configuration file. Using this you can make mhc predictions with your chosen alleles and predictor. Additional analysis can also be done.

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
[prediction]
predictors = tepitope,iedbmhc1
mhc2alleles = HLA-DRB1*0101,HLA-DRB1*0103,HLA-DRB1*0401,HLA-DRB1*0404
mhc1alleles = HLA-A*01:01,HLA-A*03:01
n = 2
cutoff_method = default
cutoff = 0.97
genome = zaire-ebolavirus.gb
path = results
prefix = _
names = 
plots = no
genome_analysis = no
```
### Examples

#### MHC-II binding predictions for preset alleles of proteins in a genbank file

