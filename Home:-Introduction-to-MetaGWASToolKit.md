**MetaGWASToolKit** is a ToolKit to perform a Meta-analysis of Genome-Wide Association Studies; it can be used in conjunction with [**GWASToolKit**](https://github.com/swvanderlaan/GWASToolKit).

This repository contains a ToolKit to perform (a) Meta-analys[i/e]s of (any number of) Genome-Wide Association Studies (GWAS) and comprises various scripts in Perl, Python, R, and BASH.

All scripts are annotated for debugging purposes - and future reference. The only scripts the user should edit are: 
- the main job submission script `metagwastoolkit.qsub.sh`, 
- `metagwastoolkit.conf`, a configuration file with some system and analytical settings, 
- `metagwastoolkit.list` which contains a list of all the GWAS datasets, and
- `metagwastoolkit.param` which contains a a list GWAS datasets names, location, lambda, sample size and beta-correction factor.

Scripts will work within the context of a server-based Linux environment (in this case a CentOS7 system on a SUN Grid Engine background) with a job submission-system, _i.e._ `qsub`. In addition, we have tested many scripts on OS X Sierra (version 10.11.[x]) too: most `R`-, `Perl`, and `Python`-scripts should work there too. 