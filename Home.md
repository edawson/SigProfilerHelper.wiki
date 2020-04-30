Welcome to the SigProfilerHelper wiki!

SigProfilerHelper is a set of python scripts that wrap the SigProfilerMatrixGenerator and SigProfilerMatrixExtractor packages. SigProfilerHelper provides command-line interfaces for the typical workflows in these packages. The wiki also describes how to run these analyses on Biowulf, the National Institutes of Health high-performance compute system.

### Installation
We recommend downloading and running from the github repository:
```
git clone --recursive https://github.com/edawson/SigProfilerHelper
```

SigProfilerHelper relies on the SigProfilerExtractor and SigProfilerMatrixGenerator packages. We recommend installing older versions of SigProfiler as they seem to be more stable. You can install these using pip and the requirements.txt file:
```
cd SigProfilerHelper
pip install -r requirements.txt
```

or manually, which also allows you to install newer versions if you choose:
```
pip install --user SigProfilerExtractor==1.0.3
pip install --user SigProfilerMatrixGenerator==1.1.5
```

## SignatureAnalyzer
The SignatureAnalyzer section of the wiki includes instructions on how to run SignatureAnalyzer, the main alternative to SigProfiler.


## Running SigProfiler with SigProfilerHelper

### Installing a reference genome
To run signature extraction a valid reference genome must be installed. There are four available references: GRCh37, GRCh38, mm9, and mm10. The `install_reference.py` script handles installation:
```
#Usage: python install_reference.py -r <REF>
#To install GRCh37:
python install_reference.py -r GRCh37
```

### Generating the counts matrix
SigProfilerExtractor takes an N x M matrix of context counts per sample as input (where N is the number of samples and M is the number of mutational contexts). This file is placed in a directory by default. The `generate_matrix.py` script provides an easy-to-use CLI for generating the counts matrix.

The usage of `generate_matrix.py` is as follows:
```
python generate_matrix.py -h
usage: generate_matrix.py [-h] -m MAF [-i] [-e EXOME] [-p PROJECT]
                          [-d DIRECTORY] [-P] [-c CUSHION]

optional arguments:
  -h, --help            show this help message and exit
  -m MAF, --maf MAF     MAF file from which to extract matrix.
  -e EXOME, --exome EXOME
                        Exome data - restrict genome to exome regions
  -p PROJECT, --project PROJECT
                        Project name for output.
  -d DIRECTORY, --directory DIRECTORY
                        Input/Output directory
  -P, --plot            Output plots of input data.
  -c CUSHION, --cushion CUSHION
                        Adds an Xbp cushion to the exome/bed_file ranges for
                        downsampling the mutations.
```


Running `generate_matrix.py` will generate matrices for SBS, indels, and DBS:
```
python generate_matrix.py -m <MAF> -d output_dir
```

This will produce a directory called `output_dir` (the default is `sigprofiler_input`), with three subdirectories (one each for DBS/SBS/ID). The `-p <project>` arugment alters the name of the output files and the project title that is prepended to each sample.

### Extracting signatures
The counts matrices can now be used to extract signatures. This can be done with the `run_sigprofiler.py` script, which takes as input the parameters for the run and the outputs of `generate_matrix.py`:
```bash
python sigprofilerhelper/run_sigprofiler.py -t output_dir/output/SBS/PROJECT.SBS96.all -s 1 -e 2 -i 10 -c 4
```
The above is just a toy example - for full run instructions, please review the "Running SigProfilerHelper on Biowulf" wiki page.