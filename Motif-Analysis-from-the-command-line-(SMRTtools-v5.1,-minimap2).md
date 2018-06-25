NB: This page was adapted from **[Ben Learch's earlier page](https://github.com/ben-lerch/BaseMod-3.0)**

The commands have been modified in order to comply to the latest syntax (5.1) and may not work with future versions.

## Check dependencies and Collect data needed for the analysis

The user will need:

* samtools, SMRTtools ([part of **SMRTLink**](https://www.pacb.com/support/software-downloads/)), [pbbamify](https://github.com/PacificBiosciences/pbbam/wiki/pbbamify), [minimap2](https://github.com/lh3/minimap2)

  *REM: Installing these tools is not covered here and should be done using info on the linked pages.*

* a reference assembly file in fasta format, for convenience, a symlink to this file, named *reference.fasta* should be created to point to the original fasta file. Additionally, a *.fai* index should be created using this alias with:

  _samtools faidx reference.fasta_

* a subread file obtained from the Sequel instrument or *fof* list pointing to several such files

  For convenience, a symlink to the bam file should be created and named subreads.bam. A PB index file should be created for this data using:

  _pbindex subreads.bam_

## Map the subreads to the reference fasta file using pbalign (slow!!!)

The mapping results are saved in a file named *aligned_subreads.bam*. Note the custom parameters passed to blasr in the second line.

```
pbalign --concordant --hitPolicy=randombest --minAccuracy 70 --minLength 50 \
    --algorithmOptions="-minMatch 12 -bestn 10 -minPctIdentity 70.0" \
    subreads.bam reference.fasta aligned_subreads.bam

# create PB index
pbindex aligned_subreads.bam
```

### Use another mapper than with pbalign (blasr) : minimap2

**[Minimap2](https://github.com/lh3/minimap2)**, developed by Heng Li is much faster than blasr and is increasingly adopted by pacbio long read users. We cannot be sure at this point that minimap2 mappings are identical to those returned by blasr and perfectly fitted for Motif analysis but it is clear that using minimap2 instead of pbalign/blasr leads to a manyfold decrease in compute time (not measured).

```
# we use here 24 threads; adapt to your machine
thr=24

# align reads to the reference and convert output to BAM
minimap2 -ax map-pb reference.fasta subreads.bam -t ${thr} \
    | samtools view -b > minimap2.bam
```

### Convert the minimap2 mappings to the official PB BAM standard

When using alternate mappers like minimap2, the alignments need be converted to proper PB BAM alignment file using _[pbbamify](https://github.com/PacificBiosciences/pbbam/wiki/pbbamify)_.

![pbbamify](https://raw.githubusercontent.com/pbjd/img/master/pbbamify_flow.png)

```
pbbammify --input=minimap2.bam --output aligned_subreads.bam reference.fasta subreads.bam

# create index
pbindex aligned_subreads.bam
```

## Find modifications with the kinetic tools

Some additional parameters were added to the command based on the manpage (default values used below). They, and many others, might be tuned in your specific cases to get better results. The command below does not work when pairing with a control sample, => **[Read the doc](https://github.com/PacificBiosciences/kineticsTools/blob/master/doc/manual.rst)**.

NB: "--bigwig basemods.wig" is optional and leads to the addition of a BigWig file ready for visualisation in [SMRTView](https://github.com/PacificBiosciences/DevNet/wiki/SMRT-View) or genome browsers.

```
# pvalue default to 0.01 but the original page decreased it and so do we
pvalues=0.001

ipdSummary aligned_subreads.bam \
        --reference reference.fasta \
        --gff basemods.gff \
        --csv basemods.csv \
        --bigwig basemods.wig \
        --pvalue ${pvalue} \
        --numWorkers ${thr} \
        --identify m4C,m6A \
        --minCoverage 3 \
        --methylMinCov 10
```

## Find Motifs with motifMaker

REM: This step is parallelised by default (-p is implicit). The command returns some summary info which are redirected to a log file on the last (optional) line.

```
motifMaker find \
        -f reference.fasta \
        -g basemods.gff \
        -m 30 \
        -o motifs.csv \
        -p \
        2>&1 | tee -a motifMaker_find_log.txt
```

## Analyse and refine Motifs with motifMaker

```
motifMaker reprocess \
        -f reference.fasta \
        -g basemods.gff \
        --minFraction 0 \
        -m motifs.csv \
        -o motifs.gff
```

## Results

You should end up with, among other files, *basemods.gff*, *motifs.gff*, and if succesful, *motifs.csv* files. A BigWig file is also created for genome browser visualisation when the option '--bigwig basemods.wig' was added above.