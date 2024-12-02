## Preparation

### Recommanded environments with version tested:

+ Linux system with 64 bit CPU
+ Bcftools v1.11
+ Bedtools v2.29.2
+ python v3.7.6
+ python packages:
  + hmmlearn v0.2.4
  + scikit_learn v1.3.2
  + openpyxl v3.0.7
+ R v3.6
+ R packages:
  + ComplexHeatmap v2.0.0
  + qtl v1.46-2
+ Golang 1.20.3 linux/amd64
+ gcc version 11.2.1 20220127 (Red Hat 11.2.1-9) (GCC)
+ Node v14.17.5
+ Node packages:
  + d3@4.13.0
  + jsdom@15.2.1
  + jspdf@2.5.1
  + svg2pdf.js@2.2.1

The softwares above should be added into the PATH of the user setting to make sure that they can be correctly executed.

### Input file format

Example files are shown in `ExampleFiles/`. Details are listed below.

#### Chromosome length file (`ExampleFiles/ChrLen.txt`)

A tab-splited text file that contains the length of each involved chromosomes. The unit of chromosome length is basepairs.

An example of the file content is shown below. The first column contains the name of chromosomes, and the second column is their length.

```plain
chr1A	594102056
chr1B	689851870
```

#### Variant call format files (VCF or BCF files, `ExampleFiles/vcfs`)

The variant call format files of the whole population (along with the parents) should be put into one folder (symbolic links are also acceptable) and be split into separate files by the chromosomes. The file name of those separate VCF/BCF files should be following the format `<CHRID>.bcf.gz`. If you already have one VCF/BCF file that contains variants on more than one chromosomes, symbolic links can also be used to create the illusion that files have already been split by chromosomes (although this may result in some performance loss).

Note that the `<CHRID>` should be consistent with those in the `Chromosome length file`, and the `.bcf.gz` in the naming format should be filled in the `VcfFileSuffixes` item of the configuration file (which will be introduced at the last of this section). The VCF/BCF file should be ziped with `bgzip`, and should be indexed by `bcftools` as well.

The design of the configuration item `VcfFileSuffixes` is to provide some more flexibility in file naming, which means you can also use the file suffixes such as `.sorted.bcf.gz` or `.filtered.bcf.gz` to remind some pre-processes.

An example of the directory structure is shown below.

```plain
ExampleFiles/vcfs
┣━ chr1A.bcf.gz
┣━ chr1A.bcf.gz.csi
┣━ chr1B.bcf.gz
┗━ chr1B.bcf.gz.csi
```

#### Binary Alignment Map (BAM) files (`ExampleFiles/bams`)

Like VCF files, all BAM files also need to be placed in the same folder, and should also be separated by the chromosomes. The naming format of BAM files should be like `<SampleID>.<CHRID>.bam`, in which the `<SampleID>` should be consistent with the sample IDs in VCF (BCF) files, and the `<CHRID>` should be consistent with those in the `Chromosome length file`.

An example of the directory structure is shown below.

```plain
ExampleFiles/vcfs
┣━ Parent1.chr1A.bam
┣━ Parent1.chr1A.bam.bai
...
┣━ RIL02.chr1B.bam
┗━ RIL02.chr1B.bam.bai
```

#### List of RIL-IDs (`ExampleFiles/RilList.txt`)

An one-column text file that listed the IDs of involved RILs. Those IDs should be consistent with the sample IDs in VCF (BCF) files.

An example of the file content is shown below.

```plain
RIL01
RIL02
```

#### Phenotype data of RILs (`ExampleFiles/pheno.txt`)

To use the built-in QTL mapping module, phenotype data of RILs is needed. 

An example of the file content is shown below. The first two lines are fixed, and should not be changed. The "SL" in the 3rd line represents the abbreviation for the phenotype. From the 4th line, there're recorded with the format of `<RILID>\t<Phenotype value>\n`. The `RILID` should be matched with those in the RIL-ID-list file above.

```plain
<Phenotype>
taxa	data
Taxa	SL
R01	9.765000000008106
R02	9.825000000008103
```

#### Configuration file (`ExampleFiles/config.json`)

An example of the file content is shown below. 

- The value of `transmat_` and `emissionprob_` can be retained if there's no special need.
- The value of `TmpFolderPath` should be given with a path that the current user has write permission to.
- The value of `MaxThreads` represents the maximum number of subprocesses at runtime and shouldn't be larger than the maximum number of CPU threads.
- The value of `ResolutionInKb` decided the size of the genome window in the output results. Generally speaking, my personal suggestion is to set it to `500`.
- The value of `ParentsName` should be a list object with two elements, which are the IDs of parents, respectively. They should be consistent with the sample IDs in VCF (BCF) files.
- The other configuration items are the paths or file suffixes of those files introduced above, and would be omitted here.

```json
{
    "ChromosomeLengthFile": "ExampleFiles/ChrLen.txt",
    "BamFolder": "ExampleFiles/bams",
    "VcfFolder": "ExampleFiles/vcfs",
    "VcfFileSuffixes": ".bcf.gz",
    "ParentsName": ["Parent1", "Parent2"],
    "OffspringListFile": "ExampleFiles/RilList.txt",
    "ResolutionInKb": 50,
    "MaxThreads": 50,
    "TmpFolderPath": "ExampleFiles/tmp",
    "PhenotypeFile": "ExampleFiles/pheno.txt",
    "transmat_": [
        [0.9, 0.08, 0.02],
    	[0.15, 0.7, 0.15],
    	[0.02, 0.08, 0.9],
    ],
    "emissionprob_": [
        [0.9, 0.04, 0.04, 4e-05, 0.02],
        [0.05, 0.1, 0.7, 0.1, 0.05],
        [0.02, 4e-05, 0.04, 0.04, 0.9]
    ]
}
```