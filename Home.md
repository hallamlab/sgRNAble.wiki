# Welcome to the sgRNAble wiki

__sgRNAble__ is a CRISPR-Cas9 single guide RNA (sgRNA) design tool, for high-thoughput sgRNA design in non-model prokaryotic strains or user-defined host genomes.

## Basic Usage

```
 sgrnable -t TARGET_SEQUENCE.fasta -g GENOME_SEQUENCE.fasta
          [GENOME_SEQUENCE.fasta ...] [-a AZIMUTH_CUTOFF]
          [-c COPY_NUMBER [COPY_NUMBER ...]]
          [-o OUTPUT_DIR] [-p PURPOSE]
          [-th NUM_THREADS] [-m MAX_MEMORY] [-v]
```

## Documentation

All associated documentation for the current release is accessible in the links below or in the toolbar to the right of the screen.

* **[Introduction to sgRNAble](https://github.com/hallamlab/sgRNAble/wiki/1.-Introduction-to-sgRNAble)**
    * [About sgRNAble](https://github.com/hallamlab/sgRNAble/wiki/1.-Introduction-to-sgRNAble#about-sgrnable) - What is sgRNAble?
    * [Citation](https://github.com/hallamlab/sgRNAble/wiki/1.-Introduction-to-sgRNAble#citation) - How should I cite sgRNAble?
    * [Contact](https://github.com/hallamlab/sgRNAble/wiki/1.-Introduction-to-sgRNAble#contact) - Who should I contact in case of issues?


* **[Installation](https://github.com/hallamlab/sgRNAble/wiki/2.-Installation)**
    * [Installing sgRNAble](https://github.com/hallamlab/sgRNAble/wiki/2.-Installation#installing-sgrnable) - How do I install sgRNAble and dependencies?
    * [Downloading required files](https://github.com/hallamlab/sgRNAble/wiki/2.-Installation#downloading-required-files) - What files are required to run sgRNAble?
    * [Computational requirements](https://github.com/hallamlab/sgRNAble/wiki/2.-Installation#computational-requirements) - Is my system capable of running sgRNAble?


* __[Quick start](https://github.com/hallamlab/sgRNAble/wiki/3.-Quick-start)__
    * [Tutorial on standard sgRNA design](https://github.com/hallamlab/sgRNAble/wiki/3.-Quick-start#tutorial-on-standard-sgrna-design) - How do I design sgRNAs targeting 1 or multiple genes in my host genome of choice?


* **[Advanced usage](https://github.com/hallamlab/sgRNAble/wiki/4.-Advanced-usage)**
    * [Overview](https://github.com/hallamlab/sgRNAble/wiki/4.-Advanced-usage#overview) - Overview of advanced sgRNAble applications
    * [Genome-wide sgRNA libary design](https://github.com/hallamlab/sgRNAble/wiki/4.-Advanced-usage#genome-wide-sgrna-libary-design) - How can I design a genome-wide sgRNA library?
    * [Designing sgRNAs for library of host genomes](https://github.com/hallamlab/sgRNAble/wiki/4.-Advanced-usage#designing-sgrnas-for-library-of-host-genomes) - How can I design sgRNA for a library of variable host genomes in high-throughput?


* **[Glossary](https://github.com/hallamlab/sgRNAble/wiki/5.-Glossary)** - Concept Definitions.


## References

Farasat, I., & Salis, H. M. (2016). A Biophysical Model of CRISPR/Cas9 Activity for Rational Design of Genome Editing and Gene Regulation. _PLOS Computational Biology_, 12(1), e1004724. doi:10.1371/journal.pcbi.1004724

Doench, J. G., Fusi, N., Sullender, M., Hegde, M., Vaimberg, E. W., Donovan, K. F., . . . Root, D. E. (2016). Optimized sgRNA design to maximize activity and minimize off-target effects of CRISPR-Cas9. _Nature biotechnology_, 34, 184. doi:10.1038/nbt.3437
