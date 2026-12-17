# Introduction
"Agnostic Orchestrator" is a simple `bash` script aiming to simplify
executing various processes involved in preparing meteorological and
geospatial data for setting up various hydrological models following the
concept of "model-agnostic framework". For a complete description of such
a framework, see [Knoben et al. 2022](https://doi.org/10.1029/2021WR031753).


The "Agnostic Orchestrator" is able to submit various dependant and
independant jobs to the [SLURM](https://slurm.schedmd.com/) job scheduler
that is widely used on most High-performance Computing facilities (HPCs).
Independant processes are submitted without following any hierarchy, while
dependant processes are submitted following an order of execution that
prepares necessary meteorological and geospatial datasets for setting up
hydrological models. The order of executation follows the `dependency`
capability of the SLURM scheduler to submit jobs based on a hierarchy
given.


The script uses a `JSON` configuration file to specify the:
 1. executables,
 2. relevant options and arguments of the provided executables,
 3. hierarchy of job submissions to the scheduler,
 4. optional submission templates for running the processes as scheduler
    jobs.

Every process is run either through its own executable interface that
submits the job to the scheduler (e.g., `datatool`'s `extract-dataset.sh`
and `gistool`'s `extract-gis.sh`), or through a submission template that
is provided in the `submission` section of the configuration file
(e.g., `easymore.slurm`, `mesh.slurm`). A timestamped log file is created
next to the script, and the submission templates used in every run are
cached in `${HOME}/.orchestrator/orchestration_<date>_<pid>`; the
process-unique suffix keeps concurrent runs apart.


# Requirements
The "Agnostic Orchestrator" requires:
 1. `GNU bash` version 4.3 or later,
 2. `GNU sed`,
 3. `jq`,
 4. a `SLURM` cluster with the `sbatch` command.


# Usage
The script is developed and tested on Digital Research Alliance of
Canada (DRA)'s HPC clusters. The executables that are commonly used with
this script are also highly optimized for the mentioned computing system.

To use the "Agnostic Orchestrator", please remember that you MUST have
access to Digital Research Alliance of Canada (DRA)'s HPC clusters
[^2].

To access the script, simply access this online repository locally:
```console
foo@bar:~$ git clone https://github.com/kasra-keshavarz/agnostic-orchestrator.git # clone the repository
```

# `JSON` Configuration File
A sample of such a configuration file is in the following:
```json
{
  "exec": {
    "met": "/path/to/datatool/extract-dataset.sh",
    "gis": "/path/to/gistool/extract-gis.sh",
    "remap": "easymore cli"
  },

  "args": {
    "met": [{
      "dataset": "CaSR",
      "dataset-dir": "/path/to/CaSR/",
      "variable": [
        "CaSR_v3.1_P_P0_SFC",
      ],
      "output-dir":"/path/to/outputs",
      "start-date":"1980-01-01T00:00:00",
      "end-date":"1984-12-31T23:00:00",
      "shape-file": "/path/to/catchments.shp",
      "cluster": "/path/to/datatool/etc/clusters/ucalgary-arc.json",
      "cache": "$TMPDIR",
      "_flags": [
        "submit-job",
        "parsable"
      ]
    }],
    "gis": [{
      "dataset": "MODIS",
      "dataset-dir": "/path/to/MODIS/",
      "variable":"MCD12Q1.061",
      "output-dir":"/path/to/landcover/",
      "shape-file": "/path/to/catchments.shp",
      "fid": "COMID",
      "cluster": "/path/to/gistool/etc/clusters/ucalgary-arc.json",
      "cache": "$TMPDIR",
      "_flags": [
        "include-na",
        "submit-job",
        "parsable"
      ]
    }],
    "remap": [{
      "case-name":"averaged",
      "cache": "$TMPDIR/",
      "source-nc": "/path/to/*.nc*",
      "variable": [
        "CaSR_v3.1_P_P0_SFC",
      ],
      "output-dir": "/path/to/remapped/",
      "_flags": []
    }]
  },

  "order": {
    "met": 3,
    "gis": 2,
    "remap": 4
  },

  "submission": {
    "met": "",
    "gis": "",
    "remap": "/path/to/easymore.slurm"
  }
}
```

As is shown in the `JSON` block above:
  1. First, the executables are listed and their paths are entered,
  2. Second, the arguments of the exetubales are detailed; each process
     can hold an array of argument objects that are iterated over,
  3. Third, the order of job submission to the SLURM scheduler is given,
     with `order` values of `-1` indicating independant jobs,
  4. Fourth, an optional submission template is provided for each process;
     an empty string (`""`) means that the process is run through its own
     executable interface instead of a submission template.

Two special keys are supported inside every argument object:
  1. `_flags`: an array of flag names that is translated into `--flag`
     arguments (e.g., `--submit-job`, `--parsable`),
  2. `_arguments`: an array of positional arguments that is appended at the
     end of the argument list.

An optional top-level `wait` key may be added to delay submission of the
next level until the listed processes have completed successfully. It is
an array of process names from `.exec`; for example:

```json
"wait": ["geofabric"]
```

After a level containing any listed process is submitted, the orchestrator
waits for all jobs in that level to finish with `COMPLETED` before invoking
the next consecutive level. This is useful when an executable inspects
input files at submission time (for example, datatool/gistool extracting
bounding boxes from a shapefile produced by `geofabric`).

An optional top-level `wait-delay` key delays submission of the next level
by the given number of seconds after a waited level completes:

```json
"wait-delay": 60
```

The default is `0`.

# Execution semantics
Every entry in `order` describes how the corresponding process takes part
in the workflow:

  1. `order = -1`: the process is independent; it is submitted through
     the same template or interface as the first level, but without any
     dependency, and its submission IDs are recorded in the log only and
     are not part of the ordered hierarchy.
  2. Positive integers: the process takes part in layered, ordered
     graphs. Every maximal run of consecutive positive `order` values
     (for example, `1,2,3,4` or `7,8,9`) defines a separate graph; a gap
     in the ordered integers starts a new graph with no dependencies on
     the preceding graph. Within a graph, every distinct `order` value
     is an execution level, and levels are submitted in ascending order.
     All invocations of a level may run concurrently once every
     invocation of the immediately preceding level has completed
     successfully. Every invocation of a level receives a SLURM `afterok`
     dependency on all submission IDs produced by the preceding level of
     the same graph only; invocations within the same level, including
     multiple argument objects of the same process, never depend on each
     other.

For example, in a configuration with `met: 3`, `gis: 2`, and `remap: 4`,
the `gis` jobs are submitted first, the `met` job is submitted with a
success dependency on the `gis` job IDs, and the `remap` job is submitted
with a success dependency on the `met` job ID. If another component has
`order: 7`, it starts a separate graph and is submitted without any
dependency on the `gis`, `met`, or `remap` jobs.

Processes are submitted either through a submission template (the
`submission` section) or through their own executable interface (an empty
`submission` value):

  1. Submission templates are copied into the cache directory; a
     `#SBATCH --parsable` directive, and (for ordered processes beyond
     the first level of their graph) a
     `#SBATCH --dependency=afterok:id1:id2:...` directive are inserted,
     and the process invocation is appended as an `srun` line before the
     template is passed to `sbatch`.
  2. Interface-based processes are expected to submit the job to the
     scheduler themselves, and their interfaces must accept `--parsable`
     (and `--dependency=<id1:id2:...>` for ordered processes beyond the
     first level of their graph) arguments, where the dependency value is
     a colon-separated list of job IDs, similar to `datatool`'s
     `extract-dataset.sh` and `gistool`'s `extract-gis.sh`.

A SLURM `afterok` dependency makes a job *eligible* to run only after all
of its parent jobs have completed successfully. If a parent job fails,
its dependent jobs remain ineligible and are never run. The orchestrator
does not monitor, retry, or restart submitted jobs unless the optional
`wait` clause is configured.

When the optional `wait` clause is configured, the orchestrator blocks
before submitting the next level and polls `squeue` and `sacct` until all
jobs of the configured level are terminal; any non-`COMPLETED` state aborts
the workflow before dependent jobs are submitted. After a successful wait,
the optional `wait-delay` grace period is applied before submission resumes.

# Configuration checks
Before any job is submitted, the orchestrator verifies that:
  1. all four sections (`exec`, `args`, `order`, `submission`) are
     provided and define exactly the same component keys,
  2. `exec` values are non-empty strings, `args` values are arrays of
     argument objects, and `submission` values are strings (an empty
     string indicates an interface-based process),
  3. `order` values are either `-1` or positive integers (`0` and
     negative values other than `-1` are invalid),
  4. submission templates are readable files, and path-like executables
     exist and are executable,
  5. if present, `wait` is an array of non-empty strings naming processes
     defined in `.exec`,
  6. if present, `wait-delay` is a non-negative integer number of seconds.

A failed submission, or a submission that does not return a parsable
SLURM job ID, stops the orchestrator before any dependent job of the
next level is submitted. Every submission is recorded in the log file in
a machine-readable `event=submit ...` line.

# Executation
The "Agnostic Orchestrator" can be run as following:
```console
foo@bar:~$ ./orchestrator.sh model-orchestration.json
```

# A real-world example
An example to prepare meteorological and geospatial datasets for the
`CATCHMENT` geospatial fabric of the model-agnostic framework publication,
and to run the model-specific workflows, is given in the
[example](./example) directory of the current repository.

# Limitations
The current implementation purposely keeps the workflow semantics simple:
  1. no monitoring of submitted jobs unless the optional `wait` clause is
     configured (the orchestrator then polls `squeue`/`sacct` only at the
     configured level boundaries),
  2. no retry, rebound, restart, or resume of failed or interrupted jobs,
  3. dependencies are expressed as scalar `order` ranks that build
     layered workflow graphs, one per maximal run of consecutive positive
     integers; arbitrary user-declared parent-child dependencies are not
     supported,
  4. scheduling is delegated to SLURM after submission; waiting blocks the
     orchestrator process, not the SLURM jobs.

# Support
Please open a new ticket on the Issues tab of the current repository in case of any problem.

# License
Agnostic Orchestrator Workflow<br>
Copyright (C) 2023, University of Calgary<br>

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.


[^1]: Knoben, Wouter Johannes Maria, Martyn P. Clark, Jerad Bales, Andrew Bennett, S. Gharari, Christopher B. Marsh, Bart Nijssen, Al Pietroniro, Ray Spiteri, Guoqiang Tang, and Andy Wood. "Community workflows to advance reproducibility in hydrologic modeling: Separating model‐agnostic and model‐specific configuration steps in applications of large‐domain hydrologic models." Water Resources Research 58, no. 11 (2022): e2021WR031753.
[^2]: For access, please contact Kasra Keshavarz at "kasra.keshavarz1 AT Ucalgary DOT ca"
