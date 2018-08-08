**MetaGWASToolKit** is a _ToolKit to perform a Meta-analysis of Genome-Wide Association Studies (GWAS)_; it can be used in conjunction with [**GWASToolKit**](https://github.com/swvanderlaan/GWASToolKit). Thus, **MetaGWASToolKit** works flawlessly in a pipeline from imputation with IMPUTE2, datamanagement with QCTOOL2+, to analysis using SNPTEST2.5+.

**MetaGWASToolKit** will (semi-)automatically perform a meta-analysis of genome-wide association studies. It will reformat, harmonise data, clean, plot, and analyze the data based on some required user-specificied configuration settings. Relevant statistics, such as HWE, minor allele count (MAC), and coded allele frequency (CAF) will also be added to the final summarized result. The QC and reporting is based on the paper by [Winkler T.W. _et al._](https://www.ncbi.nlm.nih.gov/pubmed/24762786) and [De Bakker PIW _et al._](https://www.ncbi.nlm.nih.gov/pubmed/18852200).

The main script, `metagwastoolkit.qsub.sh`, is controlled and configured through `metagwastoolkit.conf`, `metagwastoolkit.list`, and `metagwastoolkit.param`. 


> Scripts will work within the context of a server-based Linux environment (in this case a CentOS7 system on a SUN Grid Engine background) with a job submission-system, _i.e._ `qsub`. In addition, we have tested many scripts on OS X Sierra (version 10.11.[x]) too: most `R`-, `Perl`, and `Python`-scripts should work there too. 


***

