# Artemisinin Research Knowledge Base

A bilingual literature and dataset index for artemisinin biosynthesis, glandular trichome biology, and their regulation in *Artemisia annua*. Start with the [Chinese index](index.md); use the chapter links below to locate evidence and the original sources.

> 本仓库为中文知识库的英文总览。中文入口见 [index.md](index.md)。带 `[to-check]` 的条目请在正式引用前回查原始来源。

[Quick start](#quick-start) · [Research topics](#research-topics) · [Repository structure](#repository-structure) · [Key references](#key-references) · [Feedback and contributing](#feedback-and-contributing) · [Source material and rights](#source-material-and-rights)

## The repository

The repository organizes reference chapters, accession lists, and a machine-readable literature index. Chapter summaries are bilingual. Treat the material as a starting point for finding evidence, not a substitute for checking the original paper or database record.

## Quick start

1. Open the [Chinese index](index.md) for the topic map and chapter links.
2. Use the [literature index](07_%E6%96%87%E7%8C%AE%E7%B4%A2%E5%BC%95.md) for DOI/PMID lookups, or [literature_index.json](literature_index.json) for programmatic lookup.
3. See the [gene and sequence databases](08_%E5%9F%BA%E5%9B%A0%E4%B8%8E%E5%BA%8F%E5%88%97%E6%95%B0%E6%8D%AE%E5%BA%93.md) and [omics datasets](09_%E7%BB%84%E5%AD%A6%E6%95%B0%E6%8D%AE%E5%BA%93%E4%B8%8E%E6%95%B0%E6%8D%AE%E9%9B%86.md) for database accessions.

## Research topics

- **Biosynthetic pathway & key enzymes** (ADS → CYP71AV1 → DBR2 → ALDH1; terminal non-enzymatic step)
- **Precursors** (MVA/MEP → FPP → amorpha-4,11-diene → artemisinic acid/aldehyde → DHAA → artemisinin; SQS competition)
- **Transcription factors** (WRKY/AaGSW1, AP2-ERF/AaORA/AaERF1-2, bHLH/AaMYC2/AabHLH1, bZIP/AabZIP1, MYB/AaMIXTA1, HD-ZIP/AaHD1, TCP/AaTCP15, BBX/AaBBX21–AaHY5, NAC, negative TLR1/2)
- **Hormone regulation** (JA/MeJA, ABA, GA, SA, ethylene, light; miRNA modules)
- **Methodology** (feeding/isotope studies, metabolic engineering, yeast semi-synthesis, omics, single-cell/LMPC, CRISPR, bioreactors)
- **Genome & omics databases** (accessions, how to download)
- **Fudan–SJTU–Nottingham Plant Biotechnology R&D Center (Prof. Kexuan Tang)** (institutional background)

## Repository structure

| File | Content |
|------|---------|
| [`index.md`](index.md) | Chinese index + how-to + core takeaway (bilingual) |
| [`01_合成通路与关键酶.md`](01_%E5%90%88%E6%88%90%E9%80%9A%E8%B7%AF%E4%B8%8E%E5%85%B3%E9%94%AE%E9%85%B6.md) | Pathway & enzymes |
| [`02_前体物质.md`](02_%E5%89%8D%E4%BD%93%E7%89%A9%E8%B4%A8.md) | Precursors |
| [`03_转录因子.md`](03_%E8%BD%AC%E5%BD%95%E5%9B%A0%E5%AD%90.md) | Transcription factors |
| [`04_激素调控.md`](04_%E6%BF%80%E7%B4%A0%E8%B0%83%E6%8E%A7.md) | Hormone regulation |
| [`05_研究方法论.md`](05_%E7%A0%94%E7%A9%B6%E6%96%B9%E6%B3%95%E8%AE%BA.md) | Methodology |
| [`06_机构_复旦交大诺丁汉植物生物技术中心.md`](06_%E6%9C%BA%E6%9E%84_%E5%A4%8D%E6%97%A6%E4%BA%A4%E5%A4%A7%E8%AF%BA%E4%B8%81%E6%B1%89%E6%A4%8D%E7%89%A9%E7%94%9F%E7%89%A9%E6%8A%80%E6%9C%AF%E4%B8%AD%E5%BF%83.md) | Institution (Tang Kexuan lab) |
| [`07_文献索引.md`](07_%E6%96%87%E7%8C%AE%E7%B4%A2%E5%BC%95.md) | Categorized reference list (DOI/PMID, [verified]/[to-check]) |
| [`08_基因与序列数据库.md`](08_%E5%9F%BA%E5%9B%A0%E4%B8%8E%E5%BA%8F%E5%88%97%E6%95%B0%E6%8D%AE%E5%BA%93.md) | Gene & sequence database portals + accessions |
| [`09_组学数据库与数据集.md`](09_%E7%BB%84%E5%AD%A6%E6%95%B0%E6%8D%AE%E5%BA%93%E4%B8%8E%E6%95%B0%E6%8D%AE%E9%9B%86.md) | Omics datasets (BioProject/SRA/CNGBdb) |
| [`10_关键基因速查表.md`](10_%E5%85%B3%E9%94%AE%E5%9F%BA%E5%9B%A0%E9%80%9F%E6%9F%A5%E8%A1%A8.md) | One-page bilingual gene quick-reference |
| [`literature_index.json`](literature_index.json) | Machine-readable index of the references |

## Core pathway

`FPP →(ADS) amorpha-4,11-diene →(CYP71AV1+CPR) artemisinic alcohol/aldehyde/acid →(DBR2+ALDH1) DHAA →[non-enzymatic, light-dependent] artemisinin`.

**DHAA is the direct precursor** (isotope-feeding proven). The terminal DHAA→artemisinin step is **non-enzymatic** (singlet-oxygen ene reaction / Hock cleavage; Czechowski *et al.*, PNAS 2016, 10.1073/pnas.1611567113). Upstream precursors come from both cytosolic **MVA** and plastidial **MEP**; expression is gated by a multi-tier **TF network** responsive to JA/ABA/GA/SA/ethylene/light.

## Key references

- Bouwmeester HJ *et al.* (1999) ADS. *Phytochemistry* 52:843–854. [10.1016/S0031-9422(99)00206-X](https://doi.org/10.1016/S0031-9422(99)00206-X)
- Teoh KH *et al.* (2006) CYP71AV1. *FEBS Lett* 580:1411–1416. [10.1016/j.febslet.2006.01.065](https://doi.org/10.1016/j.febslet.2006.01.065) (PMID 16458889)
- Zhang Y *et al.* (2008) DBR2. *J Biol Chem* 283:21501–21508. [10.1074/jbc.M803090200](https://doi.org/10.1074/jbc.M803090200) (PMID 18495659)
- Ro DK *et al.* (2006) Yeast artemisinic acid. *Nat Biotechnol* 24:155–161. [10.1038/nbt1187](https://doi.org/10.1038/nbt1187)
- Paddon CJ *et al.* (2013) Semi-synthetic artemisinin. *Nature* 496:528–532. [10.1038/nature12051](https://doi.org/10.1038/nature12051) (PMID 23575629)
- Czechowski T *et al.* (2016) Non-enzymatic terminal step. *PNAS* 113:15150–15155. [10.1073/pnas.1611567113](https://doi.org/10.1073/pnas.1611567113)
- Shen Q *et al.* (2018) *A. annua* genome. *Mol Plant* 11:776–788. [10.1016/j.molp.2018.03.015](https://doi.org/10.1016/j.molp.2018.03.015) (PMID 29703587)
- Yu ZX *et al.* (2012) AaERF1/2. *Mol Plant* 5:353–365. [10.1093/mp/ssr087](https://doi.org/10.1093/mp/ssr087) (PMID 22104293)
- Lu X *et al.* (2013) AaORA. *New Phytol* 198:1191–1202. [10.1111/nph.12207](https://doi.org/10.1111/nph.12207) (PMID 23448426)
- Shen Q *et al.* (2016) AaMYC2. *New Phytol* 210:1269–1281. [10.1111/nph.13874](https://doi.org/10.1111/nph.13874) (PMID 26864531)
- Chen M *et al.* (2017) AaGSW1. *New Phytol* 214:304–316. [10.1111/nph.14373](https://doi.org/10.1111/nph.14373) (PMID 28001315)
- Yan T *et al.* (2017) AaHD1. *New Phytol* 213:1145–1155. [10.1111/nph.14205](https://doi.org/10.1111/nph.14205) (PMID 27659595)
- Shi P *et al.* (2017) AaMIXTA1. *New Phytol*. [10.1111/nph.14789](https://doi.org/10.1111/nph.14789)
- Ma YN *et al.* (2021) AaGSW1–AaTCP15/AaORA cascade. *Plant Biotechnol J* 19:1412–1428. [10.1111/pbi.13561](https://doi.org/10.1111/pbi.13561) (PMID 33539631)
- He W *et al.* (2024) AaBBX21–AaHY5. *J Integr Plant Biol*. [10.1111/jipb.13708](https://doi.org/10.1111/jipb.13708) (PMID 38980203)
- Zhang M *et al.* (2025) Single-nucleus trichome atlas. *Nat Commun* 16:8646. [10.1038/s41467-025-63770-y](https://doi.org/10.1038/s41467-025-63770-y) (PMID 41028755; CNGBdb CNP0006977, file availability not independently verified)
- Hi-C chromatin architecture (2023). *Planta*. [10.1007/s00425-023-04223-y](https://doi.org/10.1007/s00425-023-04223-y) (SRA PRJNA991086)

## Evidence and verification

Entries tagged **[to-check]** in `07_文献索引.md` are drawn from secondary sources; verify against the original before formal citation. Gene IDs / GenBank accessions may change with annotation updates — always re-check current records at NCBI / Phytozome.

## Feedback and contributing

Use [GitHub Issues](https://github.com/Grav1ty666/artemisinin-knowledge-base/issues) to report errors or suggest improvements. For corrections, include the chapter or citation, the proposed correction, and the original DOI, PMID, or dataset accession where available.

## Source material and rights

Reference/citation compendium for research use. Primary data belong to the respective authors and publishers; please cite the original papers.
