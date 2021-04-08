Here is a list of resources that I've found useful or relevant for genome assembly tools and plant genetics:

This has a good collection of many free and open source softwares related to genome assembly:
[https://bioinformaticshome.com/tools/wga/wga.html](https://bioinformaticshome.com/tools/wga/wga.html)

Some links from the above website that give information on assemblers I've found interesting or have implemented:

Both short and long read:
- [GAML](https://bioinformaticshome.com/tools/wga/descriptions/GAML.html)
- [Canu](https://bioinformaticshome.com/tools/wga/descriptions/CANU.html), which is a newer version of the Celera assembler
- [Flye](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md#examples)

Short-read (Illumina, 454, IonTorrent, etc.):
- [wtdbg2](https://github.com/ruanjue/wtdbg2)
- [MaSuRCA](https://github.com/alekseyzimin/masurca)
- [SHARCGS](http://sharcgs.molgen.mpg.de/)
- [SSAKE](https://www.bcgsc.ca/resources/software/ssake/)
- [ABySS](https://bioinformaticshome.com/tools/wga/descriptions/ABySS.html)
- [EULER](http://web.archive.org/web/20110706023620/http://nbcr.sdsc.edu:80/euler/euler2_dl/)

Long-read (PacBio, Oxford Nanopore):
- [Falcon](https://pb-falcon.readthedocs.io/en/latest/about.html)
- [Miniasm](https://github.com/lh3/miniasm) which is usually paired with Minimap and Racon (below)

Sequence Alignment:
- [Minimap](https://github.com/lh3/minimap2) (requires a reference genome)

Consensus Sequence:
- [Racon](https://github.com/isovic/racon)

Assembly QC:
- [BUSCO Git](https://gitlab.com/ezlab/busco) and [BUSCO docs](https://busco.ezlab.org/)
- [QUAST](http://quast.sourceforge.net/quast.html)
