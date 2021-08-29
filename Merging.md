## Overview
Merging the gene quantification result of samples. The row represents genes, the column represents samples.
## Prerequisites
Java 8 <br>
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html<br>

## Usage
From command line,
* java -Xmx100g -jar SiPAS-tools.jar -a Merging -f ./Merging_parameter.txt > log.txt &

The content of the parameter file is as follows.
```
@App:	Alignment
@Author: Jun Xu
@Email: junxu1048@genetics.ac.cn
#Plate
./1
./2
./3
./4
#Exclute Samples
./E245
./E089
./E111
#OutputDirS
./countTable/
```
The file is available [here](https://github.com/PlantGeneticsLab/SiPAS-tools/tree/main/src/parameter/Merging_parameter.txt). 

## Author
Jun Xu <br>
https://github.com/Junjun-Xu <br>
<be>
Song Xu <br>
https://github.com/XscapeCn <br>
<br>
Xiaohan Yang <br>
https://github.com/Yangxiaohan0120 <br>
<br>
Fei Lu <br>
flu@genetics.ac.cn; dr.lufei@gmail.com <br>
https://github.com/Fei-Lu <br>
