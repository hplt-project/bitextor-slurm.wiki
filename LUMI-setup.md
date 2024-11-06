Recommended reads:
- https://docs.lumi-supercomputer.eu/storage/
- https://docs.lumi-supercomputer.eu/runjobs/
- https://docs.lumi-supercomputer.eu/software/installing/container-wrapper/
- https://github.com/paracrawl/cirrus-scripts#readme
- https://docs.google.com/document/d/1YyjdWofZ65ib9qTnGiJ8n0Rvgm4PKRhwvnFYfXrSMRg/edit?usp=sharing
- https://docs.google.com/presentation/d/1zRPEm2QM3MSrmE6894U-E4TAhFH1cEz_pbpH3895dqA/edit?usp=sharing

## Installation and Configuration

Please ignore "Compiling Software" section in README, instead follow these steps. The lumi branch now runs all of the slurm jobs inside a Singularity container that has all the software installed.

Clone the repo (do not clone recursively) and swith to `lumi` branch
```
git clone https://github.com/hplt-project/bitextor-slurm
cd bitextor-slurm
git checkout lumi
```

Add a symlink from the latest version of the container file located at `/scratch/project_462000688/bitextor-slurm-containers` to the `bitextor-slurm` directory:
```
ln -s /scratch/project_462000688/bitextor-slurm-container/bitextor-slurm-v1.sif ./bitextor-slurm.sif
```

Edit `config.d/10.lumi.sh` to set up working directories for processed data:
- Change `SCRATCH_DIR` to the bitexting working directory `/scratch/project_462000688/dayyan/sharded_data`. **BEWARE** that this is a shared directory that other uses will be working on. So, make sure you execute only the languages you have assigned.
- Change `SLURM_LOGS` to your own logs directory to avoid storing logs in the same directory as other users. THIS DIRECTORY NEEDS TO BE CREATED before running jobs, otherwise they will fail. Also note that this directory can grow significantly in number of files, so make sure to clean it from time to time.
- Set up collection names and directories.
```bash
        export DATA_CLEANING=$SCRATCH_DIR/clean
        #export COLLECTION_ROOT="$SCRATCH_DIR/data"
        declare -A COLLECTIONS=(
                ["archivebot"]="$SCRATCH_DIR/archivebot",
                ["cc13"]="$SCRATCH_DIR/cc13",
                ["cc14"]="$SCRATCH_DIR/cc14",
                ["cc15"]="$SCRATCH_DIR/cc15",
                ["cc16"]="$SCRATCH_DIR/cc16",
                ["cc17"]="$SCRATCH_DIR/cc17",
                ["cc18"]="$SCRATCH_DIR/cc18",
                ["cc19"]="$SCRATCH_DIR/cc19",
                ["cc20"]="$SCRATCH_DIR/cc20",
                ["cc21"]="$SCRATCH_DIR/cc21",
                ["cc22"]="$SCRATCH_DIR/cc22",
                ["cc23"]="$SCRATCH_DIR/cc23",
                ["survey3"]="$SCRATCH_DIR/survey3",
                ["wide10"]="$SCRATCH_DIR/wide10",
                ["wide11"]="$SCRATCH_DIR/wide11",
                ["wide12"]="$SCRATCH_DIR/wide12",
                ["wide15"]="$SCRATCH_DIR/wide15",
                ["wide16"]="$SCRATCH_DIR/wide16",
                ["wide17"]="$SCRATCH_DIR/wide17",
                ["wide5"]="$SCRATCH_DIR/wide5",
                ["wide6"]="$SCRATCH_DIR/wide6",
        )
```
- Other relevant variables that may not need modifications:
  - `SBATCH_ACCOUNT` specifies the project that will be billed for the computing hours.
  - `SBATCH_PARTITION`: we will be using `small` since we do not have multi-node jobs and it allows more jobs running.
  - `SBATCH_MEM_PER_CPU`: only needed for `small` partition. Comment this line for `standard` partition.


