Steps to run the Nuage OSA ansible scripts:

Before you run any of the below ansible scripts; first make sure you have your OSA multi-node environment set up as per the wiki page:    

https://github.mv.usa.alcatel.com/rparulek/NuageRackspaceLibertyAnsible/wiki/Configure-OSA-Multi-node-Environment   

Also make sure you have your Nuage VSD/VSC components up and running and integrated in your OSA multi-node cluster before you start running the ansible scripts. Refer to the Nuage VSP Install guide to get your VSD/VSC configurations and nodes up and running

1) Running Nuage VRS playbooks:

- These playbooks will run as post-patch ONLY when Rackspace is done with it's base Openstack deployment.

- I have pushed these playbooks to our nuagenetworks-github page: https://github.com/nuagenetworks/nuage-openstack-ansible .

- To run these playbooks; just clone the repository to your deployment host on Rackspace cluster under "/opt/openstack-ansible" directory where your OSA neutron code will be residing.

- Then copy the user variables file under "/etc/user_nuage_vars.yml" in the cloned folder to your "/etc/openstack_deploy" folder on your deployment host. Make sure you update all parameters in this file like VSC IP, nuage VRS debians repo etc as per your environment.

- Then from the "nuage_playbooks" directory; run "sudo openstack-ansible nuage_all.yml". These playbooks will setup all our VRS along with nuage-metadata-agent configurations on compute targets.


2) Running Nuage neutron ansible changes as a part of Rackspace OSA: (This step assumes you already have a VSD and VSC up and running on the proper network where OS nodes can communicate with VSP)

- Clone the upstream openstack-ansible repository on to your deployment host under /opt/openstack-ansible folder. Currently for stable deployments; make sure you are using "liberty" branch of the following repository:    

https://github.com/openstack/openstack-ansible

Now since Nuage Neutron plugin changes have NOT been back-ported to Liberty OSA code; there is a need to manually apply a patch/diff of Nuage Neutron changes before the Nuage Neutron enabled OSA deployment is done. For obtaining this Nuage Neutron plugin patch along with Nuage Networks VSP software packages, user documentation and licenses; please reach out with a query to info@nuagenetworks.net **NOTE: This manual patching of Nuage Neutron plugin changes are ONLY required to be done for Liberty OSA Nuage deployments; post Liberty releases Nuage Neutron changes will be a part of upstream OSA**   

- Copy the "etc/user_nuage_neutron.yml" file which could be found under the "etc" folder in VRS playbooks folder you cloned earlier and copy this file to your "/etc/openstack_deploy" on your deployment host. This file will make sure "nuage" will be used as core plugin for neutron configurations in Rackspace OSA deployment.

- Now in your /etc/openstack_deploy folder in "/etc/user_variables.yml" file; add the following lines:

pip_links:
  - { name: "openstack_release", link: "{{ openstack_repo_url }}/os-releases/{{ openstack_release }}/" }
  - { name: "nuage_repo", link: "http://135.227.146.142/links/" }

These lines make sure that nuage neutron packages which have been hosted on "http://135.227.146.142/links" local web-server will be used for nuage neutron packages installation during deployment. This is a requirement because by default for all Openstack configurations/installations; Rackspace makes use of "pip" installs which mandate the use of "whl" packages. Currently; I have hosted the required "whl" packages on a ovs-5 web-server in MV network. If you have your own local server set-up; feel free to use that and accordingly update the above line instead of the "135.227.146.142" one.

NOTE: For this step; I have assumed my local web-server "http://135.227.146.142/links/" as seen in the "pip_links" option above. If you wish to use your own local server; you need to accordingly modify the IP address in the above url. Also, please make sure your local server is hosting neutron packages in "whl" format as OSA uses pip installs for Openstack environment setup.

Also the "links" folder you see in the url above is a symlink to the directory hosting your whl packages. To create such a symlink; these are the steps:

-> Create a folder called "links" at the root your web-server; in above case at "http://135.227.146.142"

