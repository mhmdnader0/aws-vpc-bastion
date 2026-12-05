[README (2).md](https://github.com/user-attachments/files/35910717/README.2.md)

# AWS VPC Network Design: Public/Private Subnets with a Bastion Host

A custom VPC in eu-north-1 with a public and a private subnet. The private server has no public IP and no route to the internet, and can only be reached through a bastion host.

## Architecture

```
                 Internet
                    │
             Internet Gateway
                    │
┌───────────────────┼─────────────── VPC 10.0.0.0/16 ───────────┐
│                   │                                            │
│   Public subnet 10.0.1.0/24          Private subnet 10.0.2.0/24│
│   route: 0.0.0.0/0 → IGW             route: local only         │
│   ┌──────────────┐                   ┌──────────────────┐      │
│   │ Bastion host │ ── SSH (22) ────► │  Private server  │      │
│   │ (public IP)  │                   │  (no public IP)  │      │
│   └──────────────┘                   └──────────────────┘      │
│     bastion-sg                         private-sg              │
└────────────────────────────────────────────────────────────────┘
```

**Region:** eu-north-1 (one availability zone, `eu-north-1a`) | **Instances:** Amazon Linux 2023, t3.micro

## Components

| Component | Configuration |
|---|---|
| VPC | `10.0.0.0/16`, DNS hostnames enabled |
| Public subnet | `10.0.1.0/24`, auto-assign public IPv4 on |
| Private subnet | `10.0.2.0/24`, auto-assign public IPv4 off |
| Internet gateway | Attached to the VPC |
| `public-rt` | `0.0.0.0/0 → igw`, plus the local route; associated with the public subnet |
| `private-rt` | Local route only; associated with the private subnet |

## Security groups

| Group | Inbound rule | Source |
|---|---|---|
| `bastion-sg` | SSH (22) | My IP only (`/32`) |
| `private-sg` | SSH (22) | `bastion-sg` |
| `private-sg` | All ICMP IPv4 | `bastion-sg` |

Referencing a security group as the source means only instances in `bastion-sg` can connect, whatever their IP address is.

## Connecting through the bastion

Add this to `~/.ssh/config`:

```
Host bastion
  HostName <bastion-public-ip>
  User ec2-user
  IdentityFile ~/.ssh/<key>.pem

Host private
  HostName <private-server-private-ip>
  User ec2-user
  IdentityFile ~/.ssh/<key>.pem
  ProxyJump bastion
```

Then `ssh private` connects through the bastion in one command.

## Tests and results

| Test | From | Result |
|---|---|---|
| `ssh private` (via ProxyJump) | My computer | Connected |
| `ping 10.0.2.x` | Bastion → private | Replies, 0% loss |
| `curl -m 5 https://example.com` | Private server | **Timed out**: no internet route |
| `ping 10.0.1.x` | Private → bastion | 100% loss (see note) |

**Note on the failed ping:** `bastion-sg` only allows SSH from my IP, so it drops ICMP from the private server. The rules apply per direction, and I kept it that way on purpose, since it's the stricter design.

## Screenshots

**Public route table:** `0.0.0.0/0` goes to the internet gateway.

![Public route table](public-route-table.png)

**Bastion security group:** SSH from a single IP only.

![Bastion security group](bastion-sg.png)

**Private security group:** SSH and ICMP only from the bastion's security group.

![Private security group](private-sg.png)

**Private server has no internet access:** the request times out.

![Private server internet test](private-tests.png)

## What I learned

- A subnet is "public" only because its route table sends `0.0.0.0/0` to an internet gateway.
- Security groups are directional, and referencing another group is cleaner than using IP ranges.
- `ProxyJump` in the SSH config makes reaching private hosts a single command.
- On Windows, Notepad can save the SSH config as `config.txt`, and SSH then ignores it.

## Cost notes

The VPC, subnets, route tables, internet gateway and security groups are free. The two instances and the bastion's public IPv4 address are billed per hour while they exist. I did not add a NAT gateway, which would be billed even when idle.

## Cleanup

1. Terminate both instances.
2. Detach and delete the internet gateway.
3. Delete the VPC (this removes the subnets, route tables and security groups).
4. Delete the key pair if it isn't used elsewhere.
