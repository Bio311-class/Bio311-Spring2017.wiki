## Focal paper(s)

Huebert DJ, Kuan PF, Keleş S, Gasch AP. Dynamic changes in nucleosome occupancy are not predictive of gene expression dynamics but are linked to transcription and chromatin regulators. Mol Cell Biol 2012 May;32(9):1645-53. PMID: 22354995

## Gene expression data

[huebert-2012-expression.csv](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/data/huebert-2012-expression.csv)

## TF binding data

[hubert-2012-TFbinding-annotated.csv](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/data/huebert-2012-TFbinding-annotated.csv) 
- I generated this annotated file by feeding the raw data file below, which contains peak coordinate info, into an online tool called [Pavis](https://manticore.niehs.nih.gov/pavis2/annotate).  
- Pavis parameters: `Yeast R64 genome build, 500bp upstream, 10 bp downstream, Do not use conservation`

[huebert-2012-TFbinding-raw.csv](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/data/huebert-2012-TFbinding-raw.csv) -- ChIP-chip coordinate data from Huebert et al.  I will post associated gene call info shortly (by evening of 23 Mar)


##  Additional resources

Harbison CT, Gordon DB, Lee TI, Rinaldi NJ, Macisaac KD, Danford TW, Hannett
NM, Tagne JB, Reynolds DB, Yoo J, Jennings EG, Zeitlinger J, Pokholok DK, Kellis 
M, Rolfe PA, Takusagawa KT, Lander ES, Gifford DK, Fraenkel E, Young RA.
Transcriptional regulatory code of a eukaryotic genome. Nature. 2004 Sep
2;431(7004):99-104. PubMed PMID: 15343339; PubMed Central PMCID: PMC3006441.

- [harbison-2004-TFbinding-YPD.txt](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/data/harbison-2004-TFbinding-YPD.txt)
- [harbison-2004-TFbinding-other.txt](https://github.com/Bio311-class/Bio311-Spring2017/raw/master/data/harbison-2004-TFbinding-other.txt)

The Harbison data is given in terms of p-values, corresponding to probability of observing the binding interaction under the null model Harbison et al. describe. Remember, small p-values correspond to strong evidence for binding.