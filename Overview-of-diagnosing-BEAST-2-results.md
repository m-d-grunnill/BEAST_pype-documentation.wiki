# Overview of Diagnosing BEAST 2 Results

Beast_pype's modules for diagnosing multiple BEAST 2 chains, select for convergence and producing a report can be run independently of running BEAST_pype's workflows. The diagnostic notebooks that do this are set up via the following command:

```bash
beast_pype diagnose-results REPORT_TEMPLATE PATH-TO-BEAST-2-OUTPUTS
```

Currently, there are 2 report_templates for simple analyses and comparative analyses:
* Simple analyses are BEAST 2 analyses conducted on a single set of sequences.
  * Generic: This will produce a tree-model agnostic report.
  * BDSKY-Serial: This will produce a report based around a BDSKY-Serial tree model.
* Comparative analyses are those conducted comparing BEAST 2 results using different sets of sequences.
  * Generic-Comparative: This will produce a tree-model agnostic report.
  * BDSKY-Serial-Comparative: This will produce a report based around a BDSKY-Serial tree model.

## Simple Analyses

With simple analyses it is assumed that PATH-TO-BEAST-2-OUTPUTS is a directory
containing either: 
* All the BEAST 2 '.log', '.trees' and '.out' you wish to analyse.
* A subdirectory named 'beast_outputs' containing all the BEAST 2 '.log' and '.trees' you wish to analyse.

Report templates for simple analyses produces a parameterized copy of [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb)
in the PATH-TO-BEAST-2-OUTPUTS. This is to be run manually and contains its own instructions.
Running the copy of [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb) produces the 
directory 'outputs_and_reports' in the PATH-TO-BEAST-2-OUTPUTS. As you run
[Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb) the directory 'outputs_and_reports'
will fill with:
* The merged log file 'merged.log'.
* The merged tree file 'merged.trees'.
* 'BEAST_runtimes.csv' a dataframe of the runtimes of BEAST 2 runs (scrapped from BEAST 2 screen output files).
* The BEAST_pype-Report.ipynb notebook this contains summary figures and statistics of the results from running BEAST_pype.
* The BEAST_pype-Report.html. This a html version of BEAST_pype-Report.ipynb with the code cells removed.
* The MCC tree file 'mcc.nexus'.


### Generic

The command for using the Generic report template is:
```bash
beast_pype diagnose-results Generic PATH-TO-BEAST-2-OUTPUTS
```
The Generic report template can calculate TMRCA if given the metadata used in your BEAST 2 analyses.
To do this append the command above to become:
```bash
beast_pype diagnose-results Generic PATH-TO-BEAST-2-OUTPUTS -p metadata_path METADATA-PATH -p collection_date_field COLLECTION-DATE-FIELD
```

### BDSKY-Serial

The command for using the Generic report template is:
```bash
beast_pype diagnose-results BDSKY-Serial PATH-TO-BEAST-2-OUTPUTS
```
Using the BDSKY-Serial report template requires the collection dates from the metadata used in your BEAST 2 analyses.
By default, the copy of [Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-5-Diagnosing-Outputs-and-Generate-Report.ipynb) assumes the 
metadata is in file within PATH-TO-BEAST-2-OUTPUTS called 'metadata.csv' and the collection date data is in the field 'date'.
These assumptions can be overridden by appending the command to be:
```bash
beast_pype diagnose-results BDSKY-Serial PATH-TO-BEAST-2-OUTPUTS -p metadata_path METADATA-PATH -p collection_date_field COLLECTION-DATE-FIELD
```
Alternatively these parameters can be supplied in a yml file. In this case the command would be appended to
```bash
beast_pype diagnose-results BDSKY-Serial PATH-TO-BEAST-2-OUTPUTS -f PATH-YML-FILE
```
If partition dates for $R_t$ and sampling proportion were used in your BDSKY-serial 
analyses you can supply the **internal** dates (YYYY-MM-DD format) as a list in the yml file under fields:
* rt_change_dates for $R_t$.
* sampling_prop_change_dates for sampling proportion.

