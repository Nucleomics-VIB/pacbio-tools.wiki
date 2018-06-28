Generally, assembly of circular genomes or chromosomes leads to a partial duplication of the genome sequence. This need clipping and circularisation for which tools and method are available and exemplified below. 

REM: This page is derived from:
* https://github.com/PacificBiosciences/DevNet/wiki/8-plex-Ecoli-Multiplexed-Microbial-Assembly and
* https://github.com/PacificBiosciences/DevNet/wiki/Microbial-Multiplexing-Data-Set with addition of detailed commands.

### Configuration

```
# threads for parallel tasks
thr=84

# input BAM data
subreads=Ecoli_8plex_demo.barcoded.subreads.bam
```

### Assemble from subreads using SMRT-Link HGAP4

After completion, copy the resulting fasta assembly file to the local folder or link it as **raw_assembly.fasta**

### Alt | assemble with canu

**Canu** and DOC can be obtained from http://canu.readthedocs.io/en/latest/quick-start.html

Assemble using canu and default parameters and fasta formatted subreads 

```
# convert BAM to fasta
samtools fasta ${subreads} > subreads.fasta

canu -p canu_asm \
    -d canu_ecoli \
    genomeSize=5m \
    minReadLength=1000 \
    -pacbio-raw subreads.fasta

ln -s canu_ecoli/canu_asm.contigs.fasta raw_assembly.fasta
```

After completion, copy/link the resulting fasta assembly file to the local folder or link it as **raw_assembly.fasta**

### Create CCS reads to be used for polishing

Information about CCS can be found at https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Running-CCS
CCS reads are internal consensus sequences derived from each ZMVW and have the highest accuracy possible for PB data. They are used for polishing the final assembly.

When the CCS analysis is done under SMRT-Link, one fasta per barcode pair will be produced (+ one for 'unbarcoded' reads). These files can be merged into one fasta file and used for correction below or kept separate in case samples are of different origin.

```
subreads=Ecoli_8plex_demo.barcoded.subreads.bam
basename=Ecoli_8plex

ccs --numThreads=${thr} \
	--force \
	--Polish \
	--minLength=50 \
	--maxLength=30000 \
	--minPasses=1 \
	--minPredictedAccuracy=0.8 \
	--minZScore=-999 \
	--maxDropFraction=0.8 \
	--minPredictedAccuracy=0.8 \
	--minSnr=3.75 \
	--reportFile=${basename}.ccs.report \
	${subreads} \
	${basename}_ccs.bam

# Convert CCS reads to fasta
samtools fasta ${basename}_ccs.bam > ccs_polished_reads.fasta
```

### Run **circlator** using **SPAdes** as mapper

**Circlator** documentation is available from https://github.com/sanger-pathogens/circlator/wiki/

Information about this step can be read at https://github.com/sanger-pathogens/circlator/wiki/Task:-all

```
# reduce thr# to avoid RAM overflow
circ_thr=48

# specify the full path to SPAdes version 3.7.1
# from: https://sanger-pathogens.github.io/circlator/
export CIRCLATOR_SPADES=$BIOTOOLS/SPAdes371/bin/spades.py

circlator all \
    --threads ${circ_thr} \
    raw_assembly.fasta \
    ccs_polished_reads.fasta \
    circlator_results

# link the final circlator assembly to local folder
ln -s circlator_results/06.fixstart.fasta circlator.fixstart.fasta
```

### Alt | run **circlator** using **canu** as mapper

```
circlator all --assembler canu \
    --threads ${circ_thr} \
    polished_assembly.fasta \
    ccs_polished_reads.fasta \
    canu_circlator_results

# link the final circlator assembly to local folder
ln -s circlator_results/06.fixstart.fasta circlator.fixstart.fasta
````

### Polish the circlator assembly with Arrow and aligned subreads

Information comes from https://flowersoftheocean.wordpress.com/2018/04/16/polishing-pacbio-assemblies-with-arrow-and-pilon/

#### Align the PB subreads to the circlator assembly with minimap2

We use here **minimap2** which is faster than (blasr|bwa-mem) and considered good by the community. 
NB: The SAM generic output is piped to create directly a sorted BAM results (this may be heavy when your genome is large!).

```
# align subreads
minimap2 -x map-pb \
    -a \
    -t ${thr} \
    circlator.fixstart.fasta \
    subreads.fasta |
    samtools view -Sb - >
    mapped-Ecoli_8plex_subreads.bam

