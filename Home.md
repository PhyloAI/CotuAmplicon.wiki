# CotuAmplicon

**A simple workflow for processing tagged Illumina amplicon reads.**

CotuAmplicon processes paired-end FASTQ reads and produces read groups, consensus-sequence candidates, and summary files that help you check the analysis.

## Use CotuAmplicon in five steps

1. [Install the software](01.-Installation)
2. [Prepare your input files](02.-Prepare-your-inputs)
3. [Run the pipeline](03.-Run-the-pipeline)
4. [Check your results](04.-Understand-the-results)
5. [Fix common problems](05.-Troubleshooting)

## What you need

- Paired-end Illumina reads (`R1` and `R2`)
- A barcode table (`barcode.csv`)
- A primer table (`primer.csv`)
- Rocky Linux 9.6, x86_64

## What you get

- FASTQ files grouped by sample and locus
- Consensus-sequence candidates in FASTA format
- Tables showing how reads were classified
- A run record containing the command, software versions, logs, and checksums

## Important to know

- CotuAmplicon is designed for tagged amplicon reads with the structure **barcode + linker + primer + target**.
- It does not perform taxonomic identification, BLAST searches, phylogenetic analysis, or biological interpretation.
- Consensus sequences are VSEARCH-based cluster candidates, not ASVs or automatically validated biological sequences. Review the summaries and quality flags before using them.
- The current workflow does not run a separate MAFFT alignment step. Consult the [scientific workflow description](https://github.com/PhyloAI/CotuAmplicon/blob/v1.0.0/docs/CotuAmplicon_Scientific_Workflow_V1.0.md) before describing the method in a publication.
- Version 1.0.0 targets Rocky Linux 9.6 (x86_64). End-to-end runtime verification on that platform was still recorded as **not verified** at the v1.0.0 release.

## Project links

- [GitHub repository](https://github.com/PhyloAI/CotuAmplicon)
- [README](https://github.com/PhyloAI/CotuAmplicon/blob/v1.0.0/README.md)
- [Scientific workflow description](https://github.com/PhyloAI/CotuAmplicon/blob/v1.0.0/docs/CotuAmplicon_Scientific_Workflow_V1.0.md)
- License: MIT
