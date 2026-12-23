🧬 Phylogenetic & Evolutionary Analysis of Viral Genomes

An end-to-end comparative genomics and phylogenetics pipeline analyzing complete Dengue Virus genomes (DENV-1 to DENV-4) alongside a Pakistani clinical isolate (KF041236).

📌 Project Overview

Understanding viral evolution and serotype clustering is essential for outbreak tracking and vaccine design. This project retrieves complete viral genomes from NCBI, performs Multiple Sequence Alignment (MSA), computes evolutionary distances, and constructs a Neighbor-Joining phylogenetic tree.

🛠️ Tech Stack

• Language: Python 3
• Bioinformatics Tools: Biopython (Entrez, SeqIO, AlignIO, Phylo), MAFFT
• Visualization: Matplotlib, Seaborn, Pandas
• Environment: Google Colab

📊 Key Findings

• Serotype Clustering: DENV2_Pakistan_Complete clusters tightly with DENV2_Ref with an evolutionary distance of 0.070 (~93% sequence identity).
• Divergence: DENV4_Ref forms the earliest diverging lineage (~0.33 evolutionary distance from other serotypes).
• Genomic Composition: GC content across the analyzed Dengue genomes ranges between 45.82% and 47.12%, with Pakistani DENV-2 (46.08%) closely matching the DENV-2 reference (45.82%).

🚀 How to Run

1. Download Viral_Phylogenetics_Analysis.ipynb from this repository.
2. Open it in Google Colab or Jupyter Notebook.
3. Run all cells sequentially to fetch sequences from NCBI, align via MAFFT, and generate the phylogenetic tree.
