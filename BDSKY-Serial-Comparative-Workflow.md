# Objectives 
- This workflow is intended for use with *BDSKY-Serial beast 2 xml*.   
- This workflow **does** segregate or sort data into separate [xml_sets](Glossary-of-Terms.md#xml-set). 
  - Therefore, it **does** use a phase 1 notebook to segregate the sequences and metadata data into [xml_sets](Glossary-of-Terms.md#xml-set) based on [pandas queries](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html) of the metadata.
- The final BEAST_pype-Report.ipynb notebook compares results from running BEAST 2's *BDSKY-Serial model* on the different [xml_sets](Glossary-of-Terms.md#xml-set).

## Phases Used in Workflow
![Comparative-workflow.png](image_files/Comparative-workflow.png)

# Workflow Variations
There are three variations of the BDSKY-Serial workflow that can be run:
1. [Full Workflow](#variation-1-running-the-workflow-in-full)
2. [Skipping initial tree and using BEAST 2's initial tree](#variation-2-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)

# Workflow Inputs
- This workflow is intended for use with the Birth-Death Skyline (BDSKY)-Serial model (see https://www.beast2.org/files/bdskytutorialv2.1.1.pdf). 
- This will **only work with a template BDSky-Serial xml**. 
  - When using a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml), has the sequences from a fasta file inserted, and depending on other
  settings an initial tree added before being run by BEAST 2. In additionally before being run a BDSky-Serial [template-xml](Glossary-of-Terms.md#template-xml) can have:
    - The number of Rt dimensions altered.
    - The date of the divisions between Rt dimensions chosen.
    - Origin prior altered.   

For a more detailed overview of the [BDSKY-Serial Comparative](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) workflow's parameters see:
* The top of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb)
* The template parameterization yaml at [parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml).

# Running the BDSKY-serial Comparative Workflow

## Setting up a Parameter Yml file  
Before running the BDSKY-Serial Comparative Workflow you may wish to construct your own Parameter Yaml to parameterize the workflow.
A template Parameter Yaml has been provided for use with the  [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) at 
[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml).
**Important**: Copy and save the template yml with a different name BEFORE editing. 

[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml) is blank for many values. This means it will not work. To change this in your copy of the template the edit:
* REGARDLESS OF WORKFLOW VARIATION.
  * The 'General Inputs' section.
    * `xml_set_definitions` is key here as this is used to define how you want your sequence and metadata to segregated into [xml_sets](Glossary-of-Terms.md#xml-set).
  * The 'BDSky Options' Section.
  * The 'Running an Instance of this Workflow' section.
  * The 'Running BEAST 2' section.
  * The 'Using a GPU when running BEAST 2' section.
  * The 'Use multiple cores/threads when running BEAST 2' section.
  * The 'Using a SLURM when running BEAST 2' section.
* For [FULL WORKFLOW](#variation-1-running-the-workflow-in-full)
  * The 'Add pre-made Initial Tree' Section.
  * The 'Initial Tree Building & Downsampling' Section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.
* For [SKIPPING INITIAL TREE AND USING BEAST 2'S INITIAL TREE](#variation-2-skip-building-an-initial-tree-and-use-beast-2s-initial-tree-instead)
  * Comment out 'Add pre-made Initial Tree' Section.
  * Set 'use_initial_tree' to False and comment out the rest of the 'Initial Tree Building & Downsampling' section.
  * The 'MCMC Tree/Logfile names Chain-lengths & Save Steps' section.

## Examples of running the BDSKY-Serial Comparative Workflow 

Here we demonstrate the workflow outputs via running the example parameterization in [parameters/sbatch_run_examples](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/sbatch_run_examples) and [parameters/locally_run_examples](https://github.com/m-d-grunnill/BEAST_pype/tree/main/parameters/locally_run_examples). Launching any of the workflows with any of the example parameterization demonstrated here will create a directory starting with either `SBATCH-Test-BDSKY-Serial-Comparative_*` or `LOCAL-Test-BDSKY-Serial-Comparative_*` containing a **time stamped** folder (format 'YYYY-MM-DD_hour-min-sec').  

If you [launched a workflow using slurm](Overview-of-running-workflows.md#running-on-hpc-via-sbatch), via `sbatch run-workflow.slurm BDSKY-Serial-Comparative PATH_TO_PARAMETERS.yml`, shortly after the BDSKY-Serial Comparative workflow is launched a running copy of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb)
should appear in the **time stamped** folder. 

If you [launched a workflow locally at command line](Overview-of-running-workflows.md#running-locally-via-papermill), via `papermill run-workflow.slurm workflows/BDSKY-Serial.ipnyb PATH_TO_OUTPUT_NOTEBOOK.ipnyb PATH_TO_PARAMETERS.yml`, the
running copy of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) should appear 
but be at the path you gave in the argument `PATH_TO_OUTPUT_NOTEBOOK.ipnyb`.

The top code cell of this notebook will have a new code cell inserted below which replaces the default parameter values
in [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) with the  values specified in your parameterization yml:
![top_of_BDSKY-Comparative_part1.png](image_files/top_of_BDSKY-Comparative_part1.png)
![top_of_BDSKY-Comparative_part2.png](image_files/top_of_BDSKY-Comparative_part2.png)

### Workflow Outputs (in the Time Stamped Folder)
The 'time stamped' folder will gradually fill with:
1. A running copy of [Phase-1-Metadata-and-Sequence-Separation.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-1-Metadata-and-Sequence-Separation.ipynb). 
2. A folder for each [xml_set](Glossary-of-Terms.md#xml-set) as defined `xml_set_definitions` within your parameter yml file. 
  * The keys in `xml_set_definitions` will be used to name these folders. 
  * The initial contents will be `sequences.fasta` (the sequences of this [xml_set](Glossary-of-Terms.md#xml-set)) and `metadata.csv` (the metadata of this [xml_set](Glossary-of-Terms.md#xml-set)).
3. A running copy of [Phase-2i-IQTree-Building.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb). 
4. Within each [xml_set](Glossary-of-Terms.md#xml-set) folder the sub-folder `initial_trees`. This will house a IQTree tree and the TimeTree tree that will be inserted into the template xml (Phase 3). 
5. A running copy of [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb)
6. Within each [xml_set](Glossary-of-Terms.md#xml-set) folder a running copy of [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb) 
7. Within each [xml_set](Glossary-of-Terms.md#xml-set) folder a running copy of the phase 3 [Phase-3-Gen-BDSKY-xml.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-3-Gen-BDSKY-xml.ipynb).
8. A running copy of a phase 4 notebook:
   * If running via sbatch: [Phase-4-SBATCH-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-SBATCH-Running-BEAST.ipynb).
   * If running locally [Phase-4-GNU-Parallel-Running-BEAST.ipynb](https://github.com/m-d-grunnill/BEAST_pype/src/beast_pype/workflow_modules/Phase-4-GNU-Parallel-Running-BEAST.ipynb). 
9. Within each [xml_set](Glossary-of-Terms.md#xml-set) folder the folder `beast_outputs` should appear. This houses all beast outputs (log files, .out files, tree files, etc.).
10. A copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb)
   * If running via sbatch this will apper after shortly the `beast_outputs` folders.
   * If running locally this will appear after all the BEAST runs have finished. 

#### Diagnostics Report and BEAST_pype Report (summary of outputs)
The copy of [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) needs to be run **manually**. 
Instructions for this are presented in the notebook itself, once all the BEAST runs have finished.

Running will [Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-5-Diagnosing-XML-sets-and-Generate-Report.ipynb) will generate:
* The 'outputs_and_reports' folder containing:
  * A merged log file '*_merged.log' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
  * A merged tree file '*_merged.trees' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).
  * 'BEAST_runtimes.csv' a dataframe of the runtimes of BEAST 2 runs (scrapped from BEAST 2 screen output files).
  * The BEAST_pype-Report.ipynb notebook this contains summary figures and statistics of the results from running BEAST_pype.
  * The BEAST_pype-Report.html. This a html version of BEAST_pype-Report.ipynb with the code cells removed.
  * If you are running BEAST_pype on via sbatch the file 'BEAST_slurm_stats.csv' should appear. This is dataframe of various metrics recorded by slurm as it carried out your BEAST runs. 
  *  A MCC tree file '*_mcc.nexus' for each of the [xml_sets](Glossary-of-Terms.md#xml-set).

### Checking on Progress
The progress of the MCMC BEAST 2 chains can be checked via opening the files
`run-with-seed-*.out` (* being the seed being used for that run).

If you [launched a workflow via slurm](Overview-of-running-workflows.md#running-on-hpc-via-sbatch), 
the slurm jobs running the workflow and BEAST can be checked open using:
```bash
   squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me
```

## Variations of the BDSKY-Serial Comparative Workflow

There several variations available for running the BDSKY-Serial Workflow.

### Variation 1: Running the Workflow in Full

![comparative_workflow_full.png](image_files/comparative_workflow_full.png)

The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative_full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative_full.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial-Comparative_full.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative_full.yml) (for running locally). These examples will
also create the directory `SBATCH-Test-BDSKY-Serial-Comparative_full` if running via sbatch or `Local-Test-BDSKY-Serial-Comparative_full` if running locally. All the outputs from running the workflow will be saved in either of these files.


### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial-Comparative_full.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '.

To run the full version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial-Comparative parameters/sbatch_run_examples/BDSKY-Serial-Comparative_full.yml
```


##### Running Locally via Papermill
To run the full version of [BDSKY-Serial Comparative workflow notebook](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via papermill enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial-Comparative parameters/locally_run_examples/BDSKY-Serial-Comparative_full.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

## Variation 2: Skip building an initial tree and use BEAST 2's initial tree instead

![comparative_workflow_no_init_tree.png](image_files/comparative_workflow_no_init_tree.png)

The full [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) creates an initial tree using IQTree and TreeTime (in phases 2i and 2ii, respectively) and uses the initial tree in generating a BEAST 2 xml from the template xml. This initial tree does speed up the convergence of MCMC chains when running BEAST 2. However, this is slightly against the spirit of MCMC analysis (see [BEAST 2 documentation](https://www.beast2.org/2014/07/28/all-about-starting-trees)).  For this reason we have created a variation of this workflow that skips building an initial tree and use BEAST 2's initial tree instead.

### Modification to Input 
[BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) can skip building the initial tree building phase if the line `use_initial_tree: False` is the parameter yml. See [parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml) and [parameters/locally_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml) for examples. 

> **REMINDER:** You can alter a copy of `[parameters/Template_BDSKY-Serial-Comparative.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/Template_BDSKY-Serial-Comparative.yml) so the initial tree building phase can be skipped. See [Setting up a parameter yml file](#setting-up-a-parameter-yml-file-) section above.

### Launching via Command Line
The examples in the two sections below will run the variation of the workflow with
the parameters set in [parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml) (for running via sbatch) and [parameters/locally_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml](https://github.com/m-d-grunnill/BEAST_pype/blob/main/parameters/locally_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml) (for running locally). These examples will
also create the directory `SBATCH-Test-BDSKY-Serial-Comparative_no-initial-tree` if running via sbatch or `Local-Test-BDSKY-Serial-Comparative_no-initial-tree` if running locally. All the outputs from running the workflow will be saved in either of these files.

#### Running on a HPC via SBATCH
> **Note** before using parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml: 
> If the SLURM schedular on the HPC you are using requires a partition to be named you will have uncommented the line beginning `#'--partition':` and add the name of a partition after the ': '.

To run the full version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via slurm's `sbatch` enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
sbatch run-workflow.slurm BDSKY-Serial-Comparative parameters/sbatch_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml
```

#### Running Locally via Papermill
To run the full version of [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) from command line via papermill enter the following command:
```bash
cd LOCATION_YOU_CLONED_THE_BEAST_PYPE_REPO_TO
conda activate beast_pype
beast_pype run-workflow BDSKY-Serial-Comparative parameters/locally_run_examples/BDSKY-Serial-Comparative_no-initial-tree.yml
```

> **NOTE:** if the argument `max_threads` is not given in your parameter yml file when running locally,
> beast_pype will limit the maximum cores being used to all the available cores -1.
> The number of cores being used at one time depends on the phase of the workflow running.

### Differences in Outputs
This variant of the [BDSKY-Serial Comparative workflow](https://github.com/m-d-grunnill/BEAST_pype/tree/main/src/beast_pype/workflows/BDSKY-Serial-Comparative.ipynb) will then run the in the same manner as the full version but miss Phases 2i and 2ii as such the Phase-2i-IQTree.ipynb.  As such the following will be missing from the [Time Stamped Folder](#time-stamped-folder):
* [Phase-2i-IQTree.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Building.ipynb)
* [Phase-2i-IQTree-Correction.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2i-IQTree-Correction.ipynb) 
* Within the xml set folders the [Phase-2ii-TreeTime-and-Down-Sampling.ipynb](https://github.com/m-d-grunnill/BEAST_pype/blob/main/src/beast_pype/workflow_modules/Phase-2ii-TreeTime-and-Down-Sampling.ipynb). 
* Within the xml set folders the 'initial_trees' sub-folder containing the outputs from phase 2.