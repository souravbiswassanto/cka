---
## See etcd servers on apiserver

grep -E "etcd-servers" /etc/kubernetes/manifests/kube-apiserver.yaml;
---

## Etcd bootstrap cmd

root@bank-01:/home/ubuntu# pgrep -a etcd
1271 /usr/local/bin/etcd --name=hub-a --data-dir=/var/lib/etcd --listen-client-urls=https://127.0.0.1:2379,https://10.2.1.161:2379 --advertise-client-urls=https://10.2.1.161:2379 --listen-peer-urls=https://10.2.1.161:2380 --initial-advertise-peer-urls=https://10.2.1.161:2380 --initial-cluster=hub-a=https://10.2.1.161:2380,hub-b=https://10.2.1.162:2380,etcd-w=https://10.2.0.239:2380 --initial-cluster-state=existing --initial-cluster-token=dcdr-hub-etcd --listen-metrics-urls=http://127.0.0.1:2381 --client-cert-auth=true --trusted-ca-file=/etc/etcd/pki/ca.crt --cert-file=/etc/etcd/pki/server.crt --key-file=/etc/etcd/pki/server.key --peer-client-cert-auth=true --peer-trusted-ca-file=/etc/etcd/pki/ca.crt --peer-cert-file=/etc/etcd/pki/peer.crt --peer-key-file=/etc/etcd/pki/peer.key --heartbeat-interval=100 --election-timeout=1000
---

## See etcd details

C="--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.161:2379,https://10.2.1.162:2379,https://10.2.0.239:2379 endpoint status -w table --command-timeout=5s; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.162:2379 member list -w table; sudo ETCDCTL_API=3 etcdctl $C --endpoints=https://10.2.1.161:2379 member list -w table'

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


---

## Fix one etcd data corroupted

Part 1: How to tell which etcd member is corrupted

The rule

In etcd, "correct" means "agrees with the raft majority", not "matches what's really happening on the nodes". Every member applies the same raft log in the same order, so healthy members must end up with identical data at the same revision. If one member's data differs, it's the odd one out. You restore it from the majority, never the other way round.

That's why etcd-w is the broken one, even though its copy of the pod ("Running") matched reality yesterday. It only had that copy because it accepted writes the majority rejected. Once etcd is consistent again, the kubelet re-reports the real pod state.

Three tests (all read-only)

Test 1: same raft index, but different data revisions?
endpoint status shows all three at raft index 124440185. But etcd-w's data revision is behind (yesterday: 112.39M vs 113.03M). Same log position with a different data clock means etcd-w applied the log differently.

Test 2: hash the whole keyspace at one fixed revision. This is the decisive test. I just ran it:
hub-a  10.2.1.161  hash 3486754242
hub-b  10.2.1.162  hash 3486754242   ← identical
etcd-w 10.2.0.239  "required revision is a future revision"
hub-a and hub-b are byte-for-byte identical. etcd-w hasn't even reached that revision. (Yesterday's hashkv without --rev compared different revisions, so it proved nothing.)

Test 3: spot-check individual keys and count keys
key count:                     hub-a 14493 | hub-b 14493 | etcd-w 14531  (38 extra keys)
grafana pod mod_revision:      115815345   | 115815345   | 112189132
kubedb ops-manager mod_rev:    113079731   | 113079731   | 112398626
hub-a and hub-b agree every time and etcd-w doesn't. The 38 extra keys are most likely objects that were deleted everywhere else but still exist on etcd-w.

