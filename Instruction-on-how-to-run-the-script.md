### To run the script this is the checklist of what to do:
1) Download the binary file (.zip) included in this release, extract the folder, and copy it to your server.
   - In case you have already run a previous version and your instance has not changed, copy the new script in the same folder as the older one by replacing existing files.
2) Open the file 01_parameters_program.R inside the folder p_parameters
3) Modify the parameters dirinput and dirpregnancy with the folder where are stored the CDM tables and the output of the pregnancy script respectively.
4) Open the to_run file and run just the parameters.
5) Check if everything is working correctly. Especially:
   - Missing packages should be installed automatically by the script but sometimes updating an existing one may cause an error.
   - If the script does not find the output of the pregnancy in the specified folder it produces an error.
6) If everything is ok, run the script
   - In case you have already run a previous version and your instance has not changed, you should rerun only steps affected by the errors fixed in the release (and other steps which depend on them) or steps that I will directly specify to you.

*In case of problems, **please open an issue [in this same repository](https://github.com/VAC4EU/CVM/issues)**. In case you prefer the issue to be **private**, please use [this repository](https://github.com/VAC4EU/CVM_development/issues)*

### Features to be aware of:
1) A computational graph is provided on [this page](https://vac4eu.github.io/CVM/) which shows the interdependence between steps and outputs. This is useful if you need to understand what each step produces, and to rerun only a part of the script.
2) Data models for each intermediate dataset (D3, D4, D5) are stored in the codebook on the ROC20 Sharepoint ([here](https://teamitresearch.sharepoint.com/sites/EMAtenderROC20/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FEMAtenderROC20%2FShared%20Documents%2F08%2E%20EHR%20studies%2F00%2ESAP%5Fgeneric%2Fcodebooks))
3) Every step is independent of the other. This means that if a bug occurs in a step, the previous ones can be skipped when the need to rerun comes.
4) Most final tables are exported in csv, RData, html and rtf
5) After each step the environment cleans itself automatically. This consequence is, if there is a RAM shortage issue then it is useless to try and rerun only a single step at a time. Instead, quickly open an issue and we will try to find a solution.
