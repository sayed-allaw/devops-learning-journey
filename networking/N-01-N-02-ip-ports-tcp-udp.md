# N-01 / N-02: IP addresses, ports, TCP vs UDP

## My VM's addresses
```
$ ip a   (trimmed)
1: lo        inet 127.0.0.1/8
2: enp0s3    inet 10.0.2.15/24
4: docker0   inet 172.17.0.1/16
```
- `127.0.0.1` is loopback, the machine talking to itself.
- `10.0.2.15` is a private IP (10.x.x.x range), given to the VM by VirtualBox NAT.
- `docker0` and the `br-*` interfaces are Docker's internal networks, also private (172.16 to 172.31 range).
- My public IP from `curl -s ifconfig.me` was `156.201.228.xx`.
  It's different from 10.0.2.15 because of NAT: VM → VirtualBox NAT → home router → internet. Everything leaves with the router's public IP.

## What's listening on my machine
```
$ sudo ss -tuln   (trimmed)
tcp   LISTEN   127.0.0.53%lo:53    0.0.0.0:*
tcp   LISTEN   127.0.0.1:631       0.0.0.0:*
tcp   LISTEN   0.0.0.0:22          0.0.0.0:*
udp   UNCONN   0.0.0.0:5353        0.0.0.0:*
```
Flags: `-t` TCP, `-u` UDP, `-l` listening only, `-n` show numbers instead of names.
- 22 is SSH, open on 0.0.0.0
- 631 is CUPS (printing), only on 127.0.0.1
- 53 is the local DNS resolver (systemd-resolved)
- TCP shows LISTEN, UDP shows UNCONN because UDP has no connections.

Which process is behind a port:
```
$ sudo ss -tulnp | grep ":22 "
tcp   LISTEN 0  4096  0.0.0.0:22  0.0.0.0:*  users:(("sshd",pid=1303,fd=3),("systemd",pid=1,fd=242))
```

Mistake I made: `grep -c "53"` only counts lines, and `"53"` also matches 5353 and 127.0.0.53.
`grep ":53 "` (with the space at the end) matches port 53 only.

## 127.0.0.1 vs 0.0.0.0 (tested)
```
$ nc -zv 127.0.0.1 631
Connection to 127.0.0.1 631 port [tcp/ipp] succeeded!
$ nc -zv 10.0.2.15 631
nc: connect to 10.0.2.15 port 631 (tcp) failed: Connection refused
$ nc -zv 10.0.2.15 22
Connection to 10.0.2.15 22 port [tcp/ssh] succeeded!
```
CUPS listens on 127.0.0.1 only, so trying it through 10.0.2.15 gets refused.
SSH listens on 0.0.0.0 (all addresses on the machine), so it works on any of them.
This is the classic "works on my machine but nobody else can open it" problem: the app is listening on 127.0.0.1.

## TCP vs UDP (from real output)
```
$ curl -v http://example.com
* Host example.com:80 was resolved.
* Connected to example.com (104.20.23.154) port 80
> GET / HTTP/1.1
< HTTP/1.1 200 OK
```
One request, three steps: DNS turns the name into an IP, a TCP connection opens on port 80, then HTTP runs on top.

```
$ dig google.com
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
$ dig +tcp google.com
;; SERVER: 127.0.0.53#53(127.0.0.53) (TCP)
```
DNS uses UDP by default (small, fast queries). `+tcp` forces TCP.

- TCP: connects first (SYN, SYN-ACK, ACK), reliable, keeps order. Used by HTTP/HTTPS, SSH, databases.
- UDP: no handshake, no resending, faster. Used by DNS, video calls, games.
  In a call, a late packet is useless anyway, so resending it would only add lag.

## If a website won't open (checks on the server)
1. `systemctl status <service>` is it running?
2. `sudo ss -tulnp` is it listening on the right port, and on 127.0.0.1 or 0.0.0.0?
3. `curl localhost:<port>` does it answer locally?
4. firewall
5. test from outside
