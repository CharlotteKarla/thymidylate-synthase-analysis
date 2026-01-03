\# Thymidylate Synthase - Structural \& Phylogenetic Analysis



Comprehensive bioinformatics analysis of Thymidylate Synthase (TS), a key enzyme in DNA synthesis and important anticancer drug target.



\## 🎯 Project Overview



This project demonstrates:

\- \*\*Sequence analysis\*\* across multiple organisms

\- \*\*BLAST similarity searches\*\* and fragment analysis

\- \*\*Phylogenetic tree construction\*\* showing evolutionary relationships

\- \*\*Structure prediction\*\* and catalytic residue identification



\## 📊 Key Results



\- \*\*5 organisms analyzed\*\*: Human, E. coli, Rat, Mouse, Yeast

\- \*\*Identity\*\*: 99% between mammals, ~34% human-bacteria

\- \*\*Catalytic residue\*\*: Cysteine-195 confirmed in active site

\- \*\*Phylogenetic analysis\*\*: Clear separation of eukaryotes vs prokaryotes



\## 🗂️ Repository Structure

```

thymidylate-synthase-analysis/

├── README.md

├── requirements.txt

├── data/

│   ├── sequences.fasta

│   ├── blast\_results.csv

│   ├── fragment\_analysis.csv

│   └── distance\_matrix.csv

├── notebooks/

│   ├── 01\_sequence\_analysis.ipynb

│   ├── 02\_blast\_search.ipynb

│   ├── 03\_phylogenetic\_tree.ipynb

│   └── 04\_structure\_prediction.ipynb

└── figures/

&nbsp;   ├── amino\_acid\_composition.png

&nbsp;   ├── blast\_results\_comparison.png

&nbsp;   ├── human\_vs\_ecoli\_comparison.png

&nbsp;   ├── fragment\_length\_analysis.png

&nbsp;   ├── distance\_matrix.png

&nbsp;   ├── phylogenetic\_tree.png

&nbsp;   ├── secondary\_structure\_prediction.png

&nbsp;   └── catalytic\_residues.png

```



\## 🔬 Analyses Performed



\### 1. Sequence Analysis

\- Amino acid composition comparison

\- Human vs E. coli sequence differences

\- Sequence length and conservation analysis



\### 2. BLAST Search

\- Similarity searches across multiple databases

\- Fragment length impact on search reliability

\- E-value and score interpretation



\### 3. Phylogenetic Analysis

\- Distance matrix calculation

\- UPGMA tree construction

\- Evolutionary relationship visualization



\### 4. Structure Prediction

\- Secondary structure prediction

\- Catalytic residue identification (Cys-195)

\- Comparison with crystallographic data (PDB: 1TSN)



\## 🛠️ Technologies Used



\- \*\*Python 3.x\*\*

\- \*\*Biopython\*\* - Sequence analysis and phylogenetics

\- \*\*Pandas\*\* - Data manipulation

\- \*\*Matplotlib/Seaborn\*\* - Visualization

\- \*\*UniProt\*\* - Sequence data source

\- \*\*NCBI BLAST\*\* - Similarity searches



\## 📥 Installation \& Usage



\### Prerequisites

```bash

conda install python=3.9

```



\### Install dependencies

```bash

pip install -r requirements.txt

```



\### Run analyses

```bash

jupyter notebook

\# Open and run notebooks in order: 01 → 02 → 03 → 04

```



\## 📈 Sample Visualizations



The project generates 8 publication-quality figures:

\- Amino acid composition comparison

\- BLAST results across databases

\- Phylogenetic tree (UPGMA method)

\- Secondary structure predictions

\- Catalytic residue mapping



\## 🔑 Key Findings



\*\*Biological Insights:\*\*

\- Thymidylate Synthase is highly conserved among mammals (>99% identity)

\- Significant divergence between eukaryotes and prokaryotes

\- Cysteine-195 confirmed as catalytic residue in active site

\- Structure prediction agrees with known crystal structure



\*\*Technical Insights:\*\*

\- Minimum 20 amino acids required for reliable BLAST searches

\- E-value < 0.05 threshold for statistical significance

\- Distance-based phylogeny accurately reflects taxonomy



\## 📚 Data Sources



\- \*\*Sequences\*\*: UniProt (P04818, P0A884, P23921, P20042, P04806)

\- \*\*Structure\*\*: RCSB PDB (1TSN - E. coli TS crystal structure)

\- \*\*Literature\*\*: Based on Matthews et al. (1990) Science 247:810-814



\## 🎓 Background



This project was developed as part of bioinformatics coursework, demonstrating:

\- Computational biology workflow design

\- Data retrieval from biological databases

\- Phylogenetic analysis methods

\- Structure-function relationships in enzymes



\## 👤 Author



\*\*Karolina Stocka\*\*

\- Biotechnology \& Biomedical Engineering graduate

\- Specialization: Medical Informatics

\- GitHub: \[@CharlotteKarla](https://github.com/CharlotteKarla)



\## 📄 License



This project is for educational and portfolio purposes.



\## 🙏 Acknowledgments



\- UniProt for sequence data

\- RCSB PDB for structural data

\- Biopython community for excellent tools
