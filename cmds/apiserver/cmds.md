## Hit APIServer

```bash
curl -sk --cert /etc/kubernetes/pki/apiserver-kubelet-client.crt --key /etc/kubernetes/pki/apiserver-kubelet-client.key "https://127.0.0.1:6443/readyz?verbose"
```

---

## See etcd servers on apiserver

```bash
grep -E "etcd-servers" /etc/kubernetes/manifests/kube-apiserver.yaml;
```
