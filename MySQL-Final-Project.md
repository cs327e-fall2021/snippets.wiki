Follow this guide to set up your MySQL environment for the Final Project of this course. 

**VM Creation:**
1. From the GCP console, click on Compute Engine and VM instances.
1. Click on the CREATE INSTANCE button at the top of the page.
1. In the name field, replace instance-1 with mysql. This will be the name of your instance. 
1. For the region field, choose us-central1 and us-central1-a for the zone. 
1. For the machine type, choose n1-standard-8.
1. In the boot disk section, change the boot disk type to SSD persistent disk and 50GB in size. 
1. In the Identity and API access section, make sure the service account selected is Compute Engine default service account. 
1. In the Access scopes field, choose Allow full access to all Cloud APIs. 
1. In the Firewall section, check off Allow HTTP traffic and Allow HTTPS traffic
1. Click the CREATE button at the bottom of the page to create your VM instance.  

**MySQL Installation:**