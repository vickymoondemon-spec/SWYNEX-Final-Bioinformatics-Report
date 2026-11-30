# SWYNEX-Final-Bioinformatics-Report
Final Bioinformatics Research Report on E. coli K-12 MG1655
# SWYNEX Internship – Final Bioinformatics Report

## Project Title
**Genome Analysis and Visualization of *Escherichia coli* K-12 MG1655**

## Internship Details
- **Organization:** SWYNEX Technologies
- **Domain:** Bioinformatics
- **Project:** Genome Data Analysis
- **Final Task:** Task 4 – Final Bioinformatics Report

## Project Overview
This project focuses on the basic bioinformatics analysis of the complete genome of *Escherichia coli* K-12 MG1655. The genome dataset was obtained from the National Center for Biotechnology Information (NCBI).

Python was used to process the FASTA sequence, perform basic sequence analysis, calculate nucleotide composition, and generate scientific visualizations.

## Objectives
- Select a biological genome dataset from NCBI.
- Download and process genomic FASTA data.
- Perform basic data cleaning and sequence analysis.
- Calculate genome length and nucleotide composition.
- Determine GC and AT content.
- Visualize the results using graphs.
- Interpret the findings scientifically and identify limitations.

## Dataset Information

| Parameter | Details |
|---|---|
| Organism | *Escherichia coli* K-12 MG1655 |
| Assembly Accession | GCF_000005845.2 |
| Chromosome Accession | NC_000913.3 |
| Genome Length | 4,641,652 bp |
| Data Format | FASTA |
| Data Source | NCBI |

## Tools and Technologies
- **Python** – Sequence processing and calculations
- **Google Colab** – Coding environment
- **Pandas** – Data handling
- **Matplotlib** – Data visualization
- **NCBI** – Biological sequence database
- **GitHub** – Project documentation and submission

## Tasks Completed

### Task 1 – Biological Dataset Selection
- Selected *Escherichia coli* K-12 MG1655 as the study organism.
- Identified the complete genome dataset from NCBI.
- Collected the relevant accession information.

### Task 2 – Data Cleaning and Basic Analysis
- Downloaded and processed the genomic FASTA file.
- Extracted and cleaned the DNA sequence using Python.
- Calculated genome length and nucleotide counts.
- Determined GC and AT content.
- Performed basic sequence character checks.

### Task 3 – Visualization and Interpretation
- Created a nucleotide composition chart.
- Generated a GC versus AT content chart.
- Visualized individual nucleotide percentages.
- Interpreted the graphs scientifically.
- Explained the limitations of the visualizations.

### Task 4 – Final Bioinformatics Report
- Organized the project methodology and results.
- Documented scientific interpretations.
- Summarized the limitations and conclusions.
- Prepared the final project report.

## Results

### Genome Statistics

| Parameter | Result |
|---|---:|
| Genome Length | 4,641,652 bp |
| Adenine (A) | 1,142,742 |
| Thymine (T) | 1,141,382 |
| Guanine (G) | 1,177,437 |
| Cytosine (C) | 1,180,091 |
| GC Content | 50.79% |
| AT Content | 49.21% |

### Sequence Quality Checks
- Valid DNA bases: 4,641,652
- Ambiguous N bases: 0
- Unexpected characters: 0
- Sequence status: CLEAN according to the basic character checks performed.

**Note:** These checks confirm that the extracted sequence passed the basic character validation. They do not prove the absence of sequencing errors or mutations.

## Visualizations
The following graphs were generated during Task 3:

1. `nucleotide_composition_task3.png`
2. `GC_vs_AT_content.png`
3. `nucleotide_percentage.png`

These visualizations represent the overall nucleotide composition of the selected genome.

## Scientific Interpretation
The genome has a GC content of 50.79% and an AT content of 49.21%. GC content is slightly higher than AT content.

The individual nucleotide percentages are relatively similar, with guanine and cytosine contributing slightly higher percentages than adenine and thymine.

These findings describe the overall nucleotide composition of the genome. They do not independently establish gene expression, gene function, antibiotic resistance, or pathogenicity.

## Limitations
- The analysis focused mainly on overall nucleotide composition.
- Gene identification and functional annotation were not performed.
- No gene expression analysis was conducted.
- Antibiotic resistance and pathogenicity were not experimentally or computationally investigated.
- Basic character validation does not confirm complete sequence accuracy.

## Conclusion
This project provided practical experience in basic bioinformatics analysis using a bacterial genome dataset. The genome of *Escherichia coli* K-12 MG1655 was processed using Python, and its nucleotide composition, GC content, and AT content were calculated.

Scientific visualizations were created to present and interpret the results. Overall, this internship project helped develop fundamental skills in biological data handling, sequence analysis, Python programming, data visualization, and scientific reporting.

## References
1. NCBI Genome – [Escherichia coli K-12 MG1655](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000005845.2/)
2. NCBI Nucleotide – [Chromosome NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3)
3. Blattner, F. R. et al. (1997). The complete genome sequence of *Escherichia coli* K-12. *Science*, 277(5331), 1453–1462.
4. Python Documentation – https://docs.python.org/3/
5. Matplotlib Documentation – https://matplotlib.org/stable/
6. Pandas Documentation – https://pandas.pydata.org/docs/

---

**Internship Organization:** SWYNEX Technologies  
**Domain:** Bioinformatics  
**Project:** Genome Analysis and Visualization of *Escherichia coli* K-12 MG1655
