# Deployment Instructions

## CMSWEB kubernetes

### Prerequisites

- An LXPLUS8 session.
- Access to the `dqm` CMSWEB kubernetes namespace (contact CMSWEB operators).
- Subscription to the [Cloud Service](https://clouddocs.web.cern.ch/tutorial_using_a_browser/subscribe_to_the_cloud_service.html).
- [This repository](https://gitlab.cern.ch/cmsweb-k8s/users_config) cloned into your LXPLUS home folder.
- [This other repository](https://github.com/dmwm/CMSKubernetes/) also cloned into your LXPLUS home folder.

### Procedure for deploying on `test4` (DQM) cluster:
1. On your own computer:
    1. `sudo docker login registry.cern.ch`. You can find your login secret by going to [the registry](https://registry.cern.ch), clicking on your profile and copying the CLI Secret.
    2. `sudo docker build -t registry.cern.ch/cmsweb/dqmsquare_mirror:<version tag> dqmsquare_mirror`
    3. `sudo docker push registry.cern.ch/cmsweb/dqmsquare_mirror:<version tag>`
    4. Note the SHA256 digest when the push is successful.
1. On LXPLUS:
    1. 
        ```bash
        export OS_TOKEN=$(openstack token issue -c id -f value)
        export KUBECONFIG=$PWD/users_config/config.test4/config.cmsweb-test4
        ```
    2. TODO
    
TODOTODOTODOTODOTODOTODOTODO

    