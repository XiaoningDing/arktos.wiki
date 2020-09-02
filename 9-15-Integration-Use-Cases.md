# Setup

1. Bring up a multi-node Arktos Cluster.
2. Install Arktos Network CRD:  "kubectl create -f ArktosNetwork.yaml"
3. Install Mizar CRD & operators: "kubectl create -f Mizar.yaml"

# Case #1: Default & Non-Default network

| Steps   |      Expected Result    | 
|----------|:-------------:|
| kubectl create tenant T1 |  A "default" network is created for T1, and its status becomes ready | 
| kubectl create -f demoNetwork.yaml --tenant T1 |  a "demo" network is created, and its status becomes ready | 

# Case #1: Pod Connectivity within a same network

| Steps   |      Expected Result    | 
|----------|:-------------:|
| kubectl create -f pod1.yaml |  pod1 is running, IP assigned | 
| kubectl create -f pod2.yaml with a different node selector |  pod2 is running, IP assigned, and able to communicate with pod1 |

