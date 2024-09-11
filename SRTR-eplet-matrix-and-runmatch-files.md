### SRTR eplet matrix files

New version of the SRTR matrix files (replicates 1-10) can be found on I2C2: 

* Directory: `/project/kamoun_shared/data_shared/srtr_impute_output/`
* Filename format: `SRTR_AA_MM_9loc_eplet_matrix_*.txt.gz.`

SRTR matrix files have donor-recipient transplant pair information and AAMM categories. These have been updated to include new categories for HLA Class I and Class II eplet mismatch results. Additional categories are: 

- **Eplet mismatches** 
	- e.g. `Eplet_MM_A_9Y`, `Eplet_MM_A_35Q`
- **Eplet MM count by locus**
	- e.g. `Eplet_MM_Count_A`, `Eplet_MM_Count_C`, `Eplet_MM_Count_DRB1`
- **Total eplet MM count**
	- `Eplet_MM_Count_Total`
- **DR/DQ single molecule maximum eplet MM loads**
	- `Eplet_SingleMoleculeMM_DR_Max` 
	- `Eplet_SingleMoleculeMM_DQ_Max`
- **High/intermediate/low risk categories**
	- `Eplet_SingleMoleculeMM_Risk_High`
	- `Eplet_SingleMoleculeMM_Risk_Medium`
	- `Eplet_SingleMoleculeMM_Risk_Low`
	- `Eplet_SingleMoleculeMM_Risk_Category`

The single molecule eplet MM counts for DR and DQ were used to determine the risk categories (based on the Wiebe study, publication found [here](https://doi.org/10.1111/ajt.15177) for reference). For DR, the maximum eplet MM count from DRB1, DRB3, DRB4, and DRB5 (if present) was considered. For DQ, DQA1 and DQB1 inherited as a haplotype were considered to be a single molecule when determining DQ eplet MM maximum (the Wiebe et al. paper is unclear as to how haplotypes were assigned, but high resolution haplotype assignments are made to SRTR data using haplotype frequency based imputation; alternative possible DQ heterodimers are not analyzed in this formulation).

### Runmatch files for eplet and risk

Updated out.runmatch files (replicates 1-10) also found on I2C2: 

* Directory: `/project/kamoun_shared/data_shared/srtr_impute_output/` (same directory)

* Eplet MM and Counts: `out.runmatch_eplet_*.txt.gz.` 

    * `PX_ID | Locus | Eplet | MM_Count_0 | MM_Count_1 | MM_Count_2`

* DRDQ single molecule risk: `out.runmatch_eplet_risk_*.txt.gz`

    * `PX_ID | DR_Max  | DQ_Max | Risk_Low | Risk_Medium | Risk_High`

Runmatch files have information pulled from the SRTR eplet matrix files, and they are formatted such that each eplet mismatch category (and corresponding mismatch counts) is extracted for each donor-recipient transplant pair when converted to the long format, similar to the runmatch files for amino acid positions. Transplant pairs are assigned hundreds of rows - one for each unique eplet MM category. 

### FIBERS machine learning analyses:
- FIBERS to discover eplet mismatch bins that best stratify risk, both independently as eplet MM and in combination with single amino acid MM
- Discovering single AAMM that increase risk after adjusting for eplet MM

### Outcomes associations statistics:
- Associating single molecule eplet MM (high/intermediate/low risk) with outcomes 
- Individual eplet MM associations and linear model associating eplet mismatch counts with outcomes (e.g. determine HR per 10 DR/DQ EpMM)