## Comparative Analyses

With comparative analyses it is assumed that PATH-TO-BEAST-2-OUTPUTS is a directory
with each of the BEAST 2 analyses you are comparing partitioned in its own subdirectory.
Each of these subdirectories should contain either:
* All the BEAST 2 '.log', '.trees' and '.out' that pertain to one set of sequences.
* A further subdirectory named 'beast_outputs' containing all the BEAST 2 '.log' and '.trees' that pertain to one set of sequences.

Report templates for simple analyses produces a parameterized copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb)
in the PATH-TO-BEAST-2-OUTPUTS. This is to be run manually and contains its own instructions.
Running the copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) produces the 
directory 'outputs_and_reports' in the PATH-TO-BEAST-2-OUTPUTS. As you run
[Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) the directory 'outputs_and_reports'
will fill with:
* A merged log file '*_merged.log' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
* A merged tree file '*_merged.trees' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
* 'BEAST_runtimes.csv' a dataframe of the runtimes of BEAST 2 runs (scrapped from BEAST 2 screen output files).
* The BEAST_pype-Report.ipynb notebook this contains summary figures and statistics of the results from running BEAST_pype.
* The BEAST_pype-Report.html. This a html version of BEAST_pype-Report.ipynb with the code cells removed.
* If you are running BEAST_pype on via sbatch the file 'BEAST_slurm_stats.csv' should appear. This is dataframe of various metrics recorded by slurm as it carried out your BEAST runs. 
*  A MCC tree file '*_mcc.nexus' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).

### Generic-Comparative

The command for using the Generic report template is:
```bash
beast_pype diagnose-results Generic-Comparative PATH-TO-BEAST-2-OUTPUTS
```
The Generic-Comparative report template can calculate TMRCA if given the metadata used in your BEAST 2 analyses.
To do this append the command above with a path to a yml file:
```bash
beast_pype diagnose-results Generic PATH-TO-BEAST-2-OUTPUTS -f PATH-YML-FILE
```
PATH-YML-FILE in this case should contain:
* metadata_path:  A dictionary with keys being the subdirectories of PATH-TO-BEAST-2-OUTPUTS and values being the paths to the metadata.
* collection_date_field: The name of the collection date field.

### BDSKY-Serial-Comparative

The command for using the Generic report template is:
```bash
beast_pype diagnose-results BDSKY-Serial-Comparative PATH-TO-BEAST-2-OUTPUTS
```
Using the BDSKY-Serial-Comparative report template requires the collection dates from the metadata used in your BEAST 2 analyses.
By default, the copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) assumes the 
metadata for each set of BEAST 2 analyses is in the associated subdirectory of PATH-TO-BEAST-2-OUTPUTS in the file 'metadata.csv' and that the collection date data is in the field 'date'.
These assumptions can be overridden by supplying a yml file. In this case the command would be appended to
```bash
beast_pype diagnose-results BDSKY-Serial PATH-TO-BEAST-2-OUTPUTS -f PATH-YML-FILE
```
PATH-YML-FILE in this case should contain:
* metadata_path:  A dictionary with keys being the subdirectories of PATH-TO-BEAST-2-OUTPUTS and values being the paths to the metadata.
* collection_date_field: The name of the collection date field.
If partition dates for $R_t$ and sampling proportion were used in your BDSKY-serial 
analyses you can supply the **internal** dates (YYYY-MM-DD format) as a dictionary in the yml file under fields:
* rt_change_dates for $R_t$. Keys should be the subdirectories of PATH-TO-BEAST-2-OUTPUTS and values being a list of **internal** dates (YYYY-MM-DD format).
* sampling_prop_change_dates for sampling proportion. Keys should be the subdirectories of PATH-TO-BEAST-2-OUTPUTS and values being a list of **internal** dates (YYYY-MM-DD format).