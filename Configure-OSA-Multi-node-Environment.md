# Introduction
In April of 2016, we deployed openstack-ansible on a 5-node cluster. In doing so, we followed the instructions that can be found at [http://docs.openstack.org/developer/openstack-ansible/liberty/install-guide/index.html](http://docs.openstack.org/developer/openstack-ansible/liberty/install-guide/index.html). As you can see, we were using the Liberty distro (tag 12.0.10).

The minimum deployment recommended in the document, above, is as follows:
* 3 infrastructure (a.k.a. controller) nodes
* 1 logging node
* 1 compute node

One of the infrastructure hosts (infra1) doubled as the deployment host. The deployment host is where the openstack-ansible code is cloned, ansible is installed, and the playbooks are run to accomplish the deployment.

In this wiki, we will not attempt to re-create all the installation steps. Instead, it is our goal to highlight areas where the documentation is incomplete or misleading. This document is generally **NOT** maintained. It is your responsibility to make sure you are following the proper documentation. This wiki is provided as a guide, not a recipe or rule book.

# Configuration
## VM configuration
We created our 5 nodes as Ubuntu 14.04 Server VMs running under KVM on a bare-metal host that also was running Ubuntu 14.04 Server. KVM was configured for the following virtual neworks:
* "data" network, NAT-enabled, DHCP-enabled, addresses 192.168.1.200-254 set aside for static IPs
* "system" network, no NAT, no DHCP

Each VM was configured to have the following resources:
* 100 GB Disk
* 4096 MB RAM
* 2 CPU
* 2 vNICs
 * eth0 was on the "data" network
 * eth1 was on the "system" network

## Node Network Configuration
The openstack-ansible installation document describes a general network configuration for each node. This configuration must be done manually on each node prior to playbooks being run. We will not repeat the details of that description in this wiki. It is important to note, however, that the description in the installation guide assumes that the installer will be following best-practices using bonded interfaces. For our deployment, we did not use bonded interfaces. In a manner of speaking, we used 'eth0' instead of 'bond0' and 'eth1' instead of 'bond1' as described in the guide. The result was a set of /etc/network/interfaces files that were nearly identical on each of the 5 nodes. The only difference between the files were the static IP addresses. For infra1, the static IP addresses ended with '.11'. For infra2, the static IP addresses ended with '.12'. And so on.

A simplified diagram of the setup is shown, below:

![Network Topology](https://github.com/nuagenetworks/nuage-openstack-ansible/wiki/NetworkTopoRackspaceOSA.png)


Here is a sample /etc/network/interfaces file, taken from infra1:

    # This file describes the network interfaces available on your system
    # and how to activate them. For more information, see interfaces(5).
    # The loopback network interface
    auto lo
    iface lo inet loopback

    # The data network interface
    auto eth0
    iface eth0 inet static
        address 192.168.1.201
        gateway 192.168.1.1
        netmask 255.255.255.0
        dns-nameservers 192.168.1.1 128.251.10.29 128.251.10.125

    # The system network interface
    auto eth1
    iface eth1 inet manual

    # Container management VLAN interface
    iface eth0.10 inet manual
        vlan-raw-device eth0

    # OpenStack Networking VXLAN (tunnel/overlay) VLAN interface
    iface eth1.30 inet manual
        vlan-raw-device eth1

    # Storage network VLAN interface (optional)
    iface eth0.20 inet manual
        vlan-raw-device eth0

    # Container management bridge
    auto br-mgmt
    iface br-mgmt inet static
        bridge_stp off
        bridge_waitport 0
        bridge_fd 0
        offload-sg off
        # Bridge port references tagged interface
        bridge_ports eth0.10
        address 172.29.236.11
        netmask 255.255.252.0
        dns-nameservers 128.251.10.29 128.251.10.125

    # OpenStack Networking VXLAN (tunnel/overlay) bridge
    auto br-vxlan
    iface br-vxlan inet static
        bridge_stp off
        bridge_waitport 0
        bridge_fd 0
        offload-sg off
        # Bridge port references tagged interface
        bridge_ports eth1.30
        address 172.29.240.11
        netmask 255.255.252.0

    # OpenStack Networking VLAN bridge
    auto br-vlan
    iface br-vlan inet manual
        bridge_stp off
        bridge_waitport 0
        bridge_fd 0
        offload-sg off
        # Bridge port references untagged interface
        bridge_ports eth1

    # Storage bridge (optional)
    auto br-storage
    iface br-storage inet static
        bridge_stp off
        bridge_waitport 0
        bridge_fd 0
        offload-sg off
        # Bridge port reference tagged interface
        bridge_ports eth0.20
        address 172.29.244.11
        netmask 255.255.252.0 

## user_secrets.yml
It is easy to miss the openstack-ansible install guide's instructions on the configuration of /etc/openstack_deploy/user_secrets.yml file. By default, the file has no passwords. If you don't update them your deployment will eventually fail due to a lack of permissions. You can avoid this by following the instructions: [http://docs.openstack.org/developer/openstack-ansible/liberty/install-guide/configure-creds.html](http://docs.openstack.org/developer/openstack-ansible/liberty/install-guide/configure-creds.html)

## Load Balancer, haproxy, and repo servers
The openstack-ansible installation docs say that as a best practice we must deploy a load-balancer. But the docs also make a vague statement that we can use haproxy for test and PoC environments. The docs are not very clear on the implications of this.

Each node will use its Container Management bridge network during the deployment for various operations. For example, when a container on a node wants to do a pip install, it tries to contact the pypi server using the IP address that you define for internal_lb_vip_address in the /etc/openstack_deploy/openstack_user_config.yml file. If you don't have a real load balancer IP, you must use the container management IP address of the haproxy server you are using. In our case, infra1 served as the haproxy server.

Now, for the haproxy server to work as a load balancer in this pip case, you must designate the infrastructure nodes as repo nodes. This will allow haproxy to be configured to forward pip requests to one of the infrastructure hosts as server.

To accomplish these things, we had to ensure that the following parameters were configured in the /etc/openstack_deploy/openstack_user_config.yml file. Note that this is not the complete file. Snippets are shown for your reference:

    #
    # Define three shared infrastructure hosts:
    #
    shared-infra_hosts:
      infra1:
        ip: 172.29.236.11
      infra2:
        ip: 172.29.236.12
      infra3:
        ip: 172.29.236.13
    #
    # Define haproxy host:
    #
    haproxy_hosts:
      infra1:
        ip: 172.29.236.11
    #
    # Define three package repository hosts:
    #
    repo-infra_hosts:
      infra1:
        ip: 172.29.236.11
      infra2:
        ip: 172.29.236.12
      infra3:
        ip: 172.29.236.13
    #
    # Define global overrides
    #
    global_overrides:
      internal_lb_vip_address: 172.29.236.11
      external_lb_vip_address: 172.29.236.11

**Important note:**
The openstack-ansible install guide is not terribly clear on when and if the haproxy stuff gets installed. The haxproxy-install.yml playbook must be run after host setup but before infrastructure setup. The order of playbooks should be:
1. openstack-ansible setup-hosts.yml
2. openstack-ansible haproxy-install.yml
3. openstack-ansible setup-infrasctructure.yml

## Logging
The openstack-ansible docs, in general, aren't clear on how to enable logging during an ansible playbook run. The simplest way we found was to edit /opt/openstack-ansible/playbooks/ansible.cfg and add a single line. For example:

    log_path = /opt/openstack-ansible/playbooks/ansible.log

## Verbose
The openstack-ansible command accommodates different levels of verbosity. If you append '-v', '-vv', '-vvv', or '-vvvv' to the command to run a playbook you get increasing levels of verbosity in the output and in the logs. '-vvvv' is the highest level and includes connectivity information.

## Failure
When a failure running a playbook occurs, ansible deposits a file in your ~ folder. This file can be used on the next playbook run to limit what ansible will redo. If used, openstack-ansible won't redo some operations that had completed successfully. The syntax for using this requires that you add something like the following to your command line:

    --limit @/home/ubuntu/setup-hosts.retry

The example, above, is following a failure while running the setup-hosts.yml playbook.

Note that some playbooks are nothing more than execution of a list of other playbooks. setup-hosts, for example, executes:

* openstack-hosts-setup.yml
* lxc-hosts-setup.yml
* lxc-containers-create.yml

This example is illustrative of a couple of things that can be useful during debugging.

First, to reduce the time required to re-try things, you can simply re-execute the sub-playbook where the failure occurred instead of running all 3.

Second, some playbooks have compliments. If you look on disk, you can find both lxc-containers-create.yml **and** lxc-containers-destroy.yml. You can "start over" by running destroy and re-running create. 

## --limit
--limit is a command line option that can be used to reduce the scope of the execution of a playbook. Using the "destroy" example, above, one can limit the scope of lxc-containers-destroy.yml with the following example:

    openstack-ansible lxc-containers-destroy.yml --limit keystone_all

This example would destroy all the keystone containers, leaving all other containers intact.
     
