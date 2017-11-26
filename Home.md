# Welcome to the Inquisitor wiki!
## Download/Install
Before beginning, you need to ensure that your network adapter has the capability to enter promiscuous mode. If you are operating on VMware ESXi, you will need to ensure that your Switch Port Group allows promiscuous mode. Look [here](https://kb.vmware.com/s/article/1004099) for directions on how to do that.

### ntopng Setup
ntopng requires Ubuntu 16.04LTS or Debian 9 in order to utilize it's binary packages.
1. Download Ubuntu 16.04LTS Server
2. Download the ntopng package using curl/wget: `wget http://apt.ntop.org/16.04/all/apt-ntop.deb`
3. Install ntopng respository package: `dpkg -i apt-ntop.deb`
4. Install ntopng and associated service packages: `apt-get update;apt-get install pfring nprobe ntopng ntopng-data n2disk cento`
5. Visit nBox configuration and enable ntopng: `http://[IP OF UBUNTU BOX]/ntop-bin/config_ntopng.cgi`
6. Visit ntopng and ensure that it is pulling traffic: `https://[IP OF UBUNTU BOX]:3000`

**In order to make use of full functionality, you must contact the vendor at education@ntop.org for an Enterprise ntopng license. This only applies if you are an educator or belong to an educational institution.**

### Workstation setup
You will need some dependencies for the system to function properly. This is a Python 2.7.x program.
1. Installing the following packages:
`apt-get install nmap python python-pip`

### Inquisitor Setup
2. Clone the repository
`git clone https://github.com/christophert/inquisitor
cd inquisitor
3. Install python requirements globally
`sudo pip install -r requirements.txt`
4. Execute the backend base
`sudo python main.py`
5. Make a request to `http://localhost:5000/api/start_scan_thread` to start periodic scanning of OS fingerprints.


## Getting Started 
1. To view your online web app go to: https://people.rit.edu/ddp8230/alexProj/index.html

## Contribute 
If you would like to contribute to the Inquisitor project fork the main branch and submit pull requests to @BillStackpole. 

## Contact
Please contact the creators of Inquisitor if you have any questions. 
* ##### Christopher Tran 
  ##### github: @christophert
  ##### email: ctt1414@g.rit.edu
* ##### Alexandria Lunderman 
  ##### github: @alexlunderman
  ##### email: aml5666@g.rit.edu 