# pbbamify results
pbbamify --input=mapped-Ecoli_8plex_subreads.bam \
    --output=mapped-Ecoli_8plex_subreads.pb.bam \
    circlator.fixstart.fasta \
    Ecoli_8plex_demo.barcoded.subreads.bam 

# sort & index + cleanup large files
samtools sort mapped-Ecoli_8plex_subreads.pb.bam \
    -o mapped-Ecoli_8plex_subreads.pbs.bam &&
    pbindex mapped-Ecoli_8plex_subreads.pbs.bam &&
    rm mapped-Ecoli_8plex_subreads?(.pb).bam*
```

#### Polish the circlator assembly with arrow and subreads

**Arrow** uses the mapping information and subreads aligned sequence to correct the assembly. Several output are produced which can be used by different downstream tools.

```
arrow -j ${thr} \
	-r circlator.fixstart.fasta \
	-o arrow_polished_circlator_asm.fasta \
	-o arrow_polished_circlator_asm.fastq \
	-o arrow_polished_circlator_asm.gff \
	-o arrow_polished_circlator_asm.vcf \
	mapped-Ecoli_8plex_subreads.pbs.bam
```

### Alt | Polish the circlator assembly with Pilon and aligned CCS-polished-reads

Unlike Arrow, [Pilon](http://www.broadinstitute.org/software/pilon/), can be used with CCS-read mappings.

#### Align the PB CCS-reads to the circlator assembly with minimap2

```
minimap2 -x map-pb \
    -a \
    -t ${thr} \
    circlator.fixstart.fasta \
    ccs_polished_reads.fasta |
    samtools view -u - |
    samtools sort -o mapped-Ecoli_8plex_ccs.bam
```

#### Pilon polishing

From: http://sepsis-omics.github.io/tutorials/modules/cmdline_assembly/

```
java -Xmx64G -jar $BIOTOOLS/pilon/pilon.jar \
    --genome circlator.fixstart.fasta \
    --bam mapped-Ecoli_8plex_ccs.bam \
    --outdir pilon_CCS_polish \
    --output pilon_CCS-polished_circlator.fixstart \
    --fix all \
    --changes \
    --vcf \
    --tracks \
    --threads ${thr}
```

### Compare assemblies with quast

#### Get reference from NCBI

```
mkdir -p reference && cd reference
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.gff.gz
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/005/845/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
gunzip GCF_000005845.2_ASM584v2_genomic.fna.gz
gunzip GCF_000005845.2_ASM584v2_genomic.gff.gz
ln -s GCF_000005845.2_ASM584v2_genomic.fna EcoliK-12_MG1655.fa
ln -s GCF_000005845.2_ASM584v2_genomic.gff EcoliK-12_MG1655.gff
cd ../
```

#### Run the QUality ASsessment Tool (**[quast](http://bioinf.spbau.ru/quast)**) on all assemblies

```
ref=reference/EcoliK-12_MG1655.fa
gff=reference/EcoliK-12_MG1655.gff
hgap4=hgap4_merged_assembly.fasta
canu=raw_assembly.fasta
circlator=circlator.fixstart.fasta
circlator_arrow=arrow_polished_circlator_asm.fasta
circlator_pilon=pilon_polished_circlator_asm.fasta 

quast.py -o quast_compare \
    -R ${ref} \
    -G ${gff} \
    -t ${thr} \
    -l "hgap4,canu,circlator,arrow_circl,pilon_circl" \
    ${hgap4} \
    ${canu} \
    ${circlator} \
    ${circlator_arrow} \
    ${circlator_pilon}

# EcoliK-12_MG1655.fa, length = 4641652, num fragments = 1, GC % = 50.79
# hgap4, N50 = 4635027, L50 = 1, Total length = 4635027, GC % = 50.80, # N's per 100 kbp =  0.00
# canu, N50 = 4648216, L50 = 1, Total length = 4648216, GC % = 50.79, # N's per 100 kbp =  0.00
# circlator, N50 = 4642466, L50 = 1, Total length = 4642466, GC % = 50.79, # N's per 100 kbp =  0.00
# arrow_circl, N50 = 4642498, L50 = 1, Total length = 4642498, GC % = 50.79, # N's per 100 kbp =  0.00
# pilon_circl, N50 = 4642477, L50 = 1, Total length = 4642477, GC % = 50.79, # N's per 100 kbp =  0.00
```
