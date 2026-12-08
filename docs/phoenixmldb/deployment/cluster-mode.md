---
title: Cluster Mode
description: Raft replication across server nodes — configuration, port separation, securing the Raft and client ports, and current limits
sort: 4
---

# Cluster Mode

PhoenixmlDb servers replicate with **Raft**. That's worth stating plainly, because it isn't what
people usually expect from a database's replication settings:

- There is **no primary to designate**. The nodes elect a leader from the configured peer set.
- **Failover is automatic.** A follower that stops hearing heartbeats starts an election.
- A write needs a **majority**, so a cluster should have an **odd** number of nodes. Three
  tolerate one failure, five tolerate two. A two-node cluster is worse than one node: it needs both
  members for a majority, so either failure stops writes.

Replication is **logical**. The leader ships database commands (create container, put document,
delete, …) through the replicated log, and every node applies the same sequence to its own store.
Storage pages are not shipped.

## Configuring a three-node cluster

Each node names itself and lists the *other* nodes. On `node-1`:

```json
{
  "PhoenixmlDb": {
    "DataPath": "/var/lib/phoenixml",
    "Raft": {
      "Enabled": true,
      "NodeId": "node-1",
      "ListenPort": 5002,
      "ClusterSecret": "<32+ characters, the same on every node>",
      "CertificatePath": "/etc/phoenixml/raft.pfx",
      "Peers": [
        { "Id": "node-2", "Address": "https://10.0.0.2:5002" },
        { "Id": "node-3", "Address": "https://10.0.0.3:5002" }
      ]
    },
    "Auth": {
      "ApiKeys": [
        { "Id": "app-2026", "Name": "app", "Sha256": "<64 hex>" }
      ]
    }
  }
}
```

`node-2` and `node-3` get the same file with their own `NodeId` and the other two as `Peers`.
Every setting can also come from the environment, which is often easier per node, for example
`PhoenixmlDb__Raft__NodeId=node-1`.

