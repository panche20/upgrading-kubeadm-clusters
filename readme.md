# Upgrading kubeadm clusters

This repo explains how to upgrade Kubernetes cluster created with kubeadm from version 1.33 to 1.34.

For quick ref: my cluster is as below:

<img width="331" height="95" alt="image" src="https://github.com/user-attachments/assets/5f4d2423-bd0e-431d-a751-937270e285fd" />


### Step 1 : Update new package repo hosted at pkgs.k8s.io

On all the nodes, run cat /etc/apt/sources.list.d/kubernetes.list - This would give output as below:

```
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /

# Now, edit this file & change version to 1.34

sudo vim /etc/apt/sources.list.d/kubernetes.list
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /

# Note you should the change the version for control-plane and worker nodes(all the nodes in your cluster)
```

### Step 2 : Determine which version to upgrade to

```
# Find the latest 1.34 version in the list.
# It should look like 1.34.x-*, where x is the latest patch.
sudo apt update
sudo apt-cache madison kubeadm
```

### Step 3: Upgrading control plane nodes

The upgrade procedure on control plane nodes should be executed one node at a time. 
Pick a control plane node that you wish to upgrade first. 
It must have the /etc/kubernetes/admin.conf file
```
# 1 - Upgrade kubeadm:

# replace x in 1.34.x-* with the latest patch version
sudo apt-mark unhold kubeadm && \
sudo apt-get update && sudo apt-get install -y kubeadm='1.34.1-1.1' && \
sudo apt-mark hold kubeadm

# 2 - Verify that the download works and has the expected version:
kubeadm version

# 3 - Verify the upgrade plan:
sudo kubeadm upgrade plan

# 4 - Choose a version to upgrade to, and run the appropriate command. For example:
# replace x with the patch version you picked for this upgrade
sudo kubeadm upgrade apply v1.34.0

# Once the command finishes you should see:
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.34.x". Enjoy!

[upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.
```

### Step 4 : Drain the node

Prepare the node for maintenance by marking it unschedulable and evicting the workloads:
```
# replace <node-to-drain> with the name of your node you are draining
kubectl drain master --ignore-daemonsets
```
