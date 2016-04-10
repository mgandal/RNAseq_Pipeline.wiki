### Software Used
* [STAR](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf)
* [Samtools](http://www.htslib.org/doc/samtools.html)
* [HTSeq-Count](http://www-huber.embl.de/HTSeq/)
 *  [Anaconda python](https://www.continuum.io/downloads)

### Workflow
1. Download .FASTQ files
2. Align to reference genome with STAR
3. Merge runs, index .BAM
4. Quantify reads with HTSeq-Count