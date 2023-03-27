The vAccel Framework installation and first examples are available as a set of lab exercises.

For the ZCU104 board, labs one to three must be done in order to install the framework and first examples.


These labs are the same ones available on the vAccel GitHub, and the instructions must be followed without any modifications, observing that:
* LAB 2: You must include these lines at the beginning of the file "vaccel.c":

```#include <error.h>```\
```#include <ops/vaccel_ops.h>```

* LAB 3-A: You don't need to clone the reference code if you went through LABs 1 and 2.

* LAB 3-B: During the installation of OpenCL, if it asks to restart some services, just click on "OK"

* LAB 3-C: XRT error message. This happens until you install the Xilinx Hardware Platform (see xxxxxxxx)

Here is the GitHub link:

https://github.com/nubificus/vaccel-tutorials  



### LAB 4 Targetting ARM Processors

Lab 4 on the vAccel website targets an x86 machine. The modified instructions for running the examples on the ZCU104 can be seen on the following paragraphs.

The first step is to define a network interface that will be used to transfer files between the host and the VM:

```sudo ip tuntap add dev tapTestFc mode tap```\
```sudo ip addr add dev tapTestFc 172.42.0.1/24```\
```sudo ip link set dev tapTestFc up```

Then, the firecracker binary and 

mkdir frcrk_5.0
cd frcrk_5.0
wget https://github.com/cloudkernels/vaccel/releases/download/v0.5.0/vaccel_aarch64_Release.tar.gz

copy rootfs.img available here to ~/frcrk_5.0/share



Run Firecracker
sudo VACCEL_DEBUG_LEVEL=4 VACCEL_BACKENDS=/home/ubuntu/vaccel-tutorial-code/vaccelrt/build/plugins/exec/libvaccel-exec.so LD_LIBRARY_PATH=/home/ubuntu/vaccel-tutorial-code/vaccelrt/build/src/ ./bin/firecracker --api-sock fc.sock --config-file ./share/config_vsock.json --seccomp-level 0



get the agent binary:
wget https://s3.nbfc.io/nbfc-assets/github/vaccelrt/agent/main/aarch64/release/vaccelrt-agent
chmod +x vaccelrt-agent

Host:
sudo rm /tmp/vaccel.sock_2048 
sudo rm /tmp/vaccel.sock 

export VACCEL_BACKENDS=/home/ubuntu/vaccel-tutorial-code/vaccelrt/build/plugins/noop/libvaccel-noop.so
export LD_LIBRARY_PATH=/home/ubuntu/frcrk_5.0/lib:$LD_LIBRARY_PATH
export VACCEL_AGENT_ENDPOINT=unix:///tmp/vaccel.sock_2048
./vaccelrt-agent -a $VACCEL_AGENT_ENDPOINT



guest:
sudo rm /tmp/vaccel.sock 
sudo rm fc.sock
LD_LIBRARY_PATH=. VACCEL_DEBUG_LEVEL=4 VACCEL_BACKENDS=/opt/vaccel/lib/libvaccel-vsock.so ./wrapper-args-vaccel