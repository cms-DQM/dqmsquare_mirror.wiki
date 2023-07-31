# FAQ and Quick Reference

## k8s
- Logs are in `/cinder/dqmsquare/log`. Contains `server.log` (web server), `robber1.log` (logs from `grabber.py` for production) and `robber2.log` (logs from `grabber.py` for playback machines).
- Code is in `/dqmsquare_mirror`.
- Useful aliases:
 ```bash
 alias ll='ls -alF --color=auto'
 alias k='kubectl'
 alias kpods="kubectl get pods -n dqm"
 alias kdpods="kubectl describe pods -n dqm"
 alias klogs="kubectl logs -n dqm -f"
 alias kpvc="kubectl get pvc -n dqm"
 alias kclusters="kubectl config get-clusters"
 alias kexec="kubectl exec -n dqm -it"  # To run: kexec <pod name> -- bash
 ```
- [LXPLUS8] To redeploy from the latest image:
    1. Build and push docker image to CERN registry. Note the sha256 digest.
    2. Clone [`CMSKubernetes`](https://github.com/dmwm/CMSKubernetes) in LXPLUS8. 
    3. Edit `CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml` and edit `spec->template->spec->containers->image` to something like `registry.cern.ch/cmsweb/dqmsquare_mirror@sha256:<sha256>`
    4. 
    ```bash
    kubectl delete -f CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml
    sleep 40
    kubectl apply -f CMSKubernetes/kubernetes/cmsweb/services/dqmsquare.yaml
    ```

