# Distributed Key-Value Store (CP vs AP Demo)

A minimal 3-node Flask key-value cluster running on Docker Compose, built to explore **CAP theorem tradeoffs** firsthand by toggling nodes between **CP** (consistency-first) and **AP** (availability-first) modes during network failures or partitions.

## Architecture

Three identical Flask containers run on a shared Docker bridge network (`capnet`), each storing data in an in-memory Python dictionary (`store`) with Unix timestamps (`time.time()`).

```mermaid
flowchart LR
    Client["Client (curl / HTTP)"]
    N1["node1 (:5001 -> :5000)"]
    N2["node2 (:5002 -> :5000)"]
    N3["node3 (:5003 -> :5000)"]

    Client --> N1
    Client --> N2
    Client --> N3
    N1 <-->|"capnet (/replicate, /sync)"| N2
    N2 <-->|"capnet (/replicate, /sync)"| N3
    N1 <-->|"capnet (/replicate, /sync)"| N3
```

Each container is configured via environment variables in [`docker-compose.yml`](./docker-compose.yml):

| Variable | Description | Default |
| --- | --- | --- |
| `NODE_NAME` | Identifier returned in JSON responses | `node1` |
| `PEERS` | Comma-separated peer `host:port` list | `""` |
| `MODE` | Replication behavior: `CP` or `AP` | `CP` |
| `PORT` | Internal listening port | `5000` |

## How Modes Behave

### `CP` Mode (Consistency over Availability)
- On `PUT /data/<key>`, the receiving node **synchronously replicates** to every peer in `PEERS` via `POST /replicate` (2s timeout).
- If any peer returns a non-200 status or is unreachable, the write is **rejected with HTTP `503`** and is not stored locally.
- Tradeoff: nodes stay consistent across the cluster, but a single downed or partitioned peer blocks writes.

### `AP` Mode (Availability over Consistency)
- On `PUT /data/<key>`, the receiving node **writes locally first**, then makes a best-effort `POST /replicate` to each peer (1s timeout).
- Unreachable peers are recorded as `"unreachable"` in the response's `replication` list, while the write still returns HTTP `200`.
- Tradeoff: nodes keep accepting writes during a partition, allowing temporary divergence until peers catch up via `POST /sync`.

### Conflict Resolution & Recovery
- Both `POST /replicate` and `POST /sync` use **last-write-wins (LWW)** based on `timestamp`.
- Calling `POST /sync` pulls `GET /data` from reachable peers and merges any missing or newer keys into the local store.

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/data` | Return `node`, `mode`, and the full local `store`. |
| `GET` | `/data/<key>` | Fetch a single key (`404` if missing). |
| `PUT` | `/data/<key>` | Write `{"value": ...}` using the current `CP` or `AP` behavior. |
| `POST` | `/replicate` | Internal endpoint accepting `{key, value, timestamp}` with LWW merge. |
| `POST` | `/sync` | Pull data from all peers and merge newer keys using LWW. |
| `GET` | `/mode` | Read the node's current mode (`CP` or `AP`). |
| `POST` | `/mode` | Switch the node's mode with `{"mode": "CP"}` or `{"mode": "AP"}`. |

## Quickstart

```bash
docker compose up --build
```

The nodes are exposed on:
- `node1`: `http://localhost:5001`
- `node2`: `http://localhost:5002`
- `node3`: `http://localhost:5003`

### Try Simulating a Failure

1. **Test `CP` mode (default):** write succeeds while all nodes are up.
   ```bash
   curl -X PUT http://localhost:5001/data/color      -H "Content-Type: application/json"      -d '{"value": "blue"}'
   ```
2. **Stop one peer and try writing again:** returns HTTP `503` to preserve consistency.
   ```bash
   docker stop node3
   curl -i -X PUT http://localhost:5001/data/color      -H "Content-Type: application/json"      -d '{"value": "red"}'
   ```
3. **Switch `node1` to `AP` mode and write:** succeeds with `node3` marked `"unreachable"`.
   ```bash
   curl -X POST http://localhost:5001/mode      -H "Content-Type: application/json"      -d '{"mode": "AP"}'

   curl -X PUT http://localhost:5001/data/color      -H "Content-Type: application/json"      -d '{"value": "green"}'
   ```
4. **Bring `node3` back and sync:** `node3` catches up from its peers.
   ```bash
   docker start node3
   curl -X POST http://localhost:5003/sync
   curl http://localhost:5003/data/color
   ```

## Limitations & Learning Notes

- Storage is an in-memory Python dict inside `app.py` (data resets on container restart). Note that `kv_store.py` exists in the repo but is not currently copied into the Docker image or imported by `app.py`.
- Ordering uses wall-clock timestamps (`time.time()`) rather than logical or vector clocks, so clock skew can affect LWW tie-breaking in real deployments.
- No leader election, write-ahead log, or quorum reads/writes are implemented — every peer accepts writes directly.
