Supporting GPU computation with SABER (and docker more generally) requires some additional configuration to make sure the correct GPU libraries and environment variables are available. This page documents how to set up an EC2 instance to work with SABER and GPUs.

1. Create a new EC2 Ubuntu instance with the Deep Learning AMI (Ubuntu)
2. Connect to your instance (ssh with the user 'Ubuntu', the IP address from AWS, and the PEM certificate you generated during step 1). 
<>3. Run the included AMI instance shell script.
4. `sudo apt-get update && sudo apt-get upgrade`
4. Check to see if NVIDIA drivers are present run `which nvcc` if not run `sudo apt-get install -y cuda-9-1 nvidia-cuda-toolkit`
4. Make the default docker runtime nvidia (required by CWL unfortunately) by editing /etc/docker/daemon.json with
```
{
    "default-runtime": "nvidia",
    "runtimes": {
        "nvidia": {
            "path": "nvidia-container-runtime",
            "runtimeArgs": []
        }
    }
}
```
4. Restart
5. Ensure docker is installed successfully (docker image list) if not, go here: https://docs.docker.com/install/linux/docker-ce/ubuntu/. Check that the nvidia-docker command has properly installed, to enable gpu support. If not, go here: https://github.com/NVIDIA/nvidia-docker 
8. Make sure a symbolic link exists for the nvidia libraries. check 
```cat /etc/ld.so.conf.d/nvidia.conf```
for a path like /usr/lib/nvidia-390. If not, you will need to edit this file to include one of the valid nvidia libraries in /user/lib

10. Test that this is working using docker run --runtime=nvidia --rm nvidia/cuda:7.5-devel nvidia-smi
11. Test your container! An example of a Theano/Keras container can be found in saber/xbrain/unets