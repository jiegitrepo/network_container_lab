# EVPN-eBGP Network Lab

This project is a containerized network lab environment designed to simulate an EVPN-eBGP topology using **Containerlab** and **FRRouting (FRR)**.

## Project Overview

- **Topology:** The lab consists of four nodes: `r1`, `r2`, `n1`, and `n2`.
- **Infrastructure:** Uses `quay.io/frrouting/frr:9.0.0` for all nodes.
- **Protocols:** Configured to support BGP and OSPF through FRR.
- **Access:** Nodes are accessible via SSH (Root password: `lab123`).

## Key Files

- `mpls-lab.yaml`: The Containerlab topology definition file. It specifies the nodes, links, and container images.
- `start.sh`: The initialization script executed within each node container. It:
    - Sets up the timezone.
    - Installs and configures SSH for remote access.
    - Enables FRR daemons (`bgpd`, `ospfd`, `zebra`).
    - Starts the FRR service.
- `construct.sh`: A helper script used to generate inventory information. It extracts container names and IP addresses from Docker to create `hosts.txt` and `ips.txt`.
- `Diagram.drawio`: A visual representation of the network topology.

## Building and Running

### Deploying the Lab
To deploy the lab, use Containerlab (assuming it's installed):
```bash
sudo containerlab deploy -t mpls-lab.yaml
```

### Generating Inventory
After deployment, run the construction script to map hostnames to IP addresses:
```bash
./construct.sh
```

### Accessing Nodes
You can access nodes via Docker exec or SSH:
```bash
# Via Docker
docker exec -it clab-evpn-ebgp-lab-r1 vtysh

# Via SSH (using IPs from ips.txt)
ssh root@<node-ip>
```

### Destroying the Lab
To tear down the environment:
```bash
sudo containerlab destroy -t mpls-lab.yaml
```

## Development Conventions

- **FRR Configuration:** Configuration for FRR should ideally be persistent or managed via `vtysh`. The `start.sh` script enables the necessary daemons.
- **Static Assets:** `hosts.txt` and `ips.txt` are dynamically generated and should not be manually edited if `construct.sh` is being used.
- **Node Setup:** Any changes to the base environment setup (packages, users, daemon flags) should be reflected in `start.sh`.
