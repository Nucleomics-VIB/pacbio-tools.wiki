NB: This page was adapted from **[Ben Learch's earlier page](https://github.com/ben-lerch/BaseMod-3.0)**

The commands have been modified in order to comply to the latest syntax (5.1) and may not keep working with future versions.

# Check dependencies and Collect data needed for the analysis

The user will need:

* samtools, SMRTtools (part of SMRTLink), [pbbamify](https://github.com/PacificBiosciences/pbbam/wiki/pbbamify), [minimap2](https://github.com/lh3/minimap2)

Installing these tool sis not covered here and should be done using info on the linked pages.

* a reference assembly file in fasta format, for convenience, a symlink to this file, named *reference.fasta* should be created to point to the original fasta file. Additionally, a *.fai* index should be created using this alias with *samtools faidx*

* a subread file obtained from the Sequel instrument or *fof* list pointing to several such files



# Map the subreads to the reference fasta file using pbalign (slow!!!)

# Use another mapper than with pbalign (blasr) : minimap2

**[Minimap2](https://github.com/lh3/minimap2)**, developed by Heng Li is much faster than blasr and is increasingly adopted by pacbio long read users. We cannot be sure at this point that minimap2 pmappings are identical to those returned by blasr and perfectly fitted for Motif analysis but it is clear that using minimap2 instead of pbalign/blasr leads to a manyfold decrease in compute time (not measured).

