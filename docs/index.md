---
layout: default
permalink: /
---

# Medaka Omics Reference

The main research group running the [Squalomix consortium](https://squalomix.github.io/) also participates in the Medaka section of [NBRP (National BioResource Project)](https://nbrp.jp/en/) administered by [MEXT, Japan](https://www.mext.go.jp/en/). This page catalogues existing data provision sites about medaka and serves as their comprehensive gateway.

Scheduled maintenance of the web server [MedakaBase](https://medakabase.nbrp.jp/) is announced on X ([@NbrpMedakaOmix](https://twitter.com/nbrpmedakaomix)) and in [Medaka Omics News](https://www.treethinkers.info/blog/tags/medakabase).

## Resources by NBRP Medaka Team

- [MedakaBase](https://medakabase.nbrp.jp/) — web server for medaka fish biology by NBRP ([user manual](https://medakabase.nbrp.jp/static/MedakaBase_manual_En.html))
- [Central page of NBRP Medaka](https://shigen.nig.ac.jp/medaka/) — strains, resources and project information
- [figshare](https://figshare.com/projects/NBRP-Medaka/176391) — file repository of the NBRP Medaka project
- [Genome, RNA-seq, and ChIP-seq tracks for Hd-rR, HSOK, HNI strains](https://doi.org/10.6084/m9.figshare.31971045) — bulk download at figshare
- [Medaka Omics News](https://www.treethinkers.info/blog/tags/medakabase) — back numbers on the Kuraku Lab blog (in Japanese)

### Contact

Write to nbrp.medaka.info [at] gmail.com if you have any questions.
See announcements etc. from the NBRP Medaka Informatics Team on [X (Twitter)](https://twitter.com/nbrpmedakaomix).

<hr class="accent-sep">

# Medaka

## Public database and data provision sites

- Hd-rR T2T assembly in [NCBI Genome Data Viewer](https://www.ncbi.nlm.nih.gov/gdv/browser/genome/?id=GCF_053564925.1) ([details](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_053564925.1/))
- [JBrowse 2 Genomes](https://genomes.jbrowse.org/taxonomy/8090/) — 2017 & 2025 (T2T) assemblies
- [Medaka Omics Data Portal at Tu Lab](http://tulab.genetics.ac.cn/medaka_omics/)

Auxiliary information for the previous Hd-rR genome assembly (ASM223467v1, GCF_002234675.1):

- [Genome assembly of medaka Hd-rR including the unanchored contigs at NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_004347445.1/)
- Unanchored contigs: [viewer.shigen.info](http://viewer.shigen.info/medaka/download.php)
- [Genome browser of medaka Hd-rR at legacy Ensembl](https://asia.ensembl.org/Oryzias_latipes/Info/Index)

## *Oryzias* assemblies at NCBI

New assemblies appear frequently, so this page does not tabulate all species/strains; see [all *Oryzias* genome assemblies available at NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/?taxon=8089) for the current list.

### Chromosome-level assemblies of the three laboratory strains

The current (3.1) assemblies of the three strains are reported in [Suzuki et al. (2026)](https://doi.org/10.1101/gr.281813.125).

<table>
<thead><tr><th>Species/strain</th><th>Previous assembly (technology)</th><th>Current assembly (technology)</th></tr></thead>
<tbody>
<tr><td><i>O. latipes</i> (Hd-rR)</td><td>ASM223467v1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_002234675.1/">GCF_002234675.1</a>; PacBio CLR + Illumina + Sanger + Hi-C)</td><td>Olatipes_Hd-rR_3.1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_053564925.1/">GCF_053564925.1</a>; T2T; PacBio HiFi + ONT UL)</td></tr>
<tr><td><i>O. sakaizumii</i> (HNI)</td><td>ASM223471v1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_002234715.1/">GCA_002234715.1</a>; PacBio CLR + Illumina)</td><td>Olatipes_HNI_3.1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_053564795.1/">GCA_053564795.1</a>; PacBio HiFi + ONT UL)</td></tr>
<tr><td><i>O. latipes</i> (HSOK)</td><td>ASM223469v1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_002234695.1/">GCA_002234695.1</a>; PacBio CLR + Illumina)</td><td>Olatipes_HSOK_3.1<br>(<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_052928565.1/">GCA_052928565.1</a>; PacBio HiFi + ONT UL)</td></tr>
</tbody>
</table>
<a id="caution-hni-is-oryzias-sakaizumii"></a>
<p class="table-note" markdown="1">Note: HNI is *Oryzias sakaizumii*, not *O. latipes*, but many NCBI assembly and SRA records derived from HNI are still labelled *O. latipes*. Searching by species name therefore mixes HNI data into *latipes* results, while a *sakaizumii* search misses it. Search by strain name (HNI) as well as by species name.</p>
<p class="table-note" markdown="1">Note: In the Hd-rR T2T assembly at NCBI (GCF_053564925.1), chromosome 1 is the X chromosome, and only the Y-specific region is placed separately, as three unlocalized scaffolds assigned to chromosome 1 (chr1_Y, chr1_Y_2 and chr1_Y_3 in the Suzuki et al. gene model file). Including both X and Y at full length would cause misleading multi-mapping of reads between the largely identical chromosomes, so the shared region is represented once, on chromosome 1.</p>

The Hd-rR lineage runs from the 2007 genome (ASM31367v1) through ASM223467v1 to the T2T assembly; sequencing technology (Sanger shotgun / Illumina / HiFi + Hi-C) differs by generation.

## Gene models

Several gene model sets are available on the Hd-rR T2T assembly (Olatipes_Hd-rR_3.1). They differ substantially in how many genes carry a LOC identifier, in transcripts per gene, and in UTR coverage, so the choice of set matters for RNA-seq quantification and primer design.

| Gene model set | Source | Total genes (protein-coding) | Protein-coding genes with a LOC identifier | Transcripts with 5′UTR | Transcripts with 3′UTR | Median 5′UTR length | Median 3′UTR length |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Suzuki et al. (2026)](https://doi.org/10.1101/gr.281813.125) | Liftoff + BRAKER3 + Helixer by NBRP Medaka Informatics Team | 36,040 (36,040) | 32.9% | 78.6% | 78.6% | 221 nt | 692 nt |
| [NBRP26Nov](https://doi.org/10.6084/m9.figshare.35159998) | NBRP Medaka Informatics Team | 40,785 (23,909) | 24.8% | 97.9% | 98.9% | 225 nt | 920 nt |
| [NCBI RS_2026_01](https://www.ncbi.nlm.nih.gov/refseq/annotation_euk/Oryzias_latipes/GCF_053564925.1-RS_2026_01/) | [NCBI RefSeq annotation](https://www.ncbi.nlm.nih.gov/refseq/annotation_euk/Oryzias_latipes/GCF_053564925.1-RS_2026_01/) | 40,468 (23,581) | 35.7% | 98.3% | 99.1% | 225 nt | 855 nt |
| [Ensembl Release 2026-07](https://www.ensembl.org/genome/GCA_053564925.1) | Ensembl | 32,664 (22,439) | n/a | 74.5% | 83.6% | 199 nt | 956 nt |

Statistics measured in December 2026 from the distributed GFF3 files. UTR presence and length are computed per protein-coding transcript from the exonic sequence outside the CDS (spliced length); medians are over transcripts that have the UTR. For Suzuki et al. (2026), the denominator includes 13,662 unnamed newly predicted genes; among named genes the LOC share is 52.9%. NBRP Original contains protein-coding genes only; Ensembl total includes ncRNA genes and pseudogenes but no tRNA/rRNA gene annotation.

A 3′UTR-extended version of the NCBI gene models (v5n, for scRNA-seq analysis) is available at [figshare](https://doi.org/10.6084/m9.figshare.32962850).

<div class="caution-box" markdown="1">

**Caution — Ensembl IDs inside MedakaBase carry a suffix** (e.g. `_HdrR31`). An Ensembl ID without the suffix may return no result in MedakaBase keyword search for the 3.1 genomes; see the [MedakaBase user manual](https://medakabase.nbrp.jp/static/MedakaBase_manual_En.html).

</div>

## Background

The workflow used to extend 3′ ends of transcripts for the UTR-extended gene models in MedakaBase is described at [Squalomix/utr-modeling](https://github.com/Squalomix/utr-modeling), and MedakaBase itself in: MedakaBase as a unified genomic resource platform for medaka fish biology. *DNA Research* 32(6): dsaf030 (2025). DOI: [10.1093/dnares/dsaf030](https://doi.org/10.1093/dnares/dsaf030).

If you use these resources, please cite the original papers linked from each entry (e.g. Suzuki et al. (2026) for the current medaka assemblies and gene models) and MedakaBase (DNA Research 32(6): dsaf030, 2025).

*Last updated: December 26, 2026*

<hr class="accent-sep">
