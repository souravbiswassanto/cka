## See etcd servers on apiserver

```bash
grep -E "etcd-servers" /etc/kubernetes/manifests/kube-apiserver.yaml;
```

---

## Etcd bootstrap cmd

```console
root@bank-01:/home/ubuntu# pgrep -a etcd
1271 /usr/local/bin/etcd --name=hub-a --data-dir=/var/lib/etcd --listen-client-urls=https://127.0.0.1:2379,https://10.2.1.161:2379 --advertise-client-urls=https://10.2.1.161:2379 --listen-peer-urls=https://10.2.1.161:2380 --initial-advertise-peer-urls=https://10.2.1.161:2380 --initial-cluster=hub-a=https://10.2.1.161:2380,hub-b=https://10.2.1.162:2380,etcd-w=https://10.2.0.239:2380 --initial-cluster-state=existing --initial-cluster-token=dcdr-hub-etcd --listen-metrics-urls=http://127.0.0.1:2381 --client-cert-auth=true --trusted-ca-file=/etc/etcd/pki/ca.crt --cert-file=/etc/etcd/pki/server.crt --key-file=/etc/etcd/pki/server.key --peer-client-cert-auth=true --peer-trusted-ca-file=/etc/etcd/pki/ca.crt --peer-cert-file=/etc/etcd/pki/peer.crt --peer-key-file=/etc/etcd/pki/peer.key --heartbeat-interval=100 --election-timeout=1000
```

---

## See etcd details

```bash
C="--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.161:2379,https://10.2.1.162:2379,https://10.2.0.239:2379 endpoint status -w table --command-timeout=5s; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.162:2379 member list -w table; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.161:2379 member list -w table
```

```text
{
  "level": "warn",
  "ts": "2026-12-24T06:45:45.284305Z",
  "caller": "flags/flag.go:94",
  "msg": "unrecognized environment variable",
  "environment-variable": "ETCDCTL_API=3"
}
┌─────────────────────────┬──────────────────┬─────────┬─────────────────┬─────────┬────────┬───────────────────────┬────────┬───────────┬────────────┬───────────┬────────────┬────────────────────┬────────┬──────────────────────────┬───────────────────┐
│        ENDPOINT         │        ID        │ VERSION │ STORAGE VERSION │ DB SIZE │ IN USE │ PERCENTAGE NOT IN USE │ QUOTA  │ IS LEADER │ IS LEARNER │ RAFT TERM │ RAFT INDEX │ RAFT APPLIED INDEX │ ERRORS │ DOWNGRADE TARGET VERSION │ DOWNGRADE ENABLED │
├─────────────────────────┼──────────────────┼─────────┼─────────────────┼─────────┼────────┼───────────────────────┼────────┼───────────┼────────────┼───────────┼────────────┼────────────────────┼────────┼──────────────────────────┼───────────────────┤
│ https://10.2.1.161:2379 │ 11159005e036bddd │   3.7.2 │           3.7.0 │  339 MB │ 114 MB │                   67% │ 2.1 GB │     false │      false │       735 │  119567425 │          119567425 │        │                          │             false │
│ https://10.2.1.162:2379 │ 50a8c7f04bb4b032 │   3.7.2 │           3.7.0 │  339 MB │ 115 MB │                   67% │ 2.1 GB │      true │      false │       735 │  119567425 │          119567425 │        │                          │             false │
│ https://10.2.0.239:2379 │ 81ab7f316ba60954 │   3.7.2 │           3.7.0 │  339 MB │  67 MB │                   81% │ 2.1 GB │     false │      false │       735 │  119567425 │          119567425 │        │                          │             false │
└─────────────────────────┴──────────────────┴─────────┴─────────────────┴─────────┴────────┴───────────────────────┴────────┴───────────┴────────────┴───────────┴────────────┴────────────────────┴────────┴──────────────────────────┴───────────────────┘
{
  "level": "warn",
  "ts": "2026-12-24T06:45:45.364468Z",
  "caller": "flags/flag.go:94",
  "msg": "unrecognized environment variable",
  "environment-variable": "ETCDCTL_API=3"
}
┌──────────────────┬─────────┬────────┬─────────────────────────┬─────────────────────────┬────────────┐
│        ID        │ STATUS  │  NAME  │       PEER ADDRS        │      CLIENT ADDRS       │ IS LEARNER │
├──────────────────┼─────────┼────────┼─────────────────────────┼─────────────────────────┼────────────┤
│ 11159005e036bddd │ started │  hub-a │ https://10.2.1.161:2380 │ https://10.2.1.161:2379 │      false │
│ 50a8c7f04bb4b032 │ started │  hub-b │ https://10.2.1.162:2380 │ https://10.2.1.162:2379 │      false │
│ 81ab7f316ba60954 │ started │ etcd-w │ https://10.2.0.239:2380 │ https://10.2.0.239:2379 │      false │
└──────────────────┴─────────┴────────┴─────────────────────────┴─────────────────────────┴────────────┘
┌──────────────────┬─────────┬────────┬─────────────────────────┬─────────────────────────┬────────────┐
│        ID        │ STATUS  │  NAME  │       PEER ADDRS        │      CLIENT ADDRS       │ IS LEARNER │
├──────────────────┼─────────┼────────┼─────────────────────────┼─────────────────────────┼────────────┤
│ 11159005e036bddd │ started │  hub-a │ https://10.2.1.161:2380 │ https://10.2.1.161:2379 │      false │
│ 50a8c7f04bb4b032 │ started │  hub-b │ https://10.2.1.162:2380 │ https://10.2.1.162:2379 │      false │
│ 81ab7f316ba60954 │ started │ etcd-w │ https://10.2.0.239:2380 │ https://10.2.0.239:2379 │      false │
└──────────────────┴─────────┴────────┴─────────────────────────┴─────────────────────────┴────────────┘
{
  "level": "warn",
  "ts": "2026-12-24T06:45:45.407501Z",
  "caller": "flags/flag.go:94",
  "msg": "unrecognized environment variable",
  "environment-variable": "ETCDCTL_API=3"
}
```