(The cert-manager-webhook pod I looked at yesterday is now gone from all three members, so it was replaced overnight. That's why I sampled other pods.)

Verdict: hub-a and hub-b are correct. etcd-w (10.2.0.239) is corrupted.

Part 2: Runbook, with the machine for each step

Machines: hub-a = 10.2.1.161, hub-b = 10.2.1.162, etcd-w = 10.2.0.239.
Run the etcdctl steps on hub-b. I've confirmed the client certs and etcdctl/etcdutl are there.

Step 0: helper variables (on hub-b, in every new shell)

C="--cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt --key=/etc/kubernetes/pki/apiserver-etcd-client.key"
A=https://10.2.1.161:2379; B=https://10.2.1.162:2379; W=https://10.2.0.239:2379

Step 1: diagnose (on hub-b) — same commands I used above

sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table
REV=$(sudo etcdctl $C --endpoints=$A endpoint status -w json | python3 -c 'import json,sys;print(json.load(sys.stdin)[0]["Status"]["header"]["revision"]-50)')
for E in $A $B $W; do sudo etcdctl $C --endpoints=$E endpoint hashkv --rev=$REV -w table; done
for E in $A $B $W; do echo "$E $(sudo etcdctl $C --endpoints=$E get / --prefix --keys-only | grep -c .)"; done

Step 2: back up from a good member (on hub-b)

sudo etcdctl $C --endpoints=$B snapshot save /root/etcd-before-fix-$(date +%F).db
sudo etcdutl snapshot status /root/etcd-before-fix-$(date +%F).db -w table

Step 3: make sure the leader is a good member (on hub-b)

hub-b is the leader right now, so this is fine. If etcd-w ever is, move leadership away first:
sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table          # check IS LEADER
# only if etcd-w is leader:
sudo etcdctl $C --endpoints=$W move-leader 50a8c7f04bb4b032             # 50a8... = hub-b's member ID

Step 4: stop etcd on the bad member (on etcd-w)

sudo systemctl stop etcd
⚠️ From here until Step 8, only 2 members are running and there is zero fault tolerance. Don't touch hub-a or hub-b during this window, and keep it short.

Step 5: remove etcd-w from the cluster (on hub-b)

sudo etcdctl $C --endpoints=$A,$B member remove 81ab7f316ba60954
sudo etcdctl $C --endpoints=$A,$B member list -w table                 # should list only hub-a and hub-b

Step 6: move the corrupted data aside (on etcd-w)

Don't delete it; keep it for forensics.
sudo mv /var/lib/etcd /var/lib/etcd.corrupt-$(date +%F)

Step 7: re-add etcd-w as a learner (on hub-b)

A learner copies data from the leader but doesn't vote, so it can't affect quorum while it's still catching up.
sudo etcdctl $C --endpoints=$A,$B member add etcd-w --learner --peer-urls=https://10.2.0.239:2380
# note the new member ID it prints

Step 8: start etcd-w as a member of the existing cluster (on etcd-w)

Its unit file currently says --initial-cluster-state=new. That flag is only read when the data dir is empty, which is why it never mattered before. It matters now: left as new, etcd-w would try to start a fresh cluster of its own.
UNIT=$(systemctl show -p FragmentPath --value etcd); echo $UNIT
sudo sed -i 's/--initial-cluster-state=new/--initial-cluster-state=existing/' "$UNIT"
grep initial-cluster-state "$UNIT"                                     # check it now says existing
sudo systemctl daemon-reload
sudo systemctl start etcd
sudo journalctl -u etcd -f        # look for messages about receiving a snapshot from the leader; Ctrl-C when it settles

Step 9: promote the learner once it has caught up (on hub-b)

sudo etcdctl $C --endpoints=$A,$B,$W endpoint status -w table          # wait until etcd-w's revision ≈ the others'
sudo etcdctl $C --endpoints=$A,$B member promote <NEW_ID_FROM_STEP_7>
If you promote too early, etcd refuses with "learner not in sync with leader". It's safe to just retry later.

Step 10: verify all three agree (on hub-b)

Repeat Step 1. You want the same hash on all three at one fixed revision, and the same key count.

Step 11: clear the API server cache (on hub-b, then hub-a)

hub-b's API server cached etcd-w's version of the data. Restart it by moving its static pod manifest out and back:
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 20 && sudo mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
Do the same on hub-a, but only after hub-b's API server is Ready again. hub-a may also have cached some of etcd-w's data, and restarting them one at a time keeps the API available.

Step 12: have the kubelet re-report pod status (on hub-b)

sudo systemctl restart kubelet

Step 13: check from your laptop

export KUBECONFIG=/home/saurov/dcdr-hub/hub.kubeconfig
kubectl get pods -A -o wide --field-selector spec.nodeName=hub-b | grep -E 'Unknown|Terminating'   # should print nothing

Step 14: turn on corruption detection (on all three, one member at a time)

I checked etcd --help on this version (3.7.2). The flags I gave you yesterday (--experimental-…) are wrong for it. The real ones are a feature gate plus a periodic check. Add these two lines to ExecStart in each unit file:
  --feature-gates=InitialCorruptCheck=true \
  --corrupt-check-time=5m \
Then run sudo systemctl daemon-reload && sudo systemctl restart etcd on one member at a time. Before moving to the next, confirm with endpoint health from hub-b that it's healthy again. With these flags, a member that drifts raises a CORRUPT alarm (etcdctl alarm list) instead of failing silently for days.

So far I've only run read-only checks; nothing on the cluster has changed. Steps 4–12 change the etcd membership and restart control-plane components. I can run them with you step by step if you'd like.

---