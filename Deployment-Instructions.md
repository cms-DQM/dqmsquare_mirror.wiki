# CMSWEB kubernetes

## Prerequisites

- An LXPLUS session.
- Access to the `dqm` CMSWEB kubernetes namespace (contact CMSWEB operators).
- Subscription to the [Cloud Service](https://clouddocs.web.cern.ch/tutorial_using_a_browser/subscribe_to_the_cloud_service.html).
- [The `users_config` repository](https://gitlab.cern.ch/cmsweb-k8s/users_config) cloned into your LXPLUS home folder. It contains CMSWEB kubernetes clusters configurations, so that you can connect to the clusters from the commandline. You will need to contact CMSWEB administrators to be given access.
- [The `CMSKubernetes` repository](https://github.com/dmwm/CMSKubernetes/) also cloned into your LXPLUS home folder. It contains the kubernetes `Service` definition for DQM^2 Mirror, among other things. 
- [The `dqmsquare_mirror` repository](https://github.com/cms-DQM/dqmsquare_mirror) also cloned into your LXPLUS home folder, so that you can use some of the kubernetes configuration files that exist there.

## Example for the `test4` (DQM) cluster
1. **On your own computer,** build the image:
    1. `cd` into the base directory of your clone of the DQM square mirror source code.
    2. `sudo docker login registry.cern.ch`. You can find your login secret by going to [the registry](https://registry.cern.ch), clicking on your profile and copying the CLI Secret.
    3. `sudo docker build --network=host -t registry.cern.ch/cmsweb/dqmsquare_mirror:<version tag> .`
    4. `sudo docker push registry.cern.ch/cmsweb/dqmsquare_mirror:<version tag>`
    5. Note the SHA256 digest when the push is successful (`sha256:<alphanumeric string>`).
1. **On LXPLUS,** deploy:
    1. Get an openstack token and configure `kubectl` with the appropriate file:
    ```bash
    export OS_TOKEN=$(openstack token issue -c id -f value)
    export KUBECONFIG=$PWD/users_config/config.test4/config.cmsweb-test4
    ```
    2. Edit the file that defines the k8s service, `CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml`: 
        1. `spec`->`template`->`spec`->`containers`->`image` to be `registry.cern.ch/cmsweb/dqmsquare_mirror@sha256:<alphanumeric string>`. This will tell the Service which image to use.
    3. _[Only needed on first deployment]_ Edit the file `CMSKubernetes/kubernetes/cmsweb/storages/cinder-storage-dqmgui.yaml` to configure the PVC (Persistent Volume Claim):
        1. Under `kind: StorageClass`:
            1. `metadata`->`name: standard`
            2. `metadata`->`namespace: dqmgui`
        2. Under `kind: PersistentVolumeClaim`:
            1. `metadata`->`name: dqmgui`
            2. Remove any `cpio1` related entry under `metadata`->`annotations`.
            3. `spec`->`storageClassName: standard`
            4. `spec`->`resources`->`requests`->`storage: 20Gi` Should be enough.
    4. _[Only needed on first deployment]_ Claim the PVC using the `cinder-storage-dqmgui.yaml` file by running `kubectl apply -f CMSKubernetes/kubernetes/cmsweb/storages/cinder-storage-dqmgui.yaml`
    5. _[Only needed on first deployment, or when changing a value in the secret]_ Copy [`k8_secret.yaml`](https://github.com/cms-DQM/dqmsquare_mirror/blob/dev/k8_secret.yaml) to your home directory. Edit the values accordingly. The kubernetes cluster will need the values to be encrypted with `base64`, so, to avoid having to do it by hand, encrypt them following the procedure below:
        1. Use the [`k8_encrypt_secret.sh`](https://github.com/cms-DQM/dqmsquare_mirror/blob/dev/k8_encrypt_secret.sh) script to encrypt the values in `k8_secret.yaml`: `bash dqmsquare_mirror/k8_encrypt_secret.yaml $PWD/<input file> $PWD/<encrypted output file>`
        2. Delete, if any, existing secrets: `kubectl delete -f <encrypted output file>` (This will look for a secret of the appropriate name in the cluster and delete it; it will not delete the secrets file itself).
        3. Apply the encrypted output file to the cluster: `kubectl apply -f <encrypted output file>`.  
    6. Check, with `kubectl get pods -n dqm | grep dqm-square-mirror`, if there are any running pods. If yes, delete the existing service by running: `kubectl delete -f CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml`
    7. Run the service deployment by running `kubectl apply -f CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml`. The service should now be deployed on https://cmsweb-test4.cern.ch/dqm/dqm-square/.
    

    