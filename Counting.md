## Overview
Gene quantification of each samples.
## Prerequisites
Java 8 <br>
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html<br>
HTSeq <br>
https://htseq.readthedocs.io/en/release_0.11.1/count.html<br>


## Usage
From the command line,
* java -Xmx100g -jar SiPAS-tools.jar -a Counting -i ./inputFileDirS/ -anno *.gtf -t 5 > log.txt &

-i is the input directory, which will search for the contents of the sams folder under the folder. -o is the output directory, the result will be generated in the geneCount folder of this path.

## Author
Jun Xu <br>
https://github.com/Junjun-Xu <br>
<br>
Song Xu <br>
https://github.com/XscapeCn <br>
<br>
Xiaohan Yang <br>
https://github.com/Yangxiaohan0120 <br>
<br>
Fei Lu <br>
flu@genetics.ac.cn; dr.lufei@gmail.com <br>
https://github.com/Fei-Lu <br>
