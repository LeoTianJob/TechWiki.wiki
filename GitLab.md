# Gitlab

## 0. Content

1. [Requirements](#Requirements)
2. [Installation](#Installation)

## 1. Requirements

The official hardware requirements is listed in [this page](https://docs.gitlab.com/ee/install/requirements.html), Please check this **`Requirement`** document before you install the gitlab.

Based on the official document, the below hardware is needed for a server.

> ## CPU
> The following is the recommended minimum CPU hardware guidance for a handful of example GitLab user base sizes.
> * **4 cores** is the **recommended** minimum number of cores and supports up to 500 users
> * 8 cores supports up to 1000 users

> ## Memory
> The following is the recommended minimum Memory hardware guidance for a handful of example GitLab user base sizes.
> * **4GB RAM** is the **required** minimum memory size and supports up to 500 users
> * 8GB RAM supports up to 1000 users

Based on my testing/experiment. The minimum hardware requirement that can run gitlab smoothly is

Hardware | Value
---- | ----
CPU  | 2 Cores
Memory | 4GB RAM

With this hardware, we don't need to add any swap space on the server.

However, based on the suggestion from the official document

> In addition to the above, we generally recommend having at least 2GB of swap on your server, even if you currently have enough available RAM. Having swap will help reduce the chance of errors occurring if your available memory changes. We also recommend configuring the kernel’s swappiness setting to a low value like 10 to make the most of your RAM while still having the swap available when needed.

We'd better to add a swap space on the server. (*Reference*: [How to add swap space on ubuntu 18.04](https://linuxize.com/post/how-to-add-swap-space-on-ubuntu-18-04/))


With adding swap space (at leaset 2 GB) on linux server, the machine with below hardware can also run the gitlab.

Hardware | Value
---- | ----
CPU  | 1 Cores
Memory | 1GB RAM
Swap | 4GB

Hardware | Value
---- | ----
CPU  | 1 Cores
Memory | 1GB RAM
Swap | 2GB

## 2. Installation