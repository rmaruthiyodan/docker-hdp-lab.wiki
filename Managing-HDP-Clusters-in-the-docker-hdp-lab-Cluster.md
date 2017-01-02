#Managing HDP clusters inside the docker cluster setup

#####How to Create and Manage a new HDP Cluster  

1) Login to one of the servers in Docker-HDP-Lab Cluster.  

2) Build Ambari Image:
The Docker Host would maintain Ambari-server and Ambari-agent images of various versions (currently for centos6 based).  
And we need to prepare the images for each of the required version.

Either download the Ambari install tarball file locally (as in (a)) Or directly use public repository (directly (b))  
 
..(a) Download the file on the LOCAL_REPO node (as given in /etc/docker-hdp-lab.conf)   

	# cd /var/www/html/repo  
	# nohup wget http://public-repo-1.hortonworks.com/ambari/centos6/2.x/updates/2.2.2.0/ambari-2.2.2.0-centos6.tar.gz &  

	Extract the file once the Download is finished (monitor nohup.out file for the progress)  
	# tar -xf ambari-2.2.2.0-centos6.tar.gz  
  
..(b) Run the build_image.sh command, by Specifying the Ambari version along with the Repository Base URL:
 Execute:

	# source /etc/docker-hdp-lab.conf  
	# nohup ./build_image.sh 2.2.2.0 http://$LOCAL_REPO_NODE/AMBARI-2.2.2.0/centos6/2.2.2.0-460/ &  

	Or Using the direct public repo  

	# nohup ./build_image.sh 2.2.2.0 http://public-repo-1.hortonworks.com/ambari/centos6/2.x/updates/2.2.2.0 &  


Monitor "nohup.out" for completion. It will take more than an hour for the first image. And the subsequent image builds will be faster since it would use the existing layers.

3) Setup the HDP cluster properties:

	# mkdir first_cluster
	# cp docker-hdp-lab/cluster.props  first_cluster/cluster.props

4) Edit the cluster.props file and set the variables as appropriate:  

	# vi cluster.props    
	^^^—> Inside cluster.props, replace the username with your name (without space) and change clustername & hostnames for every new cluster.  

Change the following properties in the file:  

---

> USERNAME=\<username\>  
> CLUSTERNAME=\<name of the cluster\>  
> CLUSTER_VERSION=\<version of the cluster\>  
> HOST[1-4]=\<name your hosts\>  
> HOST[1-4]_SERVICES=\<add services that you need\>   

---  

5) Create a new cluster:  

	# create_cluster.sh cluster.props  

6) Get the IPs of the cluster nodes:  

	# show_cluster.sh <username> 

7) Open the Ambari Server UI in the browswer:  
http://\<IP\>:8080    —> Login as admin / admin (default)  
  
For instructions on how to directly reach the instance IPs from the laptop, refer the section at the bottom of this page - https://github.com/rmaruthiyodan/docker-hdp-lab/wiki/_new#how-to-access-the-instances-directly-from-your-laptopdesktop

8) Add a new node to an existing cluster:  

	# add_clusternode.sh <username-clustername> <nodename>
	Example:: add_clusternode.sh   ratish-hdp234  n5.hwxblr.com  

9) To stop the cluster to be started later:  

	# stop_cluster.sh <username-clustername>  

10) To start a previously stopped cluster:  

	# start_cluster.sh <username-clustername>  

10) To Delete a cluster:  

	# stop_cluster.sh <username-clustername>  
	# delete_cluster.sh <username-clustername>  

Note: All the Instances have root password set to “hadoop"


-----   

#####How to Access the Instances directly from your laptop/desktop:

The Docker Instances are part of an isolated network and are not reachable directly from the laptop/desktop machines.  
And direct access to the instances is important in order to access UIs of Ambari/NN/RM/HBaseMaster and several other services.  
  
Follow one of these steps in order to reach the instances directly:

(A) Add a route, if the laptop and the servers are part of the same network  

	(On MAC)# sudo route add -net 10.0.5.0/24 -gateway <IP_Address_of_SWARM_MANAGER>    
	(On Linux)# route add -net 10.0.5.0/24 gw <IP_Address_of_SWARM_MANAGER>  

(B) Use VNC viewer at the client machine and run vncserver on one of the docker host machines.

(C) Use ssh tunneling to reach the required port (such as Ambari-Server UI) directly from your laptop:  

	Run the following command on the laptop:  
	# ssh -L 8888:ambari-server-ip:8080 root@10.200.8.196  
	(Login to the server and keep the ssh session open)  

Once the ssh tunnel is created, use the browser, to reach the Ambari UI using the address like:
http://localhost:8888   

(D) Use a IPIP Tunnel when connecting over “VPN”:
Download the maggie_tunnel.sh script to your laptop:

  # curl https://raw.githubusercontent.com/rmaruthiyodan/docker-hdp-lab/master/maggie_tunnel.sh -o maggie_tunnel.sh 
  # chmod +x maggie_tunnel.sh

- Edit the Server HostName in the script
- And then run it as:
  # ./maggie_tunnel.sh
The script would ask first for the Server password and then for your laptop’s user password.
This Allows you access Docker Instance IPs (in the range of 10.0.5.0/24) directly from your laptop.

E) Run a SOCK proxy over ssh to access the Instance IPs directly:
- On your laptop, run the command:    # ssh -D 8088 root@<Any-Docker-Host>

- Edit Proxy settings of the browser and add “socks proxy”  as:
IP:  127.0.0.1      Port: 8088 

- Add  exclude domain in the bottom part of that settings to exclude:  *.com, *.net, *.in, *.org    (& more as you remember)
- Now Open the browser and access the Instance IP directly, for example:
http://10.0.5.50:50070   (for NN UI access)
<< Remember to remove the proxy if some websites fails to work since they are not falling under exclusion list >>

