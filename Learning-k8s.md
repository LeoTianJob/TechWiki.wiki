# K8S Interview Questions

1.  What is a Pod?

    Pods are the smallest, most basic deployable objects in Kubernetes. A Pod represents a single instance of a running process in your cluster.

    Pods contain one or more containers, such as Docker containers. When a Pod runs multiple containers, the containers are managed as a single entity and share the Pod's resources. Generally, running multiple containers in a single Pod is an advanced use case.

    - Group of 1 or more containers
    - represents a running process
    - Share network and volumes
    - Never Create Pods on its own. Use Controllers Instead.
    - Ephemeral and Disposable

2.  Containers in the Pods

    - Main Container

      One Pod always has one main container, main container represents your application

    - Init Container

      One Pod can contains one or more init containers, which are run before the app contaienrs are started.

      Init containers are exactly like regular containers, except:

      - Init containers always run to completion.
      - Each init container must complete successfully before the next one starts.

    - Side Container

      Side Containers are containers which add proxy to your main container.

3.  Never use port on its own.

    Use Deployments to manage release of new application

4.  Never to create RelicaSets on its own, always to use deployment.

5.  Control Loops

    ReplicaSets implemet a background control loop that checks the desired number of pods are always present on the cluster

6.  Services

    Never use port forwarding, instead use services.
    Never rely on pod ip address, because this ip address can be changed once scale up or down. Use service instead because service comes with a stable IP address, stable DNS name and Stable Port.

7.  Types of Service

    - ClusterIP

      Default Kubernetes service, only internal access, not external

    - NodePort
    - ExternalName
    - LoadBalancer

      Standard way of exposing applications to the internet
      Create a load balancer per service
