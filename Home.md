Welcome to the uvc-delins wiki!

A docker image of UVC-delins along with UVC is provided at: https://hub.docker.com/r/genetronhealth/gcc-0-6-0-uvc-0-8-0-delins-0-1-5

UVC-delins is a deletion-insertion NGS variant caller. Calling deletion-insertion variants is extremely important in clinical settings for accurately detecting some hotspot mutations. For example, EGFR exon 19 deletion, EGFR exon 20 insertion, and ERBB2 exon 20 insertion are all extremely important for driving cancer progression. Moreover, patients harboring these oncogenic mutations can be treated with targeted cancer therapies. 

The main procedure of UVC-delins for calling delins variants from sequencing data is as follows. 

![image](https://user-images.githubusercontent.com/61487425/171593771-8bf2a489-3007-4ea8-9884-196e43fff1d9.png)

A haplotype is a physical grouping of genomic variants (or polymorphisms) that tend to be inherited together (https://www.genome.gov/genetics-glossary/haplotype). Simple small variants (SNVs and InDels) that co-occur are therefore on the same haplotype. If these co-occurring simple small variants are close to each other, then these small variants are likely to be caused by the same mutagenesis event (for example, one single high-energy photon, one single polymerase slippage followed by faulty repair, etc.). Moreover, because these simple small variants co-occur, it means that the variant consequence should be inferred from the whole haplotype instead of each simple small variant. Hence, we should merge these simple small variants into complex variants such as multiple-nucleotide variants (MNVs) and complex insertion-deletions (InDels). 

An example toy dataset to test UVC-delins is available at https://github.com/genetronhealth/MNV-test-data