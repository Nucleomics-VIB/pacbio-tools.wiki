Subread data that has already been barcoded can be split in several BAM subsets using the information stored in the 12th field of the BAM data. A simple awk command does the job here (and may need editing when the SAM format would change and the 12th position move elsewhere). The output is further sorted and indexed and ready for other analyses.

### Extract each barcode pair data to a separate SAM file (header-less)

```
bc_subreads=my.barcoded.subreads.bam
samtools view ${bc_subreads} | \
    awk 'BEGIN{FS="\t"; OFS="\t"}
        {
            if ($12 ~ /^bc:/) {split($12, bc,","); 
                print $0 > "split_bc."bc[2]"_"bc[3]".sam"}
        }'
```

### Extract the original header

```
samtools view -H ${bc_subreads} > header.sam
```

### Convert SAM to BAM

Add header to each subset, sort, save as bam, index, and delete the extracted SAM data

```
for s in split_bc.*.sam; do
echo "# processing ${s}"
cat header.sam ${s} | samtools view -Sb - \
    | samtools sort -n - > ${s%.sam}.bam && \
    samtools index ${s%.sam}.bam && \
    rm ${s}
done && rm header.sam
```

The results are 'N' sorted and indexed PB-BAM files containing each the extracted subreads for one barcode pair.

### Alt | Split a barcoded subread dataset into separate subsets using the PB **dataset** command

Provided the BAM was barcoded and that a companion subreadset.xml is present next to it, one can run the following PB command.

```
myxml=Ecoli_8plex_subreadset.xml
outdir=Ecoli_8plex_demultiplex
mkdir -p ${outdir}
dataset split --barcodes --outdir ${outdir} ${myxml}
# the command creates 'N' subreads_barcoded.chunk<N>.subreadset.xml files

# create subset BAM files from each produced subreads_barcoded.chunk<N>.subreadset.xml
for ((i=0; i<${N}; i++)); do
dataset consolidate subreads_barcoded.chunk${i}.subreadset.xml subreads_${i}.bam subreads_${i}.xml
done
```

The result will be 'N' xml files and 'N' matched BAM files, one for each barcode pair.

### Import barcode data into SMRT Link

Provided you have access to a SMRT Link instance, the following command allows importing the merged and barcoded dataset from the terminal

#### Configuration

```
SMRT_HOST=<your host name>
SMRT_PORT=<the port used by your SMRTLink instance, default to 9091>
bc_subreads=my.barcoded.subreads.bam
```

#### Prepare and upload

```
# create xml 
dataset create --type SubreadSet --name ${bc_subreads%.bam} ${bc_subreads%.bam}_subreadset.xml ${bc_subreads}

# upload to SMRTLink
pbservice import-dataset --host $SMRT_HOST --port $SMRT_PORT ${bc_subreads%.bam}_subreadset.xml
```

### Import barcode subsets into SMRT Link

Similarly, the extracted subsets can be added to SMRT Link as independent datasets from the terminal

#### Configuration

```
SMRT_HOST=<your host name>
SMRT_PORT=<the port used by your SMRTLink instance, default to 9091>
basename=<the sample prefix you want to see in SMRT Link>
```

#### Prepare and upload

```
for b in split_bc.*.bam; do

# index bam
pbindex ${b}

# create xml 
dataset create --type SubreadSet --name ${basename}_${b%.bam} ${b%.bam}_subreadset.xml ${b}

# upload to SMRTLink
pbservice import-dataset --host $SMRT_HOST --port $SMRT_PORT ${b%.bam}_subreadset.xml

done
```