-> Make sure you have your "whl" packages copied to some location on this web-server; for eg as follows:
   - http://135.227.146.142/packages/neutron/liberty/nuage-openstack-neutron/nuage-openstack-neutron-3.2.7-py2-   none-any.whl
   - http://135.227.146.142/packages/neutron/liberty/nuage-openstack-neutronclient/nuage-openstack-neutronclient-3.2.7-py2-none-any.whl
   - http://135.227.146.142/packages/neutron/liberty/nuagenetlib/nuagenetlib-3.2.7-py2-none-any.whl

->  Now change directory to your "links" folder and do: find ../packages/neutron -name "*.whl"   

The output of this command will be something like this:
../packages/neutron/liberty/nuage-openstack-neutron/nuage-openstack-neutron-3.2.7-py2-none-any.whl
../packages/neutron/liberty/nuage-openstack-neutronclient/nuage-openstack-neutronclient-3.2.7-py2-none-any.whl
../packages/neutron/liberty/nuagenetlib/nuagenetlib-3.2.7-py2-none-any.whl

-> Now again from your "links" folder; do this: find ../packages/neutron -name "*.whl" -exec ln -fs {} . ';'   

This step will create a symlink for your neutron whl packages as below:

root@ovs-5:/var/www/html/links# ls -al
total 20
drwxrwxrwx  2 root root 4096 Mar 14 06:25 .
drwxr-xr-x 15 root root 4096 Mar 14 06:14 ..
lrwxrwxrwx  1 root root   74 Mar 14 06:25 nuagenetlib-3.2.7-py2-none-any.whl -> ../packages/neutron/liberty/nuagenetlib/nuagenetlib-3.2.7-py2-none-any.whl
lrwxrwxrwx  1 root root   98 Mar 14 06:25 nuage-openstack-neutron-3.2.7-py2-none-any.whl -> ../packages/neutron/liberty/nuage-openstack-neutron/nuage-openstack-neutron-3.2.7-py2-none-any.whl
lrwxrwxrwx  1 root root  110 Mar 14 06:25 nuage-openstack-neutronclient-3.2.7-py2-none-any.whl -> ../packages/neutron/liberty/nuage-openstack-neutronclient/nuage-openstack-neutronclient-3.2.7-py2-none-any.whl

-> Remember; we need are needing to setup such a local pypi web-server because Nuage does not have it's neutron whl packages posted at "pypi.org" for OSA to pull it directly from there during deployment; hence we set up our local web-server hosting these "whl" packages.

- Also add the following line to your "/etc/openstack_deploy/user_variables.yml" file:  

   nova_network_type: "nuage"

Also make sure; you remove this parameter from your "/etc/openstack_deploy/user_nuage_vars.yml" file to avoid duplicate declaration of parameter variables. This line was temporarily added to the "user_nuage_vars.yml" file just for record.  

- Also make sure; you have updated the VSD-IP in the user_nuage_vars.yml file under "/etc/openstack_deploy" folder on your host. You will also need to pre-generate a CMS-ID using your VSD and populate the cms-id that got generated in your "user_nuage_vars.yml" file. 

- After all concerned user variables have been updated in the mentioned user variables files under "/etc/openstack_deploy" folder; you can run the deployment to setup your OS environment.


**Sanity Test:**   

**NOTE: You will need to log into the "utility container" on your infra target nodes to be able to source the openrc file and use neutron cli commands to create test router/networks/subnets/vports**

1) To see if your neutron is setup correctly using nuage plugin; a quick test would be to log into your VSD web GUI and see if you are able to see the "default_net_partition_name" entity you specified in your user_nuage_vars.yml file before deployment.   

2) The next test would be creating test domain/network/subnets and verifying they get created and are seen on your VSD web GUI. You can use the following shell script to create networks/subnets/router:    

https://github.mv.usa.alcatel.com/Integration/Common-Utils/blob/master/Nuage_VSP_Util/spawn_vm.sh    

NOTE: Execute the above script only till "line 47" to only create networks/subnets/router. The next lines will help you to create ports for your VMs which you should be able to create after you have run your VRS playbooks and your VRS is up and running. 