Follow this guide to set up your Spanner environment for this class.

**Part 1: Create Spanner database:**
1. Go to the [GCP console](https://console.cloud.google.com/). 
1. From the nav menu, select **Cloud Spanner** and then click on the Enable button to enable the Cloud Spanner API.
1. From the Instances page, click on the create instance button. 
1. For your instance name, enter `span` and for your instance id, enter `span`. 
1. For configuration, choose regional and select 'us-central1' from the drop-down list. 
1. For compute unit, choose **processing units** and for quantity, choose **100**. 
1. Click the Create button. 
1. On the next screen, create a Spanner database by clicking on the Create Database button from the database panel. 
1. For your database name, enter `span`. 
1. Leave the DDL field blank and keep the encryption default options. 
1. Click the Create button. 
<br>

**Part 2: Set IAM permissions:**
1. Go to IAM and find your Compute Engine default service account. 
1. Add the role 'Cloud Spanner Database Admin' to your Compute Engine default service account. 
<br>

**Part 3: Install Go:**
1. Go to your Jupyter notebook instance and open a terminal window. Run the following commands in the same <strong>order</strong>. 
1. `wget https://golang.org/dl/go1.17.1.linux-amd64.tar.gz`
1. `tar xvf go1.17.1.linux-amd64.tar.gz`
1. `sudo chown -R root:root ./go`
1. `sudo mv go /usr/local`
1. Add this line to your `.bash_profile`: 
`export PATH=$PATH:/usr/local/go/bin`
1. Run `source .bash_profile` from the terminal
1. Test your go installation:
`go version`

Expected output:<br>
`(base) jupyter@notebook:~$ go version`<br>
`go version go1.17.1 linux/amd64`<br>
<br>

**Part 4: Install Spanner CLI:**
1. `wget https://github.com/cloudspannerecosystem/spanner-cli/archive/refs/tags/v0.9.9.zip`
1. `unzip v0.9.9.zip`
1. `cd spanner-cli-0.9.9`
1. `go build`<br>
Note: This command may take a few minutes to run.<br> 
5. `./spanner-cli -p cs327e-fa2021 -i span -d span`, replacing `cs327e-fa2021` with your own GCP project <strong>ID</strong> (not your GCP project name). <br>
Expected output:<br>
`Connected.`<br> 
`spanner>` <br>  

You are done! Please note that a Spanner database instance cannot be stopped, so you'll need to leave your database running until you've completed the assignment. However, make sure to continue stopping your JupyterLab instance once you're finished working!