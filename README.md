# LD9p21 Repo

See [attie.md](./attie.md) for discussion on pseudoreplication.

## Quarto Summaries of Papers

* [Linkage Disequilibrium paper](#linkage-disequilibrium-paper)
* [Hierarchical Statistics in Isolated Cardiomyocytes](#hierarchical-statistics-in-isolated-cardiomyocytes)
* [Pseudoreplication in Physiology](#pseudoreplication-in-physiology)
* [Data Organization in Spreadsheets](#data-organization-in-spreadsheets)

[Quarto](https://quarto.org/) installed and available as `quarto` in your PATH.

```bash
quarto render quarto/[subject].qmd
```

## Linkage Disequilibrium paper

Alkhairo H, Koyama S, Iyer K et al. (2026). Linkage disequilibrium and allelic heterogeneity explain variation in coronary artery disease risk at 9p21 across populations and reduced effect in Africans. The American Journal of Human Genetics, 113(11), 1630-1645.
<https://doi.org/10.1016/j.ajhg.2026.06.007>

* [Quarto summary](./quarto/ld9p21_cross_ancestry.qmd)
* [Rendered slide deck](./quarto/ld9p21_cross_ancestry.html)
* [AI chat](./chats/finemap.md)

### Figures: Alkhairo et al. (2026)

* [Figure 1 Locus zoom plots of 9p21.3 stratified by global ancestry](https://www.cell.com/cms/10.1016/j.ajhg.2026.06.007/asset/a3895b52-978d-4dcb-bf72-c6d7089637ed/main.assets/gr1.jpg)
* [Figure 2 Locus zoom plots of 9p21.3 stratified by local ancestry in MVP](https://www.cell.com/cms/10.1016/j.ajhg.2026.06.007/asset/9061554d-7955-4ce5-972f-c4fe80dfe4a6/main.assets/gr2_lrg.jpg)
* [Figure 3 Stepwise conditional analysis at locus 9p21.3 in European and East Asian populations](https://www.cell.com/cms/10.1016/j.ajhg.2026.06.007/asset/d52b7533-bffd-47ac-bf40-1912a9574a43/main.assets/gr3.jpg)
* [Figure 4 Hamming distance across cohorts at locus 9p21.3](https://www.cell.com/cms/10.1016/j.ajhg.2026.06.007/asset/f247ced8-71e1-425a-845a-553fc619af6f/main.assets/gr4.jpg)
* [Figure 5 Comparison of phenome-wide association results across local-ancestry groups in MVP](https://www.cell.com/cms/10.1016/j.ajhg.2026.06.007/asset/b936f4e5-d613-4b72-8f43-ff0c911a5b5a/main.assets/gr5.jpg)

## Hierarchical Statistics in Isolated Cardiomyocytes

Sikkel MB, Francis DP, Howard J, Gordon F, Rowlands C, Peters NS, Lyon AR, Harding SE, MacLeod KT (2017). Hierarchical statistical techniques are necessary to draw reliable conclusions from analysis of isolated cardiomyocyte studies. Cardiovascular Research, 113(14), 1743–1752.
<https://doi.org/10.1093/cvr/cvx151>

* [Quarto summary](./quarto/hierarchy.qmd)
* [Rendered slide deck](./quarto/hierarchy.html)
* [AI chat](./chats/hierarchy.md)

### Figures: Sikkel et al. (2017)

* [Figure 1 Hierarchical structure of data attained from studies of isolated cardiomyocytes](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/de7c/5852514/ade49ab4620f/cvx151f1.jpg)
* [Figure 2 Intraclass correlation in cardiomyocyte studies](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/de7c/5852514/6ce0a5998b71/cvx151f2.jpg)
* [Figure 3 Correction for clustering produced by hierarchical tests](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/de7c/5852514/e97781b6cbc8/cvx151f3.jpg)
* [Figure 4 Clustering of time to 50% peak transient amplitude](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/de7c/5852514/aa5872a539f0/cvx151f4.jpg)
* [Figure 5 Multi-level clustering of spark logAmp](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/de7c/5852514/8bbda5b765c4/cvx151f5.jpg)

---

## Pseudoreplication in Physiology

Eisner DA (2021). Pseudoreplication in physiology: More means less. Journal of General Physiology, 153(2), e202012826.
<https://doi.org/10.1085/jgp.202012826>

* [Quarto summary](./quarto/pseudoreplication.qmd)
* [Rendered slide deck](./quarto/pseudoreplication.html)
* [AI chat](./chats/pseudoreplication.md)

### Figures: Eisner (2021)

* [Figure 1 Simulation of the effects of comparing 15 cells drawn from 3 animals](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/7594/7814346/d08a6b63a20a/JGP_202012826_Fig1.jpg)
* [Figure 2 Effects of animal and cell SD on apparent significance](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/7594/7814346/032c8e97a0c0/JGP_202012826_Fig2.jpg)
* [Figure 3 Dependence of apparent significance on SD and sample numbers](https://cdn.ncbi.nlm.nih.gov/pmc/blobs/7594/7814346/4f208818e241/JGP_202012826_Fig3.jpg)

## Data Organization in Spreadsheets

Broman and Woo (2018) provide useful guidance on organizing data in spreadsheets.
Other important aspects include:

* Metadata: information describing the origin of data including
  * experimental design
  * Data measurement process
  * Special cases or situations (temp, issues, etc.)
  * provenance of data (what steps lead to this data sheet?)
  * explanation of column names
* organizing data at scale
  * Efficient format for machine-reading
    * RDS and FST for R analysis pipelines
    * Parquet for broader audience
  * Organization above the single spreadsheet level
    * Folders and READMEs
    * Connection to code pipelines
  * Written protocols
    * for within-team alignment
    * for sharing with public
* Backups and portability
  * Access by full team
  * Access to public

Broman KW, Woo KH (2018). Data Organization in Spreadsheets. The American Statistician, 72(1), 2–10.
<https://doi.org/10.1080/00031305.2017.1375989>
