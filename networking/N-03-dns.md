# N-03: DNS (dig, TTL, /etc/hosts)

## Who answers DNS on my VM
```
$ cat /etc/resolv.conf   (trimmed)
nameserver 127.0.0.53
```
127.0.0.53 is systemd-resolved, a local resolver on the VM. Programs ask it, it asks the real DNS servers and caches the answers.

## Looking up records with dig
```
$ dig +short github.com
140.82.121.4
$ dig +short AAAA google.com
2a00:1450:4006:81e::200e
```
- `+short` prints only the answer.
- A is IPv4, AAAA is IPv6.
- MX for gmail.com gave 5 mail servers with priorities 5 to 40. Lower number is tried first, the rest are backups.
- NS for github.com gave 8 name servers from two providers (NS1 and AWS Route 53). If one DNS provider goes down, the other still answers.

## TTL and caching
Ran the same query twice:
- first time: TTL 60, query time 98 msec
- 16 seconds later: TTL 44, query time 24 msec

TTL is how many seconds an answer can stay in cache, and it counts down. The second answer came from the local cache, that's why it was faster.

## Same name, different IP
```
$ dig +short google.com
142.250.181.110
$ dig @8.8.8.8 +short google.com
142.250.181.142
```
`@8.8.8.8` asks Google's public DNS directly instead of my local resolver. Big services run a lot of servers and give out different IPs (closest or least loaded), so this is normal.

## /etc/hosts and the lookup order
```
$ cat /etc/nsswitch.conf   (trimmed)
hosts:          files mdns4_minimal [NOTFOUND=return] dns
```
`files` means /etc/hosts, and it's checked before DNS.

Adding an entry, backup first:
```
$ sudo cp /etc/hosts /etc/hosts.bak
$ echo "127.0.0.1 myaoo.local" | sudo tee -a /etc/hosts
$ getent hosts myaoo.local
127.0.0.1       myaoo.local
$ ping -c 2 myaoo.local
PING myaoo.local (127.0.0.1) 56(84) bytes of data.
2 packets transmitted, 2 received, 0% packet loss
$ sudo cp /etc/hosts.bak /etc/hosts
```
`sudo echo "..." >> /etc/hosts` gives Permission denied, because `>>` is done by my normal shell, not by sudo. `sudo tee -a` works because tee itself opens the file as root. `-a` means append. Without it the whole file gets replaced.

## getent vs dig
- `getent` follows nsswitch, the same way real programs look up names.
- `dig` talks to a DNS server directly. On Ubuntu that server is systemd-resolved, and it reads /etc/hosts too, so dig also found my entry. An outside DNS server knows nothing about it:
```
$ dig +short sayed-allaw-VirtualBox
127.0.1.1
$ dig @8.8.8.8 +short sayed-allaw-VirtualBox
(empty)
```

Real use: point a name to a staging or internal server IP on my machine only, to test before the real DNS record exists.

## Mistakes I made
- Wrote `myapp.local 127.0.0.1`. The format is IP first, then the name. A wrong line gives no error, it just gets ignored.
- First tried to append to the backup file instead of /etc/hosts.
- `ping -c` needs a number, like `ping -c 2`.
