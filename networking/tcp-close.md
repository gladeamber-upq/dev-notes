# TCP connection teardown

## Who closes first

Either side can send `FIN`. The side that sends first enters `FIN_WAIT_1`, the
other enters `CLOSE_WAIT` and must call `close()`. That asymmetry is where most
"too many open files" incidents come from: `CLOSE_WAIT` means the peer closed
and **your** process never did.

```bash
ss -tan state close-wait | wc -l
```

A number that grows is a leak in application code, not a kernel tuning problem.

## TIME_WAIT

```bash
ss -tan state time-wait | wc -l
```

`TIME_WAIT` is normal. It lasts `2*MSL` (60s on Linux) and exists so a stray
duplicate segment cannot be mistaken for a new connection.

It only becomes a problem when a client opens and closes huge numbers of short
connections to one destination. Fix the client (keep-alive / connection pool)
before touching `net.ipv4.tcp_tw_reuse`.

## The four states worth alerting on

| State | Meaning | Action |
| --- | --- | --- |
| `CLOSE_WAIT` growing | app not closing sockets | fix the app |
| `SYN_SENT` stuck | packets dropped on the way out | check firewall / routing |
| `FIN_WAIT_2` stuck | peer never sent FIN | usually a peer bug |
| `ESTABLISHED` but idle | keep-alive without timeouts | set server/client idle timeouts |

## Kernel knobs that actually help

```bash
sysctl net.core.somaxconn              # listen backlog, raise for busy servers
sysctl net.ipv4.tcp_max_syn_backlog    # half-open queue
sysctl net.ipv4.tcp_fin_timeout        # FIN_WAIT_2, default 60
```

`tcp_tw_recycle` was removed in 4.12 and should never be enabled on NAT paths.

## Reproducing a leak locally

```bash
# server that accepts and never closes
python -c "import socket;s=socket.socket();s.bind(('',9000));s.listen();c,_=s.accept();input()"
# client
python -c "import socket;s=socket.create_connection(('127.0.0.1',9000));s.close()"
ss -tan | grep 9000
```

The client side sits in `FIN_WAIT_2`, the server side in `CLOSE_WAIT` until the
server process exits.
