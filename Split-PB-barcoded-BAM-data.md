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

### Import barcode subsets into SMRT Link

Provided you have access to a SMRT Link instance, the following command allows importing each separate dataset  from the terminal

#### Configuration

```
SMRT_HOST=<your host name>
port=<the port used by your SMRTLink instance, default to 9091>
```

#### Prepare and upload

```
for b in split_bc.*.bam; do

# create xml 
dataset create --type SubreadSet --name ${b%.bam} ${b%.bam}.xml ${b}

# upload to SMRTLink
pbservice import-dataset --host $SMRT_HOST --port ${port} ${b%.bam}.xml

done
```