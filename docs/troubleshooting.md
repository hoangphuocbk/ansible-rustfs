# Troubleshooting

### Legacy `.minio.sys` probe errors

On a native RustFS layout (`.rustfs.sys`), a multi-node cluster may log a burst
of errors like this during startup:

```json
{"level":"ERROR","message":"internode rpc request failed",
 "volume":".minio.sys","path":"format.json","error":"volume not found"}
```

This is the upstream legacy-MinIO migration probe: RustFS checks each disk once
for `.minio.sys/format.json`, and a missing legacy volume is the expected result
for a native RustFS cluster. The internode RPC layer logs the expected miss at
`ERROR` before the caller treats it as "no legacy format". The burst is
startup-only and safe to ignore when the readiness endpoint is healthy:

```bash
curl -s http://127.0.0.1:9000/health/ready
```

Do **not** create a fake `.minio.sys/format.json` to silence the message; it can
be mistaken for migration evidence. A single
`HTTP transport failed ... Cancelled` message around a restart is also
transient (a client or peer disconnected during the restart).
