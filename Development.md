These are a collection of notes that can be useful when debugging and cutting a new release.

- `nvidia-smi` This prints info on the current status of cuda and the gpus. It also prints out the current cuda driver version.
- https://developer.nvidia.com/rdp/cudnn-archive contains an archive of all prior cuda releases
- https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#package-manager-rhel-install cudnn install instructions
- https://developer.download.nvidia.com/compute/cuda/repos/rhel7/x86_64/ rpms made available by the cuda rhel7 repo
- https://gitlab.com/nvidia/container-images/cuda/-/blob/master/dist/8.0/centos7-x86_64/runtime/cudnn7/Dockerfile tarball install example

# Testing with ffmpeg:
`docker run --rm -it --network=host --gpus=all --env NVIDIA_DRIVER_CAPABILITIES=all 'docker.io/radiasoft/jupyter-nvidia:20210726.182555' /bin/bash`<br/>
`wget -O input.mp4 https://archive.org/download/SampleVideo1280x7205mb/SampleVideo_1280x720_5mb.mp4`<br/>
`ffmpeg -y -vsync 0 -hwaccel cuda -hwaccel_output_format cuda -i input.mp4 -c:a copy -c:v h264_nvenc -b:v 5M output.mp4`<br/>

# Testing using cuda samples:
## Add to the install
```bash
build_yum install cuda-samples-11-1-11.1.74-1.x86_64l
cp -r /usr/local/cuda-11.1/nvvm/libnvvm-samples /home/vagrant
chown -R vagrant /home/vagrant/libnvvm-samples
```
## Then run
`docker run --rm -it --network=host --user=root --gpus=all --env NVIDIA_DRIVER_CAPABILITIES=all 'docker.io/radiasoft/jupyter-nvidia:20210726.182555' /bin/bash`<br/>
Look at the README.txt in /home/vagrant/libnnvvm-samples for instructions on running the sample