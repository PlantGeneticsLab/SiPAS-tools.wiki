Welcome to the SiPAS-tools wiki!

## Overview

SampleValidation app aims to identify RNA samples name. It uses IBS distance to find the most probable name.

## Prerequisites

Java 8
http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html

Samtools
http://samtools.sourceforge.net/

Seqtk
https://github.com/lh3/seqtk

## Usage
From command line,

* java -Xmx100g -jar SiPAS-tools.jar -a SampleValidation -f ./SampleValidationparameter.txt > log.txt &


The content of the parameter file is as follows.
```
@Author: Xiaohan
@Email: xhanyang@genetics.ac.cn

#This hapscanner pipeline is used to test the IBS matrix and give the final possible samples

#####File parameter -- genotypeDir,bamDir,outputDir,plate
#Parameter1:	GenotypeDir
/data1/home/junxu/genotypeMaf005

#Parameter2:	BamDir
/data2/junxu/SiPAS-tools/1_0

#Parameter3:	plate
1_0

#Parameter4:	OutputDir
/data2/xiaohan/hapscanner/outputNew

#######Hapscanner parameter -- parameterDir,taxaRefBAMDir,posDir,posAlleleDir,referenceDir
#Parameter5:	parameterDir
/data2/xiaohan/hapscanner/parameter

#Parameter6:	taxaRefBAMDir
/data2/xiaohan/hapscanner/taxaRefBAM

#Parameter7:	posDir
/data2/xiaohan/hapscanner/poseQTL

#Parameter8:	posAlleleDir
/data2/xiaohan/hapscanner/posAlleleeQTL

#Parameter9:	referenceDir
/data2/xiaohan/hapscanner/ref

######utils
#Parameter10:	samtools
/data1/home/xiaohan/miniconda3/bin/samtools

#Parameter11:   seqtk
/data1/home/xiaohan/miniconda3/bin/seqtk

#Parameter12:	thread
12

#Parameter13:	chrNumber
42

########SampleValidation parameter -- 
#Parameter14:   rate
0.4

#Parameter15:   Qcdir
/data2/xiaohan/fastqc/1_0

#Parameter16:   QCmethod
median
```

The file is available here. 


## Author
Xiaohan Yang <br>
https://github.com/Yangxiaohan0120 <br>
Song Xu <br>
https://github.com/XscapeCn <br>
Jun Xu <br>
https://github.com/Junjun-Xu <br>
Fei Lu <br>
flu@genetics.ac.cn; dr.lufei@gmail.com <br>
https://github.com/Fei-Lu <br>

