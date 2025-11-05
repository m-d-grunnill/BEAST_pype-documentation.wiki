# Can only use BEAST 2.6 xmls. 
There have been some issues running BEAST 2.7 xmls on BEAST 2.6. This means that whilst the [bioconda](https://anaconda.org/bioconda/beast2)version is at 2.6 BEAST_pype can only use BEAST 2.6.* xmls. The [bioconda](https://anaconda.org/bioconda/beast2)version of BEAST can be installed via `conda install bioconda::beast2`. 

# RuntimeError: This event loop is already running:
You may run into the occaiosnal error `RuntimeError: This event loop is already running`. This tends to happen if you are running multiple instances of a workflow or different workflows at once. If this happens re-run the workflow.  
![RuntimeError.png](image_files/RuntimeError.png)


# Where is BEAST_pype's Stack Trace: Tracing Where An Error Occurred.

## Workflow Notebooks and All Module Notebooks Except Phase 4.

When running locally the stack trace for errors will normally be displayed in the terminal and look along the lines of the example below.
If running via `sbatch` using the slurm file `run-workflow.slurm` such a stack trace will appear in the file `beast_pype_*.out` (* being the job id number).

```Bash
(beast_pype) ~/BEAST_pype$ papermill workflows/Generic.ipynb Generic.ipynb -f Break_Generic_xml-ready-to-go.yml 
Input Notebook:  workflows/Generic.ipynb
Output Notebook: Generic.ipynb
Executing:   0%|                                                                                                                                                                                                      | 0/53 [00:00<?, ?cell/s]Executing notebook with kernel: beast_pype
Executing Phase-3-Generating-XML:  79%|███████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████▌                                  | 42/53 [00:04<00:01, 10.39cell/s]
Traceback (most recent call last):
  File "~/miniconda3/envs/beast_pype/bin/papermill", line 10, in <module>
    sys.exit(papermill())
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1082, in main
    rv = self.invoke(ctx)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 788, in invoke
    return __callback(*args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/decorators.py", line 33, in new_func
    return f(get_current_context(), *args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/cli.py", line 235, in papermill
    execute_notebook(
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py", line 131, in execute_notebook
    raise_for_execution_errors(nb, output_path)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py", line 251, in raise_for_execution_errors
    raise error
papermill.exceptions.PapermillExecutionError: 
---------------------------------------------------------------------------
Exception encountered at "In [21]":
---------------------------------------------------------------------------
FileNotFoundError                         Traceback (most recent call last)
Cell In[21], line 3
      1 phase_4_start = perf_counter()
      2 if ready_to_go_xml is not None:
----> 3     shutil.copy(ready_to_go_xml, f'{save_dir}/beast.xml')

File ~/miniconda3/envs/beast_pype/lib/python3.10/shutil.py:417, in copy(src, dst, follow_symlinks)
    415 if os.path.isdir(dst):
    416     dst = os.path.join(dst, os.path.basename(src))
--> 417 copyfile(src, dst, follow_symlinks=follow_symlinks)
    418 copymode(src, dst, follow_symlinks=follow_symlinks)
    419 return dst

File ~/miniconda3/envs/beast_pype/lib/python3.10/shutil.py:254, in copyfile(src, dst, follow_symlinks)
    252     os.symlink(os.readlink(src), dst)
    253 else:
--> 254     with open(src, 'rb') as fsrc:
    255         try:
    256             with open(dst, 'wb') as fdst:
    257                 # macOS

FileNotFoundError: [Errno 2] No such file or directory: ''
```

With the above example if I go into the running copy of the Generic.ipynb file the top looks like:
![BEAST_pype_error1.png](image_files/BEAST_pype_error1.png)

This tells me that the error occurred in code cell 21 of this notebook. If I scroll down to cell 21 you can see the normal stack trace:
![BEAST_pype_error2.png](image_files/BEAST_pype_error2.png)


## Errors occurring when running BEAST 2 in Phase 4

If an error occurred when running BEAST 2 in Phase 4 the stack trace is not displayed in the phase 4 notebook, terminal or `beast_pype_*.out`. In this circumstance the terminal or `beast_pype_*.out` file will look something like: 

```Bash
Input Notebook:  ~/Applications/BEAST_pype/workflows/BDSKY-Serial.ipynb
Output Notebook: BDSKY-Serial.ipynb
Executing:   0%|          | 0/55 [00:00<?, ?cell/s]Executing notebook with kernel: beast_pype
Executing:   2%|▏         | 1/55 [00:00<00:40,  1.35cell/s]
Executing:   9%|▉         | 5/55 [00:02<00:21,  2.37cell/s]
Executing:  24%|██▎       | 13/55 [00:02<00:05,  7.56cell/s]
Executing:  40%|████      | 22/55 [00:02<00:02, 14.76cell/s]
Executing Phase-2i-IQTree-Building:  51%|█████     | 28/55 [00:02<00:01, 14.76cell/s]
Executing Phase-2i-IQTree-Building:  56%|█████▋    | 31/55 [00:02<00:01, 22.93cell/s]
Executing Phase-2ii-TreeTime-and-Down-Sampling:  62%|██████▏   | 34/55 [00:02<00:00, 22.93cell/s]
Executing Phase-3-Generating-XML:  69%|██████▉   | 38/55 [00:02<00:00, 22.93cell/s]
Executing Phase-3-Generating-XML:  73%|███████▎  | 40/55 [00:02<00:00, 31.78cell/s]
Executing Phase-4-Running-BEAST:  82%|████████▏ | 45/55 [00:02<00:00, 31.78cell/s]
Executing Phase-4-Running-BEAST:  84%|████████▎ | 46/55 [00:13<00:02,  3.40cell/s]

------------- Error starts here -----------
Traceback (most recent call last):
  File "~/miniconda3/envs/beast_pype/bin/papermill", line 10, in <module>
    sys.exit(papermill())
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1462, in __call__
    return self.main(*args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1383, in main
    rv = self.invoke(ctx)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 1246, in invoke
    return ctx.invoke(self.callback, **ctx.params)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/core.py", line 814, in invoke
    return callback(*args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/click/decorators.py", line 34, in new_func
    return f(get_current_context(), *args, **kwargs)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/cli.py", line 235, in papermill
    execute_notebook(
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py", line 131, in execute_notebook
    raise_for_execution_errors(nb, output_path)
  File "~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py", line 251, in raise_for_execution_errors
    raise error
papermill.exceptions.PapermillExecutionError: 
---------------------------------------------------------------------------
Exception encountered at "In [23]":
---------------------------------------------------------------------------
PapermillExecutionError                   Traceback (most recent call last)
Cell In[23], line 9
      3     phase_4_log = pm.execute_notebook(input_path=f'{workflow_modules }/Phase-4-SBATCH-Running-BEAST.ipynb',
      4                                       output_path=save_dir + '/Phase-4-SBATCH-Running-BEAST.ipynb',
      5                                       parameters=phase_4_params,
      6                                       progress_bar=True,
      7                                       nest_asyncio=True)
      8 else:
----> 9     phase_4_log = pm.execute_notebook(input_path=f'{workflow_modules }/Phase-4-GNU-Parallel-Running-BEAST.ipynb',
     10                                       output_path=save_dir + '/Phase-4-GNU-Parallel-Running-BEAST.ipynb',
     11                                       parameters=phase_4_params,
     12                                       progress_bar=True,
     13                                       nest_asyncio=True)
     14 runtime_records.append({
     15         'Phase': 'Phase-4-GNU-Parallel-Running-BEAST.ipynb',
     16         'Sample': None,
     17         'Chain': None,
     18         'Runtime': perf_counter() - phase_4_start
     19     })

File ~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py:131, in execute_notebook(input_path, output_path, parameters, engine_name, request_save_on_cell_execute, prepare_only, kernel_name, language, progress_bar, log_output, stdout_file, stderr_file, start_timeout, report_mode, cwd, **engine_kwargs)
    116         nb = papermill_engines.execute_notebook_with_engine(
    117             engine_name,
    118             nb,
   (...)
    127             **engine_kwargs,
    128         )
    130     # Check for errors first (it saves on error before raising)
--> 131     raise_for_execution_errors(nb, output_path)
    133 # Write final output in case the engine didn't write it on cell completion.
    134 write_ipynb(nb, output_path)

File ~/miniconda3/envs/beast_pype/lib/python3.10/site-packages/papermill/execute.py:251, in raise_for_execution_errors(nb, output_path)
    248 nb.cells.insert(0, error_msg_cell)
    250 write_ipynb(nb, output_path)
--> 251 raise error

PapermillExecutionError: 
---------------------------------------------------------------------------
Exception encountered at "In [5]":
```

The actual stack trace for the error that occurred when running BEAST 2 will be in:
* When **Running Locally**: in the `beast_outputs` one of the `run-with-seed-*.out.err` files (* being the seed being used for that BEAST 2 run).
* When **Running via Sbatch**: in the `beast_outputs` one of the `run-with-seed-*.out.` files (* being the seed being used for that BEAST 2 run).

