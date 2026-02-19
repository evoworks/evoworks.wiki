# Intro to Awarnach
## Why clusters exist
Computers have a finite amount of resources to perform the calculations that make programs run.

RAM is required for temporary storage of information that programs need fast access to, while CPU cores perform the work of executing instructions and making calculations.

When the programs running on a computer need more of these resources than the system has access to, the system will get slow, or in worst cases, programs may start to crash.

This is because instructions from a program might not be able to access a CPU core to be executed in time because all cores are busy processing something else, or there is no RAM available to store the required information, meaning it has to be retrieved from slower hard drive memory. This hard drive memory is referred to as "swap memory", and comes from a portion of your hard drive space that is reserved as a "swap partition". 

Cluster offer many solutions for computational needs.

1) By pooling resources from multiple interconnected systems (nodes), we can access more resources.
2) Cluster resources can be scaled by adding additional nodes instead of needing to upgrade existing hardware.
3) Clusters can balance resource demands between its nodes to prevent bottlenecks.
4) Clusters are typically stable. They run reliably 24/7, so are suitable for processing long jobs.
5) Clusters have built-in redundancies to mitigate the likelihood of data loss or disruption in the event of a hardware failure.

However, there are some trade-offs.

1) Clusters are shared resources, so you should be mindful of your job requirements and considerate to others who share access to the cluster.
2) For security reasons, clusters typically do not allow users to access the open internet from the cluster.
3) Clusters are often not intended to run Graphical User Interfaces (GUIs), so users must be comfortable with the UNIX command line.

## How it Works
When we connect to Awarnach, we are connecting to a "head node". A computer which handles user activity on the cluster. It is through the head node that we can send instructions through a network traffic controller, to instruct the compute nodes.

The storage is shared between the head node and the compute nodes, meaning the compute nodes and head nodes will have access to the same files in the same locations.

![clusterdiagram](https://github.com/user-attachments/assets/c640e6fb-48c0-43a4-b706-6360111e73c9)


## Awarnach Specs (OUTDATED)
Awarnach has a Sun Fire X40z master node (two dual core Opteron 2.0GHz 870 CPUs and 16GB of RAM). Currently there there are 20 compute nodes, 19 with dual core Opteron 270 CPUs (2.2GHz), 4GB of RAM, and two fast, hardware mirrored 73GB disks and one “super node” with four 12-core 6348 CPUs and 256 GB of Ram. So, there are a total of 19*2*2 + 1*12*4 = 124 cores.

Storage space is NFS mounted from our storage server: an Asus RS300-E7-PS4 1U Server with an E3-1230V2 Xeon CPU, four Intel 60GB SSD (520 Series) and an LSI 9205-8e SAS controller connecting to a Supermicro SC847E16-RJB0D1 JBOD containing 10 WD30EFRX 2TB Hard Drives in a ZFS raidz3 pool.
Storage Space, NFS and AMD

Each user's home directory is located on the storage server and nfs-mounted from the nodes.


# SSH Basics

## What is SSH
SSH (Secure Shell) is a protocol for securely providing services over a network.

It establishes a connection between a client (your computer) and a server (Awarnach). Information is exchanged as "packages" of information which are encrypted end-to-end, meaning they are encrypted before being sent over the network, and decrypted by the receiver after receiving the packet. At no point in the transfer process is the package in a "readable" state while traveling over the network.

Once an SSH connection is established, the client and server can securely establish many connections between each other simultaneously to exchange various forms of data, while benefiting from the end-to-end encryption provided by SSH.

SSH also implements user/client authentication to verify that the connection is being established between the intended client and the intended server, and checks data integrity to ensure that data has not been altered or lost during transfer.

## Connecting to Awarnach
Awarnach is hosted at ```awarnach.mathstat.dal.ca```. This looks like a web page address, but it is not.

Unlike a website, we access Awarnach over the internet using SSH. Awarnach listens for remote connections coming through the default SSH port, which is port 22. 

You can think of a port as a sort of doorway to a building. People entering the building are expected to come through the front lobby door. The fire exists are one-way, and the back door is reserved for loading/unloading. If you try to enter through the back door, you will be denied entry, so if you want to enter the building, you need to arrive at the correct door. 

### Establishing an SSH connection
To connect, you will need a username. With that, you can open your terminal and connect to Awarnach with the command: 
```
ssh <username>@awarnach.mathstat.dal.ca
```
Should you encounter any problems, the flag ```-p``` followed by a number can be used to specify which port to connect at. If your SSH client is configured to use a different default port, this might resolve your problems.
```
ssh -p 22 <username>@awarnach.mathstat.dal.ca
```
If this is your first time connecting to Awarnach, or any server, you are likely to get a prompt along the lines of "The authenticity of the host can't be established. Are you sure you want to connect? (Yes/No)". If you recall, SSH implements client/server authentication. If the client has never 'met' the server, it won't 'recognize' it. Once the client and server meet for the first time, the client will remember the server's identity for future connections.

You will want to answer "Yes" to this prompt if it is your first time connecting this client to Awarnach. If this is NOT your first time and you receive this message, you may want to verify that your connection isn't being redirected to an unintended server.

### Password
You will then be prompted for a password. The command line might not give any indication that you are typing when entering your password, this is normal.

If you plan to use Awarnach with any regularity you would do well to [set up an ssh key][URL] to avoid having to enter a password every time you want to connect.

### First login
You are now logged in at a head node. The command ```pwd``` will return the path to your home folder on the head node. If this is you first time, it is recommended to set up your own password using the command ```passwd```

To navigate the server you will need to familiarize yourself with UNIX. If this is new to you, see [UNIX 1: Basic Intro][URL] to get started. 

### Logging out
You can logout with ```logout```, or by simply closing the terminal. Your connection will be terminated after some length of inactivity.

# Conda Environments
## What are environments
The term **environment** in computing refers to the collection of hardware and software avaiable to a running system.

Your computer's available CPU resources, RAM, etc, and the software you've installed, their versions, and all of their dependencies (software tools that other software needs to use in order to run) comprise an **environment** in which computational tasks are performed.

## What is Conda
Conda is an "environment manager". It creates, modifies, exports, and imports software-implemented representations of separately isolated environments ("virtual environments").

## Why do we want an environment manager
Programs can have version-sensitive dependencies, might require detailed configuration to get working in a particular way, or might have compatibility issues with other programs.

Conda allows us to install and configure our software, and its dependencies, in an isolated environment that can be exported for reproducibility. This way, we can ensure that our software will have the intended dependencies and library versions available, will be correctly configured, and will behave consistently without causing dependency conflicts with other software on different machines. 

Further, Conda allows us to roll-back changes we make to the environment in case we install something that has unintended consequences to our software or changes our configurations.

## Using Conda
Entering ```conda``` into the terminal when logged into Awarnach will bring up a list of commands.

Some basic implementations of Conda will be covered in [Common Tools and Best Practices][URL], but the official user guide is available [here][https://docs.conda.io/projects/conda/en/latest/user-guide/index.html] which also has a  [cheatsheet][https://docs.conda.io/projects/conda/en/latest/user-guide/cheatsheet.html].