# FAQ and Quick Reference

## k8s deployment
- Where can I find the logs?
    - `/cinder/dqmsquare/log` contains: 
        1. `server.log` (web server)
        2. `robber1.log` (logs from `grabber.py` for production)
        3. `robber2.log` (logs from `grabber.py` for playback machines).
- Are logs persisting?
    - Yes, as the `/cinder/dqmsquare` claim is permanent storage, and is reused after redeployment. It's also where the Database is stored (TODO: Use DBoD instead!).
- Where is the source code?
    - It's in `/dqmsquare_mirror`.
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
  
  See [Deployment Instructions](../Deployment-Instructions).
- When running `kubectl delete -f CMSKubernetes/kubernetes/cmsweb/storages/cinder-storage-dqmgui.yaml` to delete the PVC, it just sits there??
    - Run `kubectl get pvc -n dqm` to get the pvc name and then run `kubectl patch pvc <pvc-name> -n dqm -p '{"metadata":{"finalizers":null}}'`