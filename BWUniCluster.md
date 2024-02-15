To work on the BWUniCluster through SSH the following steps must be performed.

#  Create a workspace on BWUniCluster

Docs: https://wiki.bwhpc.de/e/Workspace

# Clone Git Repository

`git clone https://github.com/yourusername/yourrepository.git /path/to/workspace/yourrepository`

# Create a Docker Image

This can be done manually and pushed to a personal image registry e.g. on Docker.

In this repository the branch uni-cluster has a Github Actions Pipeline which on push to the branch creates a Docker Image and pushes the image to a private image repository.

# Import Docker Image with Enroot

1. Example: `enroot import docker://alpine`

Replace `docker://alpine` with your own docker repository image url.

2. Create a container named "nvidia+pytorch+21.04-py3" by unpacking the .sqsh-file.

`enroot create --name nvidia+pytorch+21.04-py3 nvidia+pytorch+21.04-py3.sqsh`

Docs: https://wiki.bwhpc.de/e/BwUniCluster2.0/Containers#Starting_a_container

# Use SLURM to request ressources from UniCluster

Start an interactive session:

`salloc -p partition --gres=gpu:number-gpu -t time`

Docs: https://wiki.bwhpc.de/e/BwUniCluster2.0/Batch_Queues

# Start Container and Mount Workspace

Ensure that you are in your workspace directory (e.g. by `cd $(ws_find hubsim)`).

`enroot start --mount $(pwd):/app --rw hubsim bash`

This will mount the current workspace directory to the /app folder in the docker container. Any files are accessible in the docker container from there and persisted on the workspace folder.

# Multiple Sessions

Run multiple sessions on cluster node with the following commands.

Slurm: `srun --jobid=xxxxx --pty /bin/bash`

Your jobid is given to you upon allocation. Alternatively get it by running: `squeue`.

If you haven't started your enroot container yet, start it as usual in the first session.

Enter the container from your second session: `enroot exec -- PID bash` 

Get PID from `enroot list --fancy`