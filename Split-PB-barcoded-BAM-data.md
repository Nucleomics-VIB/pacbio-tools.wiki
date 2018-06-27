Subread data that has already been barcoded can be split in several BAM subsets using the information stored in the 12th field of the BAM data. A simple awk command does the job here (and may need editing when the SAM format would change and the 12th position move elsewhere). The output is further sorted and indexed and ready for other analyses.

```
bc_subreads=my.barcoded.subreads.bam
samtools view ${bc_subreads} | \
    awk 'BEGIN{FS="\t"; OFS="\t"}
        {
            if ($12 ~ /^bc:/) {split($12, bc,","); print $0 > "split_bc."bc[2]"_"bc[3]".sam"}
        }'
# extract original header
samtools view -H ${bc_subreads} > header.sam

# add header to each subset, sort, index, save as bam, and delete sam raw data
for s in split_bc.*.sam; do
cat header.sam ${s} | samtools view -Sb - | samtools sort -n - > ${s%.sam}.bam && \
samtools index ${s%.sam}.bam && \
rm plit_bc.*.sam
done
```
The result are N indexed bam files with in each the extracted reads for one barcode