### Software Used
* [STAR](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)
* [Samtools](http://www.htslib.org/doc/samtools.html)
* [HTSeq-Count](http://www-huber.embl.de/HTSeq/)
 * Install [anaconda distribution of python](https://www.continuum.io/downloads)
 * Install HTSeq-Count build from [here](https://pypi.python.org/pypi/HTSeq)
 * Install [pysam module](https://pypi.python.org/pypi/pysam/0.8.3) for python

### Workflow
1. Download .FASTQ files
2. Align to reference genome with STAR
3. Merge runs, index .BAM
4. Quantify reads with HTSeq-Count