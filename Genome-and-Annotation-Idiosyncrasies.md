1. We are using the annotation file kfish2rae5g.main.pub.gff for many of our on-going analyses. 
2. It has some issues. 
3. Split=1, 2 etc, means that a gene model assembled from RNA-seq data does not map cleanly to the reference genome assembly and has been split into multiple GFF entries. These entries may be on different reference genome scaffolds, or they may be in different locations on the same scaffold. Split entries refer to the same transcript. 
4. Some entries in the GFF have negative spans. E.g. Scaffold0 100 90. This throws an error in most any program that can read GFF. There aren't many of these entries, so we just throw them out. 
5. There are some scaffold names in the GFF file (e.g. NOPATH and scaffold_1167) that do not occur in the reference genome assembly. For any application of the GFF to the reference genome these are useless and may result in errors (e.g. when using BEDTOOLs). 
