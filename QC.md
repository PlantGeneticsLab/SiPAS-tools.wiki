Welcome to the SiPAS-tools wiki!

## Overview

SampleValidation app aims to identify RNA samples name. It uses IBS distance to find the most probable name.

## Prerequisites

Java 8 <br>
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html<br>
<br>
seqtk <br>
https://github.com/lh3/seqtk <br>
<br>

## Usage
From command line,

* java -Xmx100g -jar SiPAS-tools.jar -a QC -i /data2/xiaohan/SiPAS-tools/1_0/subFastqs -o /data2/xiaohan/fastqc/1_0/ -m median -r 5000 > log.txt &

** -i input directory which concludes all fastq files we need to calculate the base quality
** -o output directory which will write two new files named Quality_median_R1.txt and Quality_median_R2.txt. These two files were shown below.
```
E001 35.45
E002 35.88
E003 36.11
```
** -m decide which method to calculate quality: median, or mean.
** -r subsample as many as this parameter reads to calculate quality.

## Author
Xiaohan Yang <br>
https://github.com/Yangxiaohan0120 <br>
<br>
Jun Xu <br>
https://github.com/Junjun-Xu <br>
<br>
Song Xu <br>
https://github.com/XscapeCn <br>
<br>
Fei Lu <br>
flu@genetics.ac.cn; dr.lufei@gmail.com <br>
https://github.com/Fei-Lu <br>

