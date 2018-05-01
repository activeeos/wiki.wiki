# Infrastructure Architecture

## Clouds

We will run two block producers on each of three different clouds:
- AWS
- Azure
- Google

Using multiple clouds ensures decentralization, so problems are always
confined to a single cloud. The block producers will be configured to
automatically failover between themselves, even crossing cloud
boundaries. If necessary, we could support additional clouds, further
decentralizing the architecture.

## Software

### Kubernetes

We will host all of our software on Kubernetes clusters running on
each cloud. This facilitates deployment and maintenance since we'll
have an identical way of deploying to all three clouds.

### ETCD

ETCD will be used to implement cross-datacenter failover for the block
producing nodes. ETCD data will be replicated between all datacenters
and perform leadership election between all of the standby block
producing nodes.

### IPSEC

Each datacenter will feature a high availability VPN connection to
each of the other datacenters.

## Custom software

Some custom software will be necessary in order to run this
infrastructure. All of this software will be open-sourced and made
available to the community.

### EOS Helm Chart

This will enable easy node producer deployment and lifecycle
management with Kubernetes.

### EOS process monitor

This is an application that will monitor the block producer process
and enable leadership election cross-datacenter.
