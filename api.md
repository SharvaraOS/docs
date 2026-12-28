# API

*From version 2.3.55.*

With an **API key** a script or another program (for example your own monitoring) reads the state of the NAS without signing
in. A key can only read. It cannot change anything.

The API may still change between versions. Fields can be added at any time, so ignore fields you do not know.

## Make a key

*Settings → API keys* (administrators only). Give the key a name, choose how long it works (30 days, 90 days, 1 year or no
expiry) and copy it. **The key is shown once.** You can revoke it on the same page; it stops working at once.

A key also stops working when the account that made it is removed or is no longer an administrator, or when an administrator
sets that account's password or two-step verification anew.

## The certificate

The NAS makes its own certificate. Do not switch off the check in your script. Instead, download the certificate of the NAS
once under *Settings → Access → Domain & certificates* (`sharvara-ca.crt`) and tell your script to trust it. If you use your
own domain with a public certificate, you do not need this step.

## First request

```sh
export NAS=https://192.168.1.10          # the address you use for the dashboard, with its port if you changed it
export KEY=shv_…                         # your key

curl --cacert sharvara-ca.crt -H "Authorization: Bearer $KEY" $NAS/api/v1/storage/protection
```

Send the key only in the `Authorization` header, never in the address. Keep it where other people cannot read it. The list of
networks that may reach the dashboard also applies to scripts.

## What a key can read

All requests are `GET`. All sizes are in bytes, all speeds in bytes per second.

| Address | What you get |
|---|---|
| `/api/v1/system` | processor, memory, network and disk speed, load, uptime |
| `/api/v1/metrics/history?range=1h` | the same values over time; `range` is `1h`, `24h` or `7d` |
| `/api/v1/storage/disks` | disks, their health and SMART data, and the pool |
| `/api/v1/storage/protection` | whether your data is protected, and the last sync |
| `/api/v1/operations` | tasks that are running now |
| `/api/v1/docker/containers` | containers and their state |
| `/api/v1/docker/info` | whether Docker runs, and how many containers there are |
| `/api/v1/gpu/status` | graphics cards |

A key sees what a user with the *viewer* role sees. That includes names of containers and folders and the serial numbers of
disks.

### System

```json
{
  "at": "2026-12-28T09:56:25Z",
  "cpu_percent": 23.1,
  "cpu_cores": [{ "id": 0, "percent": 23.2 }],
  "memory": { "total_bytes": 2029809664, "used_bytes": 928825344, "available_bytes": 1100984320 },
  "net_ifaces": [{ "name": "enp1s0", "rx_bytes_per_sec": 433, "tx_bytes_per_sec": 59 }],
  "disks": [{ "name": "vda", "read_bytes_per_sec": 0, "write_bytes_per_sec": 141277 }],
  "load1": 0.23, "load5": 0.29, "load15": 0.14,
  "uptime_seconds": 590912
}
```

### History

```json
{
  "step_seconds": 10,
  "start": 1798448190,
  "count": 360,
  "series": {
    "cpu": { "avg": [2.37], "max": [15.23] },
    "net_rx:enp1s0": { "avg": [433.1], "max": [1836.0] }
  }
}
```

Value number *n* belongs to the time `start + n × step_seconds` (Unix seconds). Series are `cpu`, `load1`, `mem_used`,
`mem_cache`, `mem_total`, and per device `net_rx:…`, `net_tx:…`, `disk_r:…` and `disk_w:…`.

### Disks

```json
{
  "disks": [
    {
      "name": "disk1", "role": "data", "mount_point": "/mnt/disk1", "device": "/dev/sdb1", "fs_type": "btrfs",
      "total_bytes": 4000000000000, "used_bytes": 1200000000000, "free_bytes": 2800000000000,
      "health": { "level": "ok", "available": true, "temp_c": 34, "reasons": [] }
    }
  ],
  "pool": { "mount_point": "/mnt/storage", "mounted": true, "total_bytes": 8000000000000, "free_bytes": 5600000000000 }
}
```

`role` is `boot`, `data`, `parity`, `cache` or `pool` (an extra pool). `health.level` is `ok`, `warn`, `critical` or `unknown` (no SMART data, for
example a virtual disk). `smart` holds the raw data of `smartctl`.

### Protection

```json
{
  "level": "protected",
  "reasons": [{ "level": "protected", "text": "Everything is covered by parity or by the mirror" }],
  "checked_at": "2026-12-28T09:56:01Z",
  "pending_files": 0,
  "sync_running": false,
  "last_sync_start": "2026-12-28T08:58:10Z",
  "last_run_at": "2026-12-28T08:21:48Z",
  "last_run_verdict": "ok"
}
```

`level` is `protected`, `attention` (protected, but something waits or is late), `at_risk` (data is lost if one disk fails),
`unknown` (not calculated yet) or `no_pool`.

### Running tasks

```json
{ "operations": [{ "unit": "sharvara-op-….service", "slug": "snapraid-sync", "active_state": "activating", "started_at": 1798448190 }] }
```

The list is empty when nothing runs.

### Containers and Docker

```json
{ "containers": [{ "id": "39abac882256", "names": "dockge", "image": "louislam/dockge:1", "state": "running",
                   "status": "Up 6 days (healthy)", "stack": "dockge", "service": "dockge" }] }
```

```json
{ "running": true, "version": "29.10.2", "containers": 1, "containers_running": 1, "containers_paused": 0, "images": 1 }
```

## Limits and errors

A key may make 60 requests per minute. Errors are JSON with a `status` and a `code`:

| Status | Code | Meaning |
|---|---|---|
| 401 | `api_key_invalid` | the key is wrong, expired or revoked |
| 401 | `session_required` | this address cannot be used with a key |
| 429 | `rate_limited` | too many requests, or too many wrong keys; wait the seconds in the `Retry-After` header |
| 503 | `metrics_not_ready` | the NAS has just started; try again shortly |
