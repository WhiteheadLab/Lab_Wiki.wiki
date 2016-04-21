#annotation
1. We are using the annotation file kfish2rae5g.main.pub.gff for many of our on-going analyses. 
2. It has some issues. 
3. Split=1, 2 etc, means that a gene model assembled from RNA-seq data does not map cleanly to the reference genome assembly and has been split into multiple GFF entries. These entries may be on different reference genome scaffolds, or they may be in different locations on the same scaffold. Split entries refer to the same transcript. 
4. Some entries in the GFF have negative spans. E.g. Scaffold0 100 90. This throws an error in most any program that can read GFF. There aren't many of these entries, so we just throw them out. 
5. There are some scaffold names in the GFF file (e.g. NOPATH and scaffold_1167) that do not occur in the reference genome assembly. For any application of the GFF to the reference genome these are useless and may result in errors (e.g. when using BEDTOOLs). 
6. Transcript IDs, e.g. Funhe2EKm037517t1: Funhe2EKm is the assembly set. 037517 is an arbitrary ID number, but they tend to be in order, so 037517 is generally very close to 037518 in the assembly (though not always). t1 means this is the primary transcript for this gene. "Primary" does not mean that it is correct, complete, or even the most commonly expressed. It just means "primary". 

#genome
1. Noah has been using killifish20130322asm.fa for most analyses. This is not exactly the same as the NCBI genome. 
2. In this fasta file scaffolds are **not** sorted by size. 