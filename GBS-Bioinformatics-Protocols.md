# First steps
## Decompressing .ora files

When we get libraries back from Sick kids, they come as a .fastq.ora file that needs to be decompressed before we can demultiplex.

This is done using an Illumina proprietary software called DRAGEN, which can be downloaded here: [DRAGEN](https://support.illumina.com/sequencing/sequencing_software/DRAGENORA.html)

More information on how this decompression works is here: [Ora Compression Help](https://help.dragen.illumina.com/product-guides/dragen-v4.3/ora-compression)

```
orad -d --gz Library.fastq.ora --ora-reference ~/Downloads/orad_2_6_1/oradata/

```

You will either need to have added the orda (DRAGEN) software to your bin to make this work, or you will need to reference where it lives (i.e. in downloads).

-d decompression

--gz decompress in gz format

--ora-reference tells the software where the ordata references are. Our data will be compressed with homo sapiens reference, because this is how sick kids does this so that they can put multiple libraries on the lane. I've been reassured that this shouldn't result in a loss of data.

## Moving the library to compute canada
Once you've downloaded the library from sick kids (and either before or after you've decompressed it), you'll have to transfer it to compute canada. The easiest way to do this is using rsync (but see more directions and options here: [transferring data](https://docs.alliancecan.ca/wiki/Transferring_data)).

From within the folder where the library is, this will look like this:

```
rsync -avzh --no-g --no-p Library1-Mouse_Fescue_S1_L008_R1_001.fastq.ora mcfarlas@cedar.computecanada.ca://home/mcfarlas/projects/def-mcfarlas/GBS_libraries

```

## Unzipping the .fastq.gz 

## Bioinformatics Pipeline document created by Amanda Meuser
[Bioinformatics_Pipelines.pdf](https://github.com/user-attachments/files/19060156/Bioinformatics_Pipelines.pdf)

