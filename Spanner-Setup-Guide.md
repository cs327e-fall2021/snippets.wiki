**Warning: This guide is still under development and contains bugs.** 

Follow this guide to set up your Spanner environment for this class.

**Part 1: Creating a Spanner database:**
1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, select **Cloud Spanner** and then click on the Enable button to enable the Cloud Spanner API.
1. From the Instances page, click on the create instance button. 
1. For your instance name, enter `spanner` and for your instance id, enter `spanner`. 
1. For configuration, choose regional and select 'us-central1' from the drop-down list. 
1. For compute unit, choose **processing units** and for quantity, choose **100**. 
1. Click the Create button. 
1. On the next screen, create a Spanner database by clicking on the Create Database button from the database panel. 
1. For your database name, enter `span`. 
1. Leave the DDL field blank and keep the encryption default options. 
1. Click the Create button. 

**Part 2: IAM permissions:**
1. Go to IAM and find your Compute Engine default service account. 
1. Add the role 'Cloud Spanner Database Admin' to your Compute Engine default service account (e.g. 883197316316-compute@developer.gserviceaccount.com). 

**Part 3: Connecting to Spanner:**
1. Go to your Jupyter notebook instance and open a terminal window. 
1. `pip install spanner-cli`
1. `spanner-cli -p cs327e-fa2021 -i spanner -d span`, replacing 'cs327e-fa2021' with your own GCP project. 
