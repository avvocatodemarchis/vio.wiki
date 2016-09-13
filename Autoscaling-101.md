Leverage Autoscaling in VIO

Steps  
1. Enable Ceilometer on VIO  
2. Increase the sample frequency  
3. Create the Autoscaling Stack   
  
## Enable Ceilometer in VIO   
Enabling Ceilometer in VIO is simple. Just go over the WebClient plugin > Manage > Enable Ceilometer > Enable  
  
## Increase the Sample Frequency  
We are going to use the go-to meter when it comes to prove Ceilometer functionality: _cpu_util_
  
On a client machine, run  
    `ceilometer meter-list`  
to check the configured meters  
  
On the compute node, run  
    `vi /etc/ceilometer/pipeline.yaml`  
which will allow us to modify the frequency of the sampling  
  
Modify the interval value to 60 seconds in the _meter_source_ field. Save and close the file  
  
Restart the Ceilometer services on the Compute node(s)
  
Do the same thing on the Ceilometer node and restart the services there as well  
  
From a client machine, run 
    `ceilometer sample-list`    
to see the samples frequency increase  
  
## Creating the Autoscaling Stack  
Now comes the fun part. It will involve two parts: creating an environment for Heat to manage and then create an Autoscaling rule that will monitor it and scale it up following the needs  
  
### Creating an Environment  
First, we will prepare a server through Heat using the default image that comes prepackaged with VIO  
  
ref. ubuntu.yaml  
  
Check if the template is valid by running  
`heat template-validate --template-file ubuntu.yaml`
  
Next, let's create the environment file  
ref environment.yaml
  
validate it. Last, we create the autoscaling stack  
ref autoscaling101.yaml
  
Now we run the stack  
`heat stack-create -f autoscaling101.yaml -e environment.yaml autoscaling101`  
  
Useful commands:  
- `ceilometer sample-list -m cpu_util`  

