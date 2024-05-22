Setup `accelerate config`

1. interactive mode with the built image from container. 

`srun --pty --gres=gpu:a40:2 --time=10:00:00 singularity shell --writable --fakeroot pytorch_23.10`

2. `.local/bin/accelerate config`