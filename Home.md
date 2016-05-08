Welcome to the docker-mesos-marathon-consul-zoo wiki!

Setting up a Mesos and Marathon Cluster

Introduction

This tutorial will walk you through setting up a cluster which includes Apache Mesos and Marathon.

In this tutorial, we assume that you are deploying masters and slaves in a fault-tolerant way to multiple discrete hosts.

Master Node Setup
Slave Node Setup
Verifying Installation
Next Steps

Master Nodes Setup
RedHat 7 / CentOS 7

# Add the repository
sudo rpm -Uvh http://repos.mesosphere.com/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm

Install
RedHat 7 / CentOS 7:

sudo yum -y install mesos marathon
Since this package doesn't install ZooKeeper, you can install it as follows:

sudo yum -y install mesosphere-zookeeper

Configuration

For more details on the default configuration see Mesos Packages.

ZooKeeper

Setting ID

RedHat 7 / CentOS 7:

Set /var/lib/zookeeper/myid to a unique integer between 1 and 255 on each node.

Server Addresses

Append the following values to /etc/zookeeper/conf/zoo.cfg on each node, replacing the IP addresses with your own:

server.1=1.1.1.1:2888:3888
server.2=2.2.2.2:2888:3888
server.3=3.3.3.3:2888:3888

Start ZooKeeper

RedHat 7 / CentOS 7:

sudo systemctl start zookeeper
Mesos & Marathon

ZooKeeper

On each node, replacing the IP addresses below with each master's IP address, set /etc/mesos/zk to:

zk://1.1.1.1:2181,2.2.2.2:2181,3.3.3.3:2181/mesos
Quorum

Set /etc/mesos-master/quorum on each master node to a number greater than the number of masters divided by 2. For example, the optimal quorum size for a five node master cluster would be 3. In this case, there are three masters and the quorum size should be set to 2 on each node.

2
Hostname (optional)

If you're unable to resolve the hostname of the machine directly (e.g., if on a different network or using a VPN), set /etc/mesos-master/hostname to a value that you can resolve, for example, an externally accessible IP address or DNS hostname. This will ensure all links from the Mesos console work correctly.

You will also want to set this property in /etc/marathon/conf/hostname.

Disable mesos-slave service

On RedHat 7 / Centos 7:

systemctl stop mesos-slave.service
systemctl disable mesos-slave.service

Restart Services

You need to bring each service up on the set of master nodes at roughly the same time. Bring up Mesos master:

On Ubuntu / Debian / Redhat 7 / Centos 7:

sudo service mesos-master restart

Then restart Marathon:

On Ubuntu / Debian / Redhat 7 / Centos 7:

sudo service marathon restart



-------------
Slave Node Setup

Package Installation

Run a number of slaves that is proportional to your workload. It's very easy to add slaves later to a Mesos cluster.

Setup Repositories

RedHat 7 / CentOS 7

# Add the repository
sudo rpm -Uvh http://repos.mesosphere.com/el/7/noarch/RPMS/mesosphere-el-repo-7-1.noarch.rpm

RedHat / CentOS:

sudo yum -y install mesos
Configuration

Mesos

ZooKeeper

On each node, replacing the IP addresses below with each master's IP address, set /etc/mesos/zk to:

zk://1.1.1.1:2181,2.2.2.2:2181,3.3.3.3:2181/mesos
Hostname (optional)

If you're unable to resolve the hostname of the machine directly (e.g., if on a different network or using a VPN), set /etc/mesos-slave/hostname to a value that you can resolve, for example, an externally accessible IP address or DNS hostname. This will ensure all links from the Mesos console work correctly.

Disable mesos-master service

On RedHat 7 / CentOS 7:

sudo systemctl stop mesos-master.service
sudo systemctl disable mesos-master.service
Start Services

Restart mesos-slave on each node to use the new configuration:

On Ubuntu / Debian / Redhat 7 / Centos 7:

sudo service mesos-slave restart

Verifying Installation

If the packages were installed and configured correctly, you should be able to access the Mesos console at http://<master-ip>:5050 and the Marathon console at http://<master-ip>:8080 (where <master-ip> is any of the master IP addresses).

Another quick way to verify your cluster works is to launch a task through mesos-execute from any of the newly provisioned nodes:

MASTER=$(mesos-resolve `cat /etc/mesos/zk`)
mesos-execute --master=$MASTER --name="cluster-test" --command="sleep 5"
Besides the console output, which will show a task being created and changing status to RUNNING and then FINISHED, you should also see a newly terminated framework on the frameworks page of the Mesos console.