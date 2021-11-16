Follow this guide to set up your MySQL environment for the Final Project of this course. 

**VM Creation:**
1. From the GCP console, click on Compute Engine and VM instances.
1. Click on the CREATE INSTANCE button at the top of the page.
1. In the name field, replace _instance-1_ with _mysql-final-project_. This will be the name of your instance. 
1. For the region field, choose _us-central1_ and _us-central1-a_ for the zone. 
1. For the machine type, choose _n1-standard-8_.
1. In the boot disk section, change the boot disk type to _SSD persistent disk_ and _50GB_ for its size. 
1. In the Identity and API access section, make sure the service account selected is _Compute Engine default service account_. 
1. In the Access scopes field, choose _Allow full access to all Cloud APIs_. 
1. In the Firewall section, check off _Allow HTTP traffic_ and _Allow HTTPS traffic_.
1. Click the CREATE button at the bottom of the page to create your VM instance.  

**MySQL Installation:**
