Once you are done with the topology structure, you can adjust each particular layer via the wizard’s central part. Let’s review the available options from the top to the bottom of the section.

**1.** You can toggle a layer **on/off**, as well as provide a custom alias for it.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-10.png)

**2.** Configure the automatic vertical scaling by setting the number of reserved and dynamic cloudlets (1 cloudlet = **128MiB** of RAM and **400MHz** of CPU) for the nodes within the layer. Think of it as a minimum and maximum CPU & RAM capacities per server. Only consumed resources will be charged.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-11.png)

**3.** The _**Horizontal Scaling**_ part allows defining several nodes within the layer and choosing a preferred scaling mode (stateful or stateless).

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-12.png)

If needed, you can use the drop-down lists to change stack and engine type/versions. In case of adjusting an existing environment, these lists will redirect to the container redeploy dialog to apply changes.

**4.** Next, you need to configure additional settings.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-13.png)

The list may vary depending on the particular stack and account permissions:

* **Auto-Clustering** - automatic clusterization for some CirrusGrid certified templates. Additional fields can appear after activation, e.g. scheme selection (master-slave, master-master, or galera) for the database cluster.
* **Disk Limit** - an amount of disk space reserved per node. The dedicated Shared Storage containers are usually provided with enlarged storage capacity.
* **Sequential restart delay** - a delay between the restart operation completion on one node and start on the other. It is used to avoid downtime, ensuring that at least one server is active. You can set it to "-1" for the simultaneous restart of all nodes within the layer.
* **High-Availability** - automated session replication for the Tomcat and TomEE application servers.
* **Public IPv4/IPv6** - attach the specified number of external IP addresses to each node within the layer
    
**5.** At the bottom of the section, you can find buttons to the container configuration tools:

* **Variables** - review and manage a list of the environment variables for the current layer.
* **Links** - interconnect layers inside the environment
* **Volumes** - manage a list of the data volumes to ensure files integrity during container lifecycle.
* **Ports** - view information about containers' ports.
* **CMD / Entry Point** - configure containers' Entry Point and Run Command

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-14.png)

If you need more information, you may contact support at https://www.qloud.my/contact-us/

Source: https://www.qloud.my/setting-up-environment-with-cirrusgrid-multi-cloud-paas/