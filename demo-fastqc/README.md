# Package demo-fastqc

## Introduction

This package provides a Nextflow wrapper for [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/), a quality control tool for high-throughput sequencing data.

It runs FastQC on input sequencing files and generates quality control reports in HTML and ZIP formats.

The package uses FastQC version 0.11.9 through the Docker base image `pegi3s/fastqc:0.11.9`.

## Package development

The initial version of this package was created by the WorkFlow Package Manager CLI tool. Please refer to the [WFPM documentation](https://wfpm.readthedocs.io) for details on the development procedure, including versioning, updating, CI testing and releasing.

## Inputs

To be documented after confirming the implementation in `main.py` and the test parameter files.

## Outputs

To be documented after confirming the actual FastQC output files.

## Usage

### Run the package directly

With inputs prepared, you should be able to run the package directly using the following command.

Please replace the params file with a real one (with all required parameters and input files). Example params files can be found in the `tests` folder.

```bash
nextflow run tenjinchekar/awesome-wfpkgs1/demo-fastqc/main.nf -r demo-fastqc.v0.2.0 -params-file <your-params-json-file>
```

### Import the package as a dependency

To import this package into another package as a dependency, please follow these steps at the importing package side:

1. Add this package's URI `github.com/tenjinchekar/awesome-wfpkgs1/demo-fastqc@0.2.0` in the `dependencies` list of the `pkg.json` file.
2. Run `wfpm install` to install the dependency.
3. Add the `include` statement in the main Nextflow script to import the dependent package from this path: `./wfpr_modules/github.com/tenjinchekar/awesome-wfpkgs1/demo-fastqc@0.2.0/main.nf`.

