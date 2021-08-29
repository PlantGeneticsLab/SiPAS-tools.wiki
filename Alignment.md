## Overview
Using STAR to get the bam file of each sample. Meanwhile, in order to facilitate the subsequent analysis, we sort the bam with samtools.
## Prerequisites
Java 8 <br>
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html<br>
<br>
Samtools <br>
http://samtools.sourceforge.net/ <br>
<br>
## Usage
From command line,

* java -Xmx100g -jar SiPAS-tools.jar -a Alignment -f ./parameter.txt  > log.txt &