### Container creation
If you want to build your own container, run the following steps in a machine with Docker and [Singularity](https://docs.sylabs.io/guides/4.2/admin-guide/installation.html) installed inside the cloned repo:
```
sudo docker build -t bitextor-slurm:latest .
sudo singularity build -F bitextor-slurm.sif bitextor-slurm.def 
```

## Configure translation
To configure translation step with a Bergamot student, the following steps are required:
- Create the language pair directory like `models/es-en`.
- Download the student model files to `models/es-en/esen.student.tiny11` and create a symlink.
- Create a symlink to `models/translate-bergamot`.
```bash
zaragoza2@uan01:~/proj_462000252/zaragoza/cirrus-scripts> ll models/es-en/
total 8.0K
drwxrws--- 2 zaragoza2 project_462000252 4.0K May 11 13:03 esen.student.tiny11
lrwxrwxrwx 1 zaragoza2 project_462000252   19 May 11 13:14 model -> esen.student.tiny11
lrwxrwxrwx 1 zaragoza2 project_462000252   84 May 11 13:00 translate.sh -> /users/zaragoza2/proj_462000252/zaragoza/cirrus-scripts/models/translate-bergamot.sh
```
Note that `translate-bergamot.sh` will look for `marian-decoder` config at `models/es-en/model/config.yml`. This is an optimized example for bergamot models:
```yml
quiet-translation: true
relative-paths: true
models:
    - model.intgemm.alphas.bin
vocabs:
    - vocab.esen.spm
    - vocab.esen.spm
shortlist:
    - lex.s2t.bin
    - false

beam-size: 1
normalize: 1.0
word-penalty: 0
mini-batch: 16
maxi-batch: 100
maxi-batch-sort: src
workspace: 256
max-length: 300
max-length-crop: true
gemm-precision: int8shiftAlphaAll
```
`max-length-crop` is avoids super long lines freezing Marian.

Marian Bergamot CPU version is compiled and configured in `translate-bergamot.sh`, so there is no need to compile it.

To use other types of translators, you will need to compile/install it by yourself and configure `translate.sh`.
Take a look at translation template scripts in `models/` directory to have an idea of what is needed.
Note the use of `foldfilter` wrapper to chop very long lines before translation and rejoin them at the output.
**WARNING**: `foldfilter` can [mess up with spaces](https://github.com/kpu/preprocess/issues/21) in some cases, can't handle languages without spaces, for example.
Check outputs before using it.

## Run the pipeline
After all the configuration, all the steps can be followed as the README explains.

## General recommendations
Each processing step follows the scheme "run process writing to output file with a temporary suffix" then remove the suffix to mark it as finished.
So every time a job fails or does not finish properly, it will leave temp files all over the place.
Cleaning them regularly if the jobs fail, is advised in order to reduce the number of files.

### Scheduling in 'small' partition
Some steps, like `tokenise` and `split-text` are using serial jobs, so allocating more CPUs per job does not parallelize them.
But allocating more than one CPU will provide, in the case of 'small' partition, more memory to prevent running out of it.
So running
```
TPB=1 TPN=3 ./05.tokenisesh output_wide15_filtered_sample12 es
```
will schedule an array job of size the total number of batches that we have for that language, where each job will process in serial that batch. Having 3 CPUs will provide more ram.

In an scenario where we have more batches, therefore size of job array, bigger than the limit of jobs (200), we can increase the TPB so that each job processes more than one batch.
Note that this won't increase the parallelization, only avoid the scheduler limits.

To allocate more cpus per job and let the threading parallelize in non-serial steps do
```
TPN=1 SBATCH_CPUS_PER_TASK=128 ./04.translate.sh
```

### Scheduling in 'standard' partition
We are not using this partition by now, but will probably use it in next runs.

It is important to know that `standard` partition does allocate full nodes and not sub-node resources.
So TPN variable won't affect the number of CPUs allocated.
Each job in the array will have 128 cores.
To take advantage of the full node in serial steps, we will need to run with
```
TPB=128 ./05.tokenise.sh ...
```
or something high like 64, to have most of the cores process a batch.
Note that 128 would spawn a lot of processes and can lead to OOM, so decreasing it a bit could be reasonable.
But this is not tested.