## Environmental Setup
After downloading the package `MultiVec2Text`.

### Build ROCM container(Container for AMD GPUs) in LUMI

Do not change `EBU_USER_PREFIX` when a LUMI module is loaded
However, doing a `module --force unlod LUMI` first and then changing the value of EBU_USER_PREFIX and then reloading a LUMI module will work.

```
eb --show-config
eb PyTorch-2.1.0-rocm-5.6.1-python-3.10-singularity-20231123.eb
```

check loaded modules `module list`


## Usage and Interactive mode
Load and unload modules:
```
export EBU_USER_PREFIX=/scratch/project_$number$/EasyBuild

module load LUMI partition/G EasyBuild-user
module load PyTorch/2.1.0-rocm-5.6.1-python-3.10-singularity-20231123


module unload EasyBuild-user/LUMI
module unload EasyBuild/4.6.0  
```

Then run the following to get into interactive mode in python
```
srun --partition=dev-g --account=$account_id$ --gpus=1 --time=1:00:00 --pty singularity exec $SIF bash
```

then pip install

```
$WITH_CONDA
conda create -n v2t python=3.10
conda activate v2t

pip install -r requirements.txt

python
import nltk
nltk.download("punkt")
```