| Setting | Default | Notes |
|---|---|---|
| `Raft:Enabled` | `false` | An embedded database never starts electing leaders by accident. |
| `Raft:NodeId` | | Required when enabled. Must stay the **same across restarts**: the node's persisted vote is recorded against it. |
| `Raft:Peers` | `[]` | The **other** members, each with `Id`, an `https://` `Address`, and an optional `Thumbprint`. Listing this node is rejected. |
| `Raft:ListenPort` | `5002` | Raft's own port. See [Ports](#ports). |
| `Raft:ListenAddress` | empty | The address the Raft listener binds: an IPv4 or IPv6 address. Empty: every interface. A host name, `0.0.0.0`, `::`, an IPv6 address with a zone (`fe80::1%eth0`), and an address not in its usual form (`127.1`, `FD7A::1`, `[::1]:9999`) stop startup with an error that names the setting and gives the usual form. |
| `Raft:ClusterSecret` | | Required. At least 32 characters, the same on every node. |
| `Raft:CertificatePath` / `CertificatePassword` | | Required. The TLS certificate this node presents to its peers. |
| `Raft:LogPath` | `<DataPath>/raft` | The Raft log's own storage environment. |
| `Raft:ElectionTimeoutMinMs` / `MaxMs` | `1000` / `2000` | Randomised between the two, so they must differ. See [Timing](#timing). |
| `Raft:HeartbeatIntervalMs` | `100` | Must be well under the election timeout. |
| `Raft:ProposalTimeoutMs` | `5000` | Must be positive; the server does not start otherwise. How long a write waits to be applied on the node that took it before it is answered "result not known". |

Configuration is validated at **startup**, and bad values stop the server rather than degrading
it. Rejected: a missing `NodeId`, a node listing itself as a peer, duplicate peer ids or
addresses, a heartbeat interval at or above the election timeout, and identical minimum and
maximum election timeouts. Raft relies on that randomisation to break ties; in lockstep, nodes
can split the vote for a long time.

An embedded host sets the same three values on `RaftConfiguration`, with the same defaults.

### Timing

A follower that hears nothing from the leader for its election timeout stands for election. So
the election timeout must be longer than the **longest** delay on the network between the nodes,
not only the typical one. With the defaults (a heartbeat every 100 ms, an election timeout of
1000–2000 ms), a leader that fails is replaced in about 1–2 s.

Measured on three machines on one Wi-Fi network, 20,000 writes per setting. Pings between the
machines were mostly 2–5 ms, but reached 150–250 ms several times a minute:

| Heartbeat | Election timeout | Elections after the cluster formed | Writes refused |
|---|---|---|---|
| 50 ms | 150–300 ms | 31–37 per node in 13 minutes | 47 |
| 100 ms | 1000–2000 ms | 0 | 1 |

On a network whose delays stay well under 100 ms (one data centre, wired), you may lower the
election timeout for a faster failover, for example 300–600 ms with a 50 ms heartbeat. Measure the
network's longest delays under load first. A cluster that sets the three values keeps them.

## Ports

Raft gets its own port. Sharing a listener with client traffic would let a large query response
delay a heartbeat queued behind it, and a heartbeat that is late enough looks like a dead leader.

The server tells the two kinds of traffic apart **by the port a connection arrives on**, never by
the `Host` header:

- The **Raft port** (`PhoenixmlDb:Raft:ListenPort`) serves only Raft. A client call there gets
  `PermissionDenied`, and `/health` or any other HTTP request gets `404`.
- The **client ports** (`PhoenixmlDb:Endpoints:Port` and `HttpsPort`) refuse Raft calls with
  `PermissionDenied`.

The server **refuses to start** when `Raft:ListenPort` equals `Endpoints:Port` or
`Endpoints:HttpsPort`, and the message names both settings.

## Securing the Raft port

The Raft listener binds every interface unless `Raft:ListenAddress` names one address. Set it to the
address the peers use, such as a private network or VPN address. The startup line "Starting Raft node
… on … port …" names the address, or "every interface". An unauthenticated
Raft port would let anyone who reaches it claim leadership and have their entries applied, or
replace the database with a snapshot. So both of these are **required**, and the server refuses
to start without them:

- **`ClusterSecret`**: at least 32 characters, identical on every node. A wrong or missing secret
  gets `Unauthenticated`.
- **A TLS certificate** (`CertificatePath`), with `https://` peer addresses. Set a peer's
  `Thumbprint` to pin its exact certificate, which suits self-signed certificates. Omit it to
  validate against the system trust store, which suits an internal PKI.

This is weaker than mutual TLS, and the trade-off is deliberate. One leaked secret compromises the
cluster, and there is no per-node revocation. Mutual TLS would give each peer its own identity,
but it needs a PKI to generate, distribute and rotate certificates.

## Securing the client API

API keys never authenticate Raft, and the cluster secret never authenticates the client API.

**A Raft-enabled server must have at least one API key** (`PhoenixmlDb:Auth:ApiKeys`), or it
refuses to start. The Raft listener is on every interface, so a Raft-enabled server counts as
reachable from the network whatever `Endpoints:ListenAddress` says.

Keys, scopes, rotation and the other startup checks are described in
[Server Mode: gRPC server](server-mode.md#grpc-server).

## The result of a write

A write on a cluster has one of four results.

| Result | Meaning | What the caller receives |
|---|---|---|
| Applied | The write is committed and applied on the node that took it | Success |
| Not applied | The write did not happen and will not happen | `NotLeaderException` with the id of the leader; over gRPC `success = false` with the "not the leader" text |
| Refused | The entry is applied, and every node refuses its command for a reason of the command itself: a container or document it names is not there or already is, its content does not parse, its metadata changes a name's kind or has a value that does not parse, or it lacks a field. Nothing is written | The error of the request, as on a single server (for example `ContainerNotFoundException`); over gRPC `success = false` with its text |
| Result not known | The entry of the write is in the log of the node and can still be applied | `WriteOutcomeUnknownException` (`LeaderId`, `Index`, `Term`); over gRPC `success = false` with an error text that begins `WRITE_OUTCOME_UNKNOWN:`; the client library throws `PhoenixmlWriteOutcomeUnknownException` |

The result is "not known" when the node lost its term, shut down, met an error after it stored the
entry, when the caller cancelled after the entry was stored, or when the write was not applied within
`Raft:ProposalTimeoutMs`. A cancel before the entry is stored is an `OperationCanceledException` and
stores nothing. The text for "result not known" names the index and the term of the entry and the
leader, if one is known; the detail is in the server log (event 2018).

**What a caller does:**

- After "not applied": send the write to the leader that the error names. Sending it again is safe.
- After "result not known": read first, to find whether the write happened. Do not send it again
  without that check; a write that is sent twice can be applied twice. Requests carry no identifier
  that lets the cluster recognise a repeat.
- Neither the server nor the client library sends a write again. `PhoenixmlClientOptions.EnableRetry`
  and `MaxRetries` have no effect.

While a write waits, the node answers vote requests and replication requests. Log events 2018–2025
are listed in [Logging and Telemetry](../logging.md#cluster-2000-2099).

**The start of a term:** a node that becomes the leader appends one empty entry (a no-op) to the log
at the start of its term. An entry of an earlier term that a majority has stored is then committed
without another write. The index of each later entry, such as the `Index` that "result not known"
names, is one higher for each term the cluster has had. If the new leader cannot append that entry,
it logs event 2024 (`TermStartEntryFailed`), and the next write appends it.

**Term and vote:**

- A node stores its term and its vote in its Raft log first, and then acts on them: when it asks for
  votes, and when it answers a vote request or a replication request of a higher term. After a
  restart it continues in the term it stored, and it does not vote a second time in that term.
- If the store fails, the node does not take the term: it does not ask for votes, it refuses the
  vote or the replication request that named the term, and it logs event 2025 (`TermNotStored`). A
  leader or a candidate that learns of a higher term and cannot store it becomes a follower of the
  term it stored. The node tries again at its next election timeout or the next request.
- A candidate becomes the leader only of the term of the election that counted a majority of votes,
  and only while it is still a candidate in that term.

**Known limits:**

- A write whose apply fails with an error of the node is answered "result not known"
  ([An apply that fails](#an-apply-that-fails)).
- Rebuilding an index (`RebuildIndex`) acts on the node that receives the call: it rebuilds that
  node's indexes from that node's documents. Listing indexes and their statistics read that node.
- A leadership transfer makes the node answer no vote request and no replication request until the
  transfer ends or its time limit passes.

## An apply that fails

A committed entry whose apply throws is treated by the kind of the error:

- **The command is refused**: the error is one the command gives on every node that applies the same
  log from the same state. The entry counts as applied, nothing of it is written, the proposer is
  answered with the refusal, and the node applies the next entries (event 2095, Warning, with the
  index and the command type).
- **An error of the node**: anything else, such as an I/O or LMDB error, a full map, an error reading
  the entry from the Raft log, or a command this version cannot decode. The node does not count the
  entry as applied and applies nothing more (event 2096, Error, with the index and the error type).
  Its Raft health check is Unhealthy with the code `raft_apply_failed`, `apply_failed_index` and
  `apply_failed_type`. A write proposed on that node is answered "result not known"; the other nodes
  apply the entry. The node steps down if it leads, does not stand for election, and refuses reads and
  queries with `Unavailable`, naming the health code. Once the cause is removed, restart the node: it
  applies from that entry on. If its store is damaged, rebuild it ([below](#a-raft-log-without-gaps)).

A stop of the node during an apply is not such an error.

## Restart and applied position

The document store records the index and term of each Raft log entry it applies, in the same write
transaction as the entry's effect. A node that starts applies only the entries after that position
(event 2032). A node whose store and Raft log do not belong together (the store applied an index the
log does not reach, or the log has another term there) refuses to start; rebuild both. A store that
records no position, with containers in it and entries in the Raft log, refuses to start and names the
rebuild. An empty store applies the log from index 1 (event 2033). Embedded state machines that do not
implement `IRaftPositionedStateMachine` are applied from index 1 at each start.

A Raft request that reaches a node before it has loaded its stored term and vote is answered
`Unavailable` ("The node is starting") and changes nothing. `InstallSnapshot` is refused with
`Unimplemented`; no node sends one.

## A Raft log without gaps

A Raft log has an entry at every index from 1 to its last index.

- An append that would leave a gap is refused, with an error that names the indexes.
- A Raft log with a gap is refused when the server opens it. The message names the first index
  without an entry. The check reads every index when the log opens, so its time grows with the log,
  which is never compacted.
- A committed index without an entry stops the node's apply at that index (event 2027). Its health is
  Unhealthy with the code `raft_committed_entry_missing` and the index (`missing_entry_index`). The
  node still votes and accepts appends, and can be elected leader; it applies nothing more until it is
  rebuilt.
- A replication request whose entry conflicts with an entry at or below the node's commit index is
  refused, and the node keeps its log (event 2031, Critical). A correct leader never sends one.

**Rebuilding a node from its peers.** Stop the node, delete its Raft log directory and its document
store, and start it again while the other nodes have a leader. The leader sends it the whole log from
index 1. A rebuilt node has forgotten its vote, so start it only while the other nodes have a leader.

## Replication and apply

- The leader has at most one replication request with entries to each follower waiting for an
  answer, with up to 100 entries per request. If no answer comes within
  `RaftConfiguration.AppendEntriesAnswerTimeout` (default: twice the longest election timeout), the
  next heartbeat sends again. While a request waits longer than the heartbeat interval, the leader
  sends empty heartbeats beside it.
- A follower whose log ends before the leader's next index for it says where its log ends, and the
  leader's next request starts there. A follower stores the entries of one request in one durable
  write.
- A node applies committed entries in a loop of its own, in index order. A follower answers a
  replication request once its entries are stored, without waiting for them to be applied. A write is
  answered once the leader has applied it.
- A node whose commit index is more than 1,000 entries ahead of its applied index logs event 2030.
  Reads on that node answer from what it has applied. The `phoenixmldb.raft.apply_lag` gauge and the
  node's health show both indexes.
- After a node stops leading, it names no leader until the new leader's first request reaches it.
- Raft and client traffic share the network path between two machines, even on separate ports. On a
  link with large delays, give Raft a path of its own with low latency, or raise
  `Raft:ElectionTimeoutMinMs` and `ElectionTimeoutMaxMs` above the delays measured on it.

## Container settings and transactions on a Raft node

The replicated log carries a container's name only, and a client transaction is local to one node.

- Every node creates a container with whitespace preserved.
- `CreateContainer` with indexes, or with `preserve_whitespace = false`, is refused: `success = false`,
  and the error names the settings that are not replicated. Nothing is created. Create the container
  by name only. Indexes are added afterwards through the index service, which replicates the add.
- `BeginTransaction` with `read_only = false` is refused: `success = false`. Send writes without a
  transaction id; each is replicated and committed on its own. A read-only transaction is allowed.
- `validate_on_insert = true`, a non-empty `default_namespace` and a `compression` other than
  `COMPRESSION_NONE` are refused on every server, clustered or not, because none applies them
  ([Server Mode: Requests and errors](server-mode.md#requests-and-errors)).

All nodes of a cluster run the same release before any container is created.

A `DeleteContainer` without force is written to the log as command-schema version 4. A leader does
not propose it while a voting node advertises a lower version, and a node of an earlier build halts on
it instead of applying it. Upgrade every node before you delete containers without force.

## Shutdown

When `RaftNode.DisposeAsync` returns, the work the node started itself has ended (elections, the
entry at the start of a term, heartbeats and replication) and its Raft log is closed, so the same
directory can be opened again at once.

- `DisposeAsync` does not wait for calls that callers made into the node and that are still running
  (a write, a leadership transfer). Stop those calls before the node is disposed.
- A write that is running when the node is disposed is answered "result not known". A write that is
  still waiting for the node, with nothing of it in the log yet, is answered "not applied" ("This node
  shut down before the entry was appended").
- A vote or replication request that waits for the node during shutdown is cancelled.
- The gRPC server stops accepting requests and lets running requests end before it disposes the
  node. When it begins to stop (SIGTERM, for example), it ends a leader's replication stream to it with
  status `Unavailable`. From then on the node answers no leader, and the leader sees it as unreachable.

## What this does not do yet

"It replicates" is easily mistaken for more than it is:

- **Reads are not linearizable.** A node answers from whatever it has applied locally, so a
  follower can return stale data, and even the leader can answer a read that races a write it
  hasn't applied yet.
- **Writes are not forwarded.** A write sent to a follower is refused with the leader's id, and
  the client is expected to retry against the leader.
- **No snapshot install.** A node does not receive snapshots; a follower that is behind is sent the
  log. A node is rebuilt from the whole log ([A Raft log without gaps](#a-raft-log-without-gaps)).
- **Membership is fixed at startup.** Nodes can't be added or removed from a running cluster; the
  cluster is what the configuration says when the nodes start.

## The XRX web API on a cluster

EPS Server (the gRPC server) also hosts the XRX web API, and under Raft every write through it is replicated. Only the leader
accepts writes; a follower answers `503` with the leader in the `PhoenixmlDb-Leader` header. A write
through this API needs every member of the cluster on a version that can apply it; until then it is
answered `503` `cluster-upgrading`. See
[Server Mode: The XRX web API on EPS Server](server-mode.md#the-xrx-web-api-on-eps-server).

## Next Steps

- [Server Mode](server-mode.md): API keys, endpoints and the other server settings
- [Configuration](../configuration.md)
- [Troubleshooting](../troubleshooting.md)
