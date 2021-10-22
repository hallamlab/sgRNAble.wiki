# Welcome to the sgRNAble wiki

__sgRNAble__ is a CRISPR-Cas9 single guide RNA (sgRNA) design tool, for high-thoughput sgRNA design in non-model prokaryotic strains or user-defined host genomes.

## Basic Usage

```
 sgrnable [-h] -t TARGET_SEQUENCE -g GENOME_SEQUENCE
          [GENOME_SEQUENCE ...] [-a AZIMUTH_CUTOFF]
          [-c COPY_NUMBER [COPY_NUMBER ...]] [-p PURPOSE]
          [-o OUTPUT_DIR] [-th NUM_THREADS] [-m MAX_MEMORY] [-v]
```

## Documentation

All associated documentation for the current release is accessible in the links below or in the toolbar to the right of the screen.

* **Introduction to sgRNAble**
    * [About sgRNAble](https://github.com/hallamlab/leADS/wiki/1.-Introduction#about) - What is sgRNAble?
    * [Citation](https://github.com/hallamlab/leADS/wiki/1.-Introduction#citing) - How should I cite sgRNAble?
    * [Contact](https://github.com/hallamlab/leADS/wiki/1.-Introduction#contact-information) - Who should I contact in case of issues?


* **Installation**
    * [Installing sgRNAble](https://github.com/hallamlab/leADS/wiki/2.-Installing-leADS) - How do I install sgRNAble and dependencies?
    * [Downloading required files](https://github.com/hallamlab/leADS/wiki/3.-Download-files) - What files are required to run sgRNAble?
    * [Computational requirements](https://github.com/hallamlab/leADS/wiki/3.-Download-files) - Is my system capable of running sgRNAble?


* **Quick start**
    * [Tutorial on standard sgRNA design](https://github.com/hallamlab/leADS/wiki/4.-Tutorial-on-pathway-prediction) - How do I design sgRNAs targeting 1 or multiple genes in my host genome of choice?


* **Advanced usage**
    * [Genome-wide sgRNA libary design](https://github.com/hallamlab/leADS/wiki/6.-Advanced-usage#preprocessing) - How can I design a genome-wide sgRNA library?
    * [Designing sgRNAs for library of host genomes](https://github.com/hallamlab/leADS/wiki/6.-Advanced-usage#training) - How can I design sgRNA for a library of variable host genomes in high-throughput?


* **[Glossary](https://github.com/hallamlab/leADS/wiki/7.-Glossary)** - Concept Definitions.


## References

Farasat, I., & Salis, H. M. (2016). A Biophysical Model of CRISPR/Cas9 Activity for Rational Design of Genome Editing and Gene          Regulation. _PLOS Computational Biology_, 12(1), e1004724. doi:10.1371/journal.pcbi.1004724

Doench, J. G., Fusi, N., Sullender, M., Hegde, M., Vaimberg, E. W., Donovan, K. F., . . . Root, D. E. (2016). Optimized sgRNA design to maximize activity and minimize off-target effects of CRISPR-Cas9. _Nature biotechnology_, 34, 184. doi:10.1038/nbt.3437
