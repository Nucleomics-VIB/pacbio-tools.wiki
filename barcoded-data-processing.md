subrad data that has already be barcoded can be split in several subsets using the information stored in teh 12th field of the BAM data. A simple awk command does the job (and may need editing when the SAM format would change and the 12th position move elsewhere).

NB: The code below expects symetrical barcodes and only considers the first barcode id.

```
bc_subreads=my.barcoded.subreads.bam
samtools view ${bc_subreads} | \
    awk 'BEGIN{FS="\t"; OFS="\t"}
        {if ($12 ~/bc:/) split($12, bc,","); print $0 > "split_bc."bc[2]".sam"}
        }'
# extract original header
samtools view -H ${bc_subreads} > header.sam

# add header to each subset
for s in split_bc.*.sam; do
cat header.sam ${s} | samtools view -Sb - | samtools sort -n - > ${s%.sam}.bam && \
samtools index ${s%.sam}.bam
done
```
The result are N indexed bam files with in each the extracted reads for one barcode