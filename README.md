# Branch OSPF Lab

A headquarters and two branches that find their routes with OSPF. When a main link fails, traffic moves to a backup link by itself.

![Topology](images/topology.svg)

This is a lab. It runs in GNS3 on real Cisco IOS, not in a company network.

## What it does

- **Three areas:** the links between sites are in area 0, and each branch LAN has its own area
- **Backup path:** the link between the branches has a high cost, so OSPF uses it only when a main link is down
- **Fast failure detection:** a dead neighbor is noticed after 4 seconds, not the default 40
- **Protected routing:** routers accept OSPF messages only with the right MD5 key
- **Quiet LANs:** no OSPF messages are sent to the user networks
- **One way out:** HQ tells the branches where the Internet is with a default route

## Addresses

| Place | Network | Area |
| --- | --- | --- |
| HQ LAN | 192.168.1.0/24 | 0 |
| Branch 1 LAN | 192.168.20.0/24 | 20 |
| Branch 2 LAN | 192.168.30.0/24 | 30 |
| HQ to Branch 1 | 10.0.12.0/30 | 0 |
| HQ to Branch 2 | 10.0.13.0/30 | 0 |
| Branch 1 to Branch 2 (backup) | 10.0.23.0/30 | 0 |

## What was tested

| Test | Result | Output |
| --- | --- | --- |
| Neighbors and routes | Every neighbor reached the FULL state | [01](results/01-neighbors-and-routes.txt) |
| Ping between all sites | Works, and takes the main links | [02](results/02-connectivity.txt) |
| HQ link to Branch 1 goes down | 15 pings lost, then traffic goes through Branch 2 | [03](results/03-failover.txt) |
| The link comes back | 5 of 40 pings lost, and the main path is used again | [03](results/03-failover.txt) |
| Wrong MD5 key on one side | The neighbor is dropped, and returns with the right key | [04](results/04-wrong-key.txt) |

The pings use a 200 ms interval and a 200 ms timeout. The routers are emulated on a laptop, so real hardware will give other numbers.

## How it works

OSPF adds up the cost of every link on a path and picks the lowest total. From Branch 1, the HQ LAN costs 10 + 100 = 110 over the main link. Over the backup it costs 100 + 10 + 100 = 210, so the backup waits.

HQ shuts its side of the link in the failure test. Branch 1 does not see a cable fault, because the emulated port stays up. It only stops hearing hello messages, and after 4 seconds it removes the neighbor and calculates the paths again.

The lines that matter most, from [HQ.cfg](configs/HQ.cfg):

```
interface FastEthernet0/1
 ip ospf authentication message-digest
 ip ospf network point-to-point
 ip ospf hello-interval 1
 ip ospf dead-interval 4
!
router ospf 1
 auto-cost reference-bandwidth 1000
 passive-interface default
 no passive-interface FastEthernet0/1
 default-information originate
```

## Run it

You need GNS3 and your own Cisco IOS image. Images belong to Cisco, so none is included here.

1. Clone the repository to a short path, such as `C:\labs`. Dynamips on Windows does not start from a very long path.
2. Put your c3725 image in the GNS3 images folder, under `IOS`. The project looks for `c3725-adventerprisek9-mz.124-15.T14.image`. If yours has another name, change the name in the `.gns3` file, which is plain text.
3. Open `gns3/branch-ospf-lab.gns3`, start the three routers and wait about a minute. Then start the PCs and open their consoles right away. In GNS3 2.2.61 on Windows, a PC that is not opened in its first minute stops answering. If that happens, stop it and start it again.
4. On BR1, run `show ip ospf neighbor` and `show ip route ospf`.
5. To see the failover, run `ping 192.168.1.10 -c 40` on PC-BR1, then shut down FastEthernet0/1 on HQ.

The `configs` folder has the same configs as plain text, if you want to build the lab yourself.

## Limits

- MD5 is what this IOS version supports for OSPF. Newer versions can use SHA.
- The Internet is only a loopback address on HQ.