---

## Fix one etcd data corrupted

### Part 1: How to tell which etcd member is corrupted

#### The rule

In etcd, "correct" means "agrees with the raft majority", not "matches what's really happening on the nodes". Every member applies the same raft log in the same order, so healthy members must end up with identical data at the same revision. If one member's data differs, it's the odd one out. You restore it from the majority, never the other way round.

That's why etcd-w is the broken one, even though its copy of the pod ("Running") matched reality yesterday. It only had that copy because it accepted writes the majority rejected. Once etcd is consistent again, the kubelet re-reports the real pod state.

#### Three tests (all read-only)

**Test 1: same raft index, but different data revisions?**

`endpoint status` shows all three at raft index 124440185. But etcd-w's data revision is behind (yesterday: 112.39M vs 113.03M). Same log position with a different data clock means etcd-w applied the log differently.

**Test 2: hash the whole keyspace at one fixed revision.** This is the decisive test. I just ran it:

```text
hub-a  10.2.1.161  hash 3486754242
hub-b  10.2.1.162  hash 3486754242   ← identical
etcd-w 10.2.0.239  "required revision is a future revision"
```

hub-a and hub-b are byte-for-byte identical. etcd-w hasn't even reached that revision. (Yesterday's `hashkv` without `--rev` compared different revisions, so it proved nothing.)

**Test 3: spot-check individual keys and count keys**

```text
key count:                     hub-a 14493 | hub-b 14493 | etcd-w 14531  (38 extra keys)
grafana pod mod_revision:      115815345   | 115815345   | 112189132
kubedb ops-manager mod_rev:    113079731   | 113079731   | 112398626
```

hub-a and hub-b agree every time and etcd-w doesn't. The 38 extra keys are most likely objects that were deleted everywhere else but still exist on etcd-w.

