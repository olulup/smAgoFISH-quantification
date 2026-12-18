# smAgoFISH: Argonaute-mediated, formamide-free in situ labeling of single mRNA molecules in fixed cells

Hongfang Lu, Lirong Zheng, Xintao Yao, Banghao Wu, Liang Hong, Heng Xu

## Introduction

This MATLAB package analyzes confocal image stacks of *Drosophila* embryos labeled with smFISH (smFISH / smHCR FISH / smAgoFISH) and immunofluorescence (IF), based on previous work [1, 2]. The pipeline performs nuclear segmentation, single-molecule FISH analysis, and nuclear protein quantification.

In this study, we extended the pipeline with multi-round image alignment across experimental rounds; quantification after matching follows the previously published methods [1, 2].

## Requirements

- MATLAB 2023a (with the Image Analysis, Curve Fitting, Optimization, and Parallel Processing toolboxes)
- VS Code 1.147
- 64-bit multi-core system with at least 30 GB of RAM (highly recommended for smooth execution)

## Multi-round image alignment

To establish a one-to-one nuclear correspondence across different rounds of smAgoFISH for the same embryo, run the following scripts:

1. To run automatic alignment, execute:

   ```matlab
   em_align_core(target_path, source_path, target_sample, source_sample);
This step may take a few minutes depending on your computer's speed.

To manually refine the alignment result, run the MATLAB GUI:

matlab
manual_adjust_fixed(source_path, target_sample, source_sample);
For nucleus matching, run the MATLAB GUI:

matlab
em_nuclei_match(source_path, target_sample, source_sample);
Note: The multi-round scripts above are our extension; all other steps follow the original pipeline [1, 2].

References
Xu H, Sepúlveda LA, Figard L, Sokac AM, Golding I. Combining protein and mRNA quantification to decipher transcriptional regulation. Nat Methods. 2015;12(8):739-42. doi: 10.1038/nmeth.3446.

Wang J, Zhang S, Lu H, Xu H. Differential regulation of alternative promoters emerges from unified kinetics of enhancer-promoter interaction. Nat Commun. 2022;13(1):2714. doi: 10.1038/s41467-022-30315-6.
