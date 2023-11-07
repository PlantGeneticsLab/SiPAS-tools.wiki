## Overview
Distinguishing the samples through barcodes at the front of the sequences.

## Prerequisites
Java 8 <br>
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html<br>

## Usage
From command line,
* java -Xmx100g -jar SiPAS-tools.jar -a Paring -i ./inputFileDirS/*_R1.fq.gz -o ./ -s ./SampleInformation.txt -l 1_0 > log.txt &

-i Input file path, this fastq contains the barcode. 

-o Output file path.

-s Parameter file.

-l The name of the library.


The content of the parameter file is as follows.
```
sample_ID	taxon_ID	stage	tissue	barcode
1_0_A01	E315	S1	coleoptile	TGAACACG
1_0_A02	E326	S1	coleoptile	CGTTGTCA
1_0_A03	E207	S1	coleoptile	TTCGACTG
1_0_A04	E071	S1	coleoptile	CTTAGTTG
1_0_A05	E340	S1	coleoptile	CGTGCTGA
1_0_A06	E274	S1	coleoptile	CGCGTTAT
1_0_A07	E247	S1	coleoptile	CGTTTCAT
1_0_A08	E296	S1	coleoptile	GCATAGTC

```

## Author
Jun Xu <br>
https://github.com/Junjun-Xu <br>
<br>
Xiaohan Yang <br>
https://github.com/Yangxiaohan0120 <br>
<br>
Song Xu <br>
https://github.com/XscapeCn <br>
<br>
Fei Lu <br>
flu@genetics.ac.cn; dr.lufei@gmail.com <br>
https://github.com/Fei-Lu <br>
