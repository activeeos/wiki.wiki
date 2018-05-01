This document describes the architecture of the cloud infrastructure
that will run Active EOS's block producers.

## Clouds

We will run two block producers on each of three different public
clouds:
- AWS
- Azure
- Google

Using multiple clouds ensures decentralization, so problems are always
confined to a single cloud. The block producers will be configured to
automatically failover between themselves, even crossing cloud
boundaries. If necessary, we could support additional clouds, further
decentralizing the architecture.

## Components

We'll be utilizing off the shelf open-source and cloud tools to build
out the infrastructure.

### Kubernetes

We will host all of our software on Kubernetes clusters running on
each cloud. This facilitates deployment and maintenance since we'll
have an identical way of administrating and deploying node producers
to all three clouds.

### etcd

etcd will be used to implement cross-datacenter failover for the block
producing nodes.

### IPsec VPNs

Each datacenter will feature a high availability IPSec VPN connection
(AWS Managed VPN, etc.)  to each of the other clouds using the native
VPN solution for each cloud.

## Custom software

Some custom software will be necessary in order to build out this
infrastructure. All of this software will be open-sourced and made
available to the community.

### EOS Helm Chart for Kubernetes

This will enable easy node producer deployment and lifecycle
management on Kubernetes.

### EOS process monitor

This is an application that will monitor the block producer process
and enable fail-over with etcd.