(The cert-manager-webhook pod I looked at yesterday is now gone from all three members, so it was replaced overnight. That's why I sampled other pods.)

Verdict: hub-a and hub-b are correct. etcd-w (10.2.0.239) is corrupted.

### Part 2: Runbook, with the machine for each step

Machines: hub-a = 10.2.1.161, hub-b = 10.2.1.162, etcd-w = 10.2.0.239.
Run the etcdctl steps on hub-b. I've confirmed the client certs and etcdctl/etcdutl are there.

#### Step 0: helper variables (on hub-b, in every new shell)

```bash
C="--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"
A=https://10.2.1.161:2379; B=https://10.2.1.162:2379; W=https://10.2.0.239:2379
```

#### Step 1: diagnose (on hub-b) — same commands I used above

```bash
sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table
REV=$(sudo etcdctl $C --endpoints=$A endpoint status -w json | python3 -c 'import json,sys;print(json.load(sys.stdin)[0]["Status"]["header"]["revision"]-50)')
for E in $A $B $W; do sudo etcdctl $C --endpoints=$E endpoint hashkv --rev=$REV -w table; done
for E in $A $B $W; do echo "$E $(sudo etcdctl $C --endpoints=$E get / --prefix --keys-only | grep -c .)"; done
```

#### Step 2: back up from a good member (on hub-b)

```bash
sudo etcdctl $C --endpoints=$B snapshot save /root/etcd-before-fix-$(date +%F).db
sudo etcdutl snapshot status /root/etcd-before-fix-$(date +%F).db -w table
```

#### Step 3: make sure the leader is a good member (on hub-b)

hub-b is the leader right now, so this is fine. If etcd-w ever is, move leadership away first:

```bash
sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table          # check IS LEADER
# only if etcd-w is leader:
sudo etcdctl $C --endpoints=$W move-leader 50a8c7f04bb4b032             # 50a8... = hub-b's member ID
```

#### Step 4: stop etcd on the bad member (on etcd-w)

```bash
sudo systemctl stop etcd
```

⚠️ From here until Step 8, only 2 members are running and there is zero fault tolerance. Don't touch hub-a or hub-b during this window, and keep it short.

#### Step 5: remove etcd-w from the cluster (on hub-b)

```bash
sudo etcdctl $C --endpoints=$A,$B member remove 81ab7f316ba60954
sudo etcdctl $C --endpoints=$A,$B member list -w table                 # should list only hub-a and hub-b
```

#### Step 6: move the corrupted data aside (on etcd-w)

Don't delete it; keep it for forensics.

```bash
sudo mv /var/lib/etcd /var/lib/etcd.corrupt-$(date +%F)
```

#### Step 7: re-add etcd-w as a learner (on hub-b)

A learner copies data from the leader but doesn't vote, so it can't affect quorum while it's still catching up.

```bash
sudo etcdctl $C --endpoints=$A,$B member add etcd-w --learner --peer-urls=https://10.2.0.239:2380
# note the new member ID it prints
```

#### Step 8: start etcd-w as a member of the existing cluster (on etcd-w)

Its unit file currently says `--initial-cluster-state=new`. That flag is only read when the data dir is empty, which is why it never mattered before. It matters now: left as new, etcd-w would try to start a fresh cluster of its own.

```bash
UNIT=$(systemctl show -p FragmentPath --value etcd); echo $UNIT
sudo sed -i 's/--initial-cluster-state=new/--initial-cluster-state=existing/' "$UNIT"
grep initial-cluster-state "$UNIT"                                     # check it now says existing
sudo systemctl daemon-reload
sudo systemctl start etcd
sudo journalctl -u etcd -f        # look for messages about receiving a snapshot from the leader; Ctrl-C when it settles
```

#### Step 9: promote the learner once it has caught up (on hub-b)

```bash
sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table          # wait until etcd-w's revision ≈ the others'
sudo etcdctl $C --endpoints=$A,$B member promote <NEW_ID_FROM_STEP_7>
```

If you promote too early, etcd refuses with "learner not in sync with leader". It's safe to just retry later.

#### Step 10: verify all three agree (on hub-b)

Repeat Step 1. You want the same hash on all three at one fixed revision, and the same key count.

#### Step 11: clear the API server cache (on hub-b, then hub-a)

hub-b's API server cached etcd-w's version of the data. Restart it by moving its static pod manifest out and back:

```bash
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 20 && sudo mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
```

Do the same on hub-a, but only after hub-b's API server is Ready again. hub-a may also have cached some of etcd-w's data, and restarting them one at a time keeps the API available.

#### Step 12: have the kubelet re-report pod status (on hub-b)

```bash
sudo systemctl restart kubelet
```

#### Step 13: check from your laptop

```bash
export KUBECONFIG=/home/saurov/dcdr-hub/hub.kubeconfig
kubectl get pods -A -o wide --field-selector spec.nodeName=hub-b | grep -E 'Unknown|Terminating'   # should print nothing
```

#### Step 14: turn on corruption detection (on all three, one member at a time)

I checked `etcd --help` on this version (3.7.2). The flags I gave you yesterday (`--experimental-…`) are wrong for it. The real ones are a feature gate plus a periodic check. Add these two lines to ExecStart in each unit file:

```ini
  --feature-gates=InitialCorruptCheck=true \
  --corrupt-check-time=5m \
```

Then run `sudo systemctl daemon-reload && sudo systemctl restart etcd` on one member at a time. Before moving to the next, confirm with `endpoint health` from hub-b that it's healthy again. With these flags, a member that drifts raises a CORRUPT alarm (`etcdctl alarm list`) instead of failing silently for days.

So far I've only run read-only checks; nothing on the cluster has changed. Steps 4–12 change the etcd membership and restart control-plane components. I can run them with you step by step if you'd like.

---

## Restore from a snapshot

Your snapshot is valid. I checked it on hub-b:

```text
/root/etcd-before-fix-2026-12-26.db   revision 118610513   16025 keys   342 MB   hash 5b9b08bc
```

(There's also an old one, `etcd-snap-2026-11-23-1001.db`, at revision 29M. It's a month stale; don't restore from it by mistake.)

### How a restore works

1. A restore builds a brand-new etcd cluster from the file. You get new member IDs and a new cluster ID. You can't restore one member and let the others "catch up": every member restores from the same file.
2. Everything written after the snapshot is lost. Kubernetes then reconciles: controllers recreate pods and kubelets kill containers the API no longer knows about. Expect some churn.
3. Stop every API server first. Otherwise they keep writing to etcd while you restore, and keep serving cached data from the old cluster afterwards.
4. Restore into a new directory and keep the old one until you're sure.

### Your current setup

```text
┌──────────────────┬────────────┬─────────────┬───────────────────┐
│     Machine      │     IP     │ etcd --name │     data dir      │
├──────────────────┼────────────┼─────────────┼───────────────────┤
│ hub-a (bank-01)  │ 10.2.1.161 │ hub-a       │ /var/lib/etcd     │
├──────────────────┼────────────┼─────────────┼───────────────────┤
│ hub-b (bank-02)  │ 10.2.1.162 │ hub-b       │ /var/lib/etcd-hub │
├──────────────────┼────────────┼─────────────┼───────────────────┤
│ etcd-w (dc-dr-0) │ 10.2.0.239 │ etcd-w      │ /var/lib/etcd     │
└──────────────────┴────────────┴─────────────┴───────────────────┘
```

API servers run on hub-a and hub-b only (etcd-w has none). etcdutl is installed on all three.

### Restore runbook (3-member cluster)

#### Step 1: copy the same snapshot to all three machines

On hub-b:

```bash
sudo cp /root/etcd-before-fix-2026-12-26.db /home/ubuntu/snap.db && sudo chown ubuntu /home/ubuntu/snap.db
scp /home/ubuntu/snap.db ubuntu@10.2.1.161:/home/ubuntu/snap.db
scp /home/ubuntu/snap.db ubuntu@10.2.0.239:/home/ubuntu/snap.db
```

If hub-b can't SSH to the others, copy it via your laptop instead (scp down, then scp up).

On all three: the checksums must match exactly.

```bash
sha256sum /home/ubuntu/snap.db
```

#### Step 2: stop both API servers (on hub-a and hub-b)

```bash
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/
# wait until it is gone:
sudo crictl ps --name kube-apiserver
```

#### Step 3: stop etcd (on all three)

```bash
sudo systemctl stop etcd
```

#### Step 4: restore (on each machine, with its own name and IP)

The `--initial-cluster` line is the same everywhere. `--name` and `--initial-advertise-peer-urls` differ per machine. Use a new token so no member of the old cluster can accidentally rejoin the restored one.

On hub-a:

```bash
sudo etcdutl snapshot restore /home/ubuntu/snap.db \
  --name hub-a \
  --initial-advertise-peer-urls https://10.2.1.161:2380 \
  --initial-cluster hub-a=https://10.2.1.161:2380,hub-b=https://10.2.1.162:2380,etcd-w=https://10.2.0.239:2380 \
  --initial-cluster-token dcdr-hub-etcd-restore-1 \
  --data-dir /var/lib/etcd-restore
```

On hub-b:

```bash
sudo etcdutl snapshot restore /home/ubuntu/snap.db \
  --name hub-b \
  --initial-advertise-peer-urls https://10.2.1.162:2380 \
  --initial-cluster hub-a=https://10.2.1.161:2380,hub-b=https://10.2.1.162:2380,etcd-w=https://10.2.0.239:2380 \
  --initial-cluster-token dcdr-hub-etcd-restore-1 \
  --data-dir /var/lib/etcd-restore
```
On etcd-w:

```bash
sudo etcdutl snapshot restore /home/ubuntu/snap.db \
  --name etcd-w \
  --initial-advertise-peer-urls https://10.2.0.239:2380 \
  --initial-cluster hub-a=https://10.2.1.161:2380,hub-b=https://10.2.1.162:2380,etcd-w=https://10.2.0.239:2380 \
  --initial-cluster-token dcdr-hub-etcd-restore-1 \
  --data-dir /var/lib/etcd-restore
```

#### Step 5: put the restored data where the unit file expects it

Swap the directories so the unit's `--data-dir` doesn't need editing. Update the token in the unit file too, so it matches what's actually in the data.

On hub-a and etcd-w:

```bash
sudo mv /var/lib/etcd /var/lib/etcd.pre-restore-$(date +%F)
sudo mv /var/lib/etcd-restore /var/lib/etcd
```

On hub-b (its data dir has a different name):

```bash
sudo mv /var/lib/etcd-hub /var/lib/etcd-hub.pre-restore-$(date +%F)
sudo mv /var/lib/etcd-restore /var/lib/etcd-hub
```

On all three:

```bash
UNIT=$(systemctl show -p FragmentPath --value etcd)
sudo sed -i 's/--initial-cluster-token=dcdr-hub-etcd /--initial-cluster-token=dcdr-hub-etcd-restore-1 /' "$UNIT"
grep -E 'initial-cluster-token|User=' "$UNIT"
sudo systemctl daemon-reload
```

If the unit runs as a non-root user (`User=etcd`), also run `sudo chown -R etcd:etcd <data-dir>`.

#### Step 6: start etcd (on all three, within about a minute of each other)

```bash
sudo systemctl start etcd
```

The first member to start waits until a second one is up and they have quorum, so don't panic if it just logs and waits.

#### Step 7: verify (on hub-b)

```bash
C="--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"
EP=https://10.2.1.161:2379,https://10.2.1.162:2379,https://10.2.0.239:2379
sudo etcdctl $C --endpoints=$EP member list -w table      # new member IDs, all "started"
sudo etcdctl $C --endpoints=$EP endpoint status -w table  # one leader, same revision everywhere
sudo etcdctl $C --endpoints=$EP endpoint hashkv -w table  # same hash on all three
```

#### Step 8: bring Kubernetes back

On hub-b, then on hub-a:

```bash
sudo mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
```

On hub-a and hub-b: restart the other control-plane components and the kubelet, so nothing keeps acting on cached data from before the restore.

```bash
sudo mv /etc/kubernetes/manifests/kube-controller-manager.yaml /root/ && sudo mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/
sleep 20
sudo mv /root/kube-controller-manager.yaml /root/kube-scheduler.yaml /etc/kubernetes/manifests/
sudo systemctl restart kubelet
```

#### Step 9: check from your laptop

```bash
export KUBECONFIG=/home/saurov/dcdr-hub/hub.kubeconfig
kubectl get nodes
kubectl get pods -A | grep -vE 'Running|Completed'
```

### If something goes wrong

The old data is still in the `*.pre-restore-*` directories. Stop etcd on all three, move each old directory back to its original name, revert the token in the unit file, and start etcd again.

### The CKA exam version (single node, kubeadm)

On the exam, etcd usually runs as a static pod (`/etc/kubernetes/manifests/etcd.yaml`) on one control-plane node, which makes it simpler:

```bash
# 1. backup (cert paths: read them from etcd.yaml)
ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/snap.db

# 2. restore into a NEW directory
etcdutl snapshot restore /opt/snap.db --data-dir /var/lib/etcd-from-backup
#   (older exam images: ETCDCTL_API=3 etcdctl snapshot restore ... works the same way)
```

**3.** Point the static pod at it: in `/etc/kubernetes/manifests/etcd.yaml`, change the `hostPath.path` of the `etcd-data` volume:

```yaml
volumes:
  - name: etcd-data
    hostPath:
      path: /var/lib/etcd-from-backup   # changed from /var/lib/etcd
      type: DirectoryOrCreate
```

The kubelet sees the edit and recreates the etcd pod on its own.

```bash
# 4. wait for it to come back
watch crictl ps    # etcd, then kube-apiserver should return within 1-2 minutes
```

### Exam tips

- Get the cert paths from etcd.yaml (`--cert-file`, `--key-file`, `--trusted-ca-file`). Don't guess them.
- Restore to a new directory and change only the hostPath. Then you don't need to touch `--data-dir` inside the container.
- If the API server doesn't come back after a couple of minutes, check `crictl ps -a` and `crictl logs <etcd-container>`. kubectl won't work while etcd is down.

I haven't run any of these restore steps. A restore on this cluster would throw away everything written since 05:56 today. If you want to practise, a throwaway single-node kubeadm cluster is the better place.
