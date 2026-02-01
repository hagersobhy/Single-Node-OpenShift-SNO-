
# Single Node OpenShift (SNO) Installation

This repository contains all necessary files and tools to deploy a Single Node OpenShift (SNO) cluster on a Linux host.


## ⚙️ Prerequisites

- Linux host (RHEL/CentOS 8 or similar recommended)

- CPU: 4 vCPUs minimum

- Memory: 16 GB RAM minimum

- Storage: 120 GB free disk space minimum

- Network access for container images

- Root or sudo privileges





## 🛠️ Installation Steps

#### 1. Extract OpenShift Client Tools
- openshift-install
- oc
``` ./oc version ```
```./openshift-install version ```
#### 2. Configure Installation
- configure DNS Record:
```
api.hagersno.bvs.domain.local         192.168.1.115
api-int.hagersno.bvs.domain.local     192.168.1.115
*.apps.hagersno.bvs.domain.local      192.168.1.115
master0.hagersno.bvs.domain.local     192.168.1.115
```
- Edit ``` install-config.yaml ``` and ``` agent-config.yaml ``` to match your environment (network, domain, pull secret, etc.)
- Create ISO: 
```
openshift-install agent create image
```
- Tracking installation: 
```
openshift-install agent wait-for bootstrap-complete
```
- Access the Cluster: 
``` 
export KUBECONFIG=<installation-directory>/auth/kubeconfig

```

## Verify cluster and get Console URL 

```
oc get nodes -w 
oc get co network
oc whoami --show-console
```


## 📚 References

[Single Node OpenShift Installation Guide](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html-single/installing_an_on-premise_cluster_with_the_agent-based_installer/index#installing-ocp-agent_installing-with-agent-basic)

## 🙋🏻 Author

- Hager Sobhy


