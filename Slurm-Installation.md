# **SLURM Cluster Installation & Accounting Setup Guide**

This guide provides step-by-step instructions to set up a 3-node SLURM High-Performance Computing (HPC) cluster (`controller`, `compute1`, and `compute2`) with Munge authentication and MariaDB (`slurmdbd`) accounting.

---

## **1. Virtual Machine & Network Configuration**

### **1.1 Set Hostnames**
Run the respective command on each virtual machine to configure its hostname:

1. **On VM1 (`controller`):**
   ```bash
   sudo hostnamectl set-hostname controller
   ```
2. **On VM2 (`compute1`):**
   ```bash
   sudo hostnamectl set-hostname compute1
   ```
3. **On VM3 (`compute2`):**
   ```bash
   sudo hostnamectl set-hostname compute2
   ```

### **1.2 Check IP Addresses**
Check the IP addresses of all three VMs:
```bash
sudo ip -br a
```
*Example node mapping:*
* `hpcsa@controller` (`192.168.76.112`)
* `hpcsa@compute1` (`192.168.76.190`)
* `hpcsa@compute2` (`192.168.76.133`)

### **1.3 Configure `/etc/hosts` on All Nodes**
1. Open the hosts file on `controller`, `compute1`, and `compute2`:
   ```bash
   sudo nano /etc/hosts
   ```
2. Add all three IP addresses and hostnames:
   ```text
   192.168.76.112 controller
   192.168.76.190 compute1
   192.168.76.133 compute2
   ```

---

## **2. SSH & Time Synchronization Setup (All Nodes)**

Run the following steps on **VM1 (`controller`), VM2 (`compute1`), and VM3 (`compute2`)**:

### **2.1 Install and Enable OpenSSH**
1. Update packages and install OpenSSH server:
   ```bash
   sudo apt update
   sudo apt install openssh-server
   sudo systemctl restart ssh
   sudo systemctl enable ssh
   sudo systemctl status ssh
   ```
2. If an SSH host key error occurs, regenerate keys and restart the service:
   ```bash
   sudo ssh-keygen -A && sudo systemctl restart ssh.service
   sudo systemctl status ssh
   ```
3. Allow SSH traffic through the firewall:
   ```bash
   sudo ufw allow ssh
   ```

### **2.2 Install Open-VM-Tools & Sync Time**
1. Disable NTP and enable VMware time synchronization:
   ```bash
   sudo apt install -y open-vm-tools
   sudo timedatectl set-ntp false
   sudo systemctl enable --now open-vm-tools
   sudo vmware-toolbox-cmd timesync enable
   ```
2. Verify time synchronization status:
   ```bash
   vmware-toolbox-cmd timesync status
   timedatectl status
   date
   ```

### **2.3 Verify SSH Reachability (On `controller`)**
Test SSH connectivity from the `controller` node to both compute nodes:
```bash
ssh hpcsa@compute1 "hostname"
ssh hpcsa@compute2 "hostname"
```

---

## **3. SLURM Compilation & Installation**

### **3.1 Create Installation Directory (All Nodes)**
Create `/slurmdir` with full permissions on `controller`, `compute1`, and `compute2`:
```bash
sudo mkdir /slurmdir
sudo chmod 777 /slurmdir
cd /slurmdir/
```

### **3.2 Install Dependencies & Compile SLURM (On `controller`)**
> **Note:** After compiling on `controller`, either clone the `controller` VM to create `compute1` and `compute2`, or repeat these installation steps on all nodes.

1. Install required build dependencies and Munge packages:
   ```bash
   sudo apt install -y build-essential munge libmunge-dev libmunge2 libmysqlclient-dev libssl-dev libpam0g-dev libnuma-dev perl
   ```
2. Download the SLURM source archive:
   ```bash
   wget [https://download.schedmd.com/slurm/slurm-20.11.9.tar.bz2](https://download.schedmd.com/slurm/slurm-20.11.9.tar.bz2)
   ```
3. Extract and configure SLURM:
   ```bash
   tar -xvjf slurm-20.11.9.tar.bz2 slurm-20.11.9/
   cd slurm-20.11.9/
   ./configure --prefix=/slurmdir/slurm-20.11.9/
   ```
4. Compile and install:
   ```bash
   make
   make install
   ```

---

## **4. Controller Node Configuration**

### **4.1 Configure Munge Authentication**
1. Verify and set permissions on the Munge key:
   ```bash
   sudo ls -l /etc/munge/munge.key
   sudo chmod 400 /etc/munge/munge.key
   ```
2. Set directory ownership and start the Munge service:
   ```bash
   sudo chown -R munge: /etc/munge /var/log/munge
   sudo chmod 0700 /etc/munge /var/log/munge
   sudo systemctl enable munge
   sudo systemctl start munge
   sudo systemctl status munge
   ```

### **4.2 Configure `slurm.conf`**
1. Copy the sample configuration file:
   ```bash
   cd /slurmdir/slurm-20.11.9/etc
   cp slurm.conf.example slurm.conf
   ```
2. Edit `slurm.conf`:
   ```bash
   sudo nano slurm.conf
   ```
3. Update or add the following parameters:
   ```ini
   ClusterName=cluster
   SlurmctldHost=controller
   SlurmUser=hpcsa
   NodeName=compute1,compute2 Procs=1 State=UNKNOWN
   PartitionName=partition Nodes=ALL Default=YES MaxTime=INFINITE State=up
   ```

### **4.3 Configure Systemd Services & Spool Directories**
1. Create symbolic links for SLURM services:
   ```bash
   sudo ln -s /slurmdir/slurm-20.11.9/etc/slurmctld.service /usr/lib/systemd/system/slurmctld.service
   sudo ln -s /slurmdir/slurm-20.11.9/etc/slurmd.service /usr/lib/systemd/system/slurmd.service
   ```
2. Create the controller spool directory and start `slurmctld`:
   ```bash
   sudo mkdir -p /var/spool/slurm/ctld
   sudo chmod 700 /var/spool/slurm/ctld
   sudo chown hpcsa:hpcsa /var/spool/slurm/ctld/
   sudo systemctl restart slurmctld
   sudo systemctl enable slurmctld
   sudo systemctl status slurmctld
   ```
3. *(Optional)* Run these commands **only if** you also want the `controller` node to act as a compute node:
   ```bash
   sudo mkdir -p /var/spool/slurm/d
   sudo chown hpcsa:hpcsa /var/spool/slurm/d
   sudo systemctl restart slurmd
   sudo systemctl enable slurmd
   sudo systemctl status slurmd
   ```

### **4.4 Set Environment Variables**
1. Open `/etc/bash.bashrc`:
   ```bash
   sudo nano /etc/bash.bashrc
   ```
2. Append the SLURM binary and library paths:
   ```bash
   export PATH="/slurmdir/slurm-20.11.9/bin/:$PATH"
   export PATH="/slurmdir/slurm-20.11.9/sbin/:$PATH"
   export LD_LIBRARY_PATH="/slurmdir/slurm-20.11.9/lib/:$LD_LIBRARY_PATH"
   ```
3. Reload the profile:
   ```bash
   source /etc/bash.bashrc
   ```

### **4.5 Copy Configuration & Munge Key to Compute Nodes**
Run the following commands on `controller` to transfer `slurm.conf` and `munge.key` to both compute nodes:
```bash
sudo scp -r /slurmdir/slurm-20.11.9/etc/slurm.conf hpcsa@compute1:/tmp
sudo scp -r /etc/munge/munge.key hpcsa@compute1:/tmp

sudo scp -r /slurmdir/slurm-20.11.9/etc/slurm.conf hpcsa@compute2:/tmp
sudo scp -r /etc/munge/munge.key hpcsa@compute2:/tmp
```

---

## **5. Compute Nodes Configuration (`compute1` & `compute2`)**

Perform these steps on **both `compute1` and `compute2`**:

### **5.1 Set Environment Variables**
1. Open `/etc/bash.bashrc`:
   ```bash
   sudo nano /etc/bash.bashrc
   ```
2. Add the SLURM paths and reload:
   ```bash
   export PATH="/slurmdir/slurm-20.11.9/bin/:$PATH"
   export PATH="/slurmdir/slurm-20.11.9/sbin/:$PATH"
   export LD_LIBRARY_PATH="/slurmdir/slurm-20.11.9/lib/:$LD_LIBRARY_PATH"
   ```
   ```bash
   source /etc/bash.bashrc
   ```

### **5.2 Place Configuration Files & Start Munge**
1. Move `slurm.conf` and `munge.key` from `/tmp` and set permissions:
   ```bash
   cp /tmp/slurm.conf /slurmdir/slurm-20.11.9/etc/
   sudo cp /tmp/munge.key /etc/munge/munge.key
   sudo chmod 400 /etc/munge/munge.key
   sudo ls -l /etc/munge/munge.key
   ```
2. Set Munge directory permissions and start the service:
   ```bash
   sudo chown -R munge: /etc/munge /var/log/munge
   sudo chmod 0700 /etc/munge /var/log/munge
   sudo systemctl enable munge
   sudo systemctl start munge
   sudo systemctl status munge
   ```

### **5.3 Configure `slurmd` Service**
1. Create a symbolic link for `slurmd.service`:
   ```bash
   sudo ln -s /slurmdir/slurm-20.11.9/etc/slurmd.service /usr/lib/systemd/system/slurmd.service
   ```
2. Create the compute spool directory and start `slurmd`:
   ```bash
   sudo mkdir -p /var/spool/slurm/d
   sudo chown hpcsa:hpcsa /var/spool/slurm/d
   sudo systemctl restart slurmd
   sudo systemctl enable slurmd
   sudo systemctl status slurmd
   ```
3. *(Troubleshooting)* If `compute1` or `compute2` show an inconsistent state (`*`), run:
   ```bash
   scontrol reconfigure
   ```

---

## **6. SLURM Database (`slurmdbd`) & Accounting Setup (On `controller`)**

Once the controller and both compute nodes are in the `idle` state, configure `slurmdbd` on the `controller` machine.

### **6.1 Configure `slurmdbd.conf`**
1. Copy the example configuration file and open it for editing:
   ```bash
   cd /slurmdir/slurm-20.11.9/etc
   cp slurmdbd.conf.example slurmdbd.conf
   ls
   sudo nano slurmdbd.conf
   ```
2. Configure the database parameters:
   ```ini
   # slurmDBD info
   DbdAddr=192.168.76.112
   DbdHost=controller
   DbdPort=6819
   SlurmUser=hpcsa

   DebugLevel=verbose

   LogFile=/var/log/slurm/slurmdbd.log
   PidFile=/var/run/slurmdbd.pid

   StorageType=accounting_storage/mysql
   StorageHost=localhost
   StoragePort=3306
   StoragePass=hpcsa
   StorageUser=hpcsa
   StorageLoc=slurm_acct_db
   ```

### **6.2 Install & Configure MariaDB**
1. Install and start the MariaDB server:
   ```bash
   sudo apt-get install mariadb-server
   sudo systemctl start mysql
   sudo systemctl enable mysql
   sudo systemctl status mysql
   ```
2. Log in to MySQL as `root`:
   ```bash
   sudo mysql -u root
   ```
3. Create the SLURM accounting database and user:
   ```sql
   CREATE DATABASE slurm_acct_db;
   CREATE USER 'hpcsa'@'localhost' IDENTIFIED BY 'hpcsa';
   GRANT ALL PRIVILEGES ON slurm_acct_db.* TO 'hpcsa'@'localhost';
   FLUSH PRIVILEGES;
   SHOW DATABASES;
   EXIT;
   ```

### **6.3 Enable Accounting in SLURM & Start `slurmdbd`**
1. Copy the `slurmdbd` systemd service unit:
   ```bash
   sudo cp slurmdbd.service /etc/systemd/system/
   ```
2. Edit `slurm.conf` and uncomment/set the accounting directives:
   ```bash
   sudo nano slurm.conf
   ```
   ```ini
   AccountingStorageType=accounting_storage/slurmdbd
   AccountingStorageHost=controller
   AccountingStoragePort=6819

   JobAcctGatherFrequency=30
   JobAcctGatherType=jobacct_gather/linux
   ```
3. Set ownership and secure permissions on `slurmdbd.conf`:
   ```bash
   sudo chown hpcsa:hpcsa /slurmdir/slurm-20.11.9/etc/slurmdbd.conf
   sudo chmod 600 /slurmdir/slurm-20.11.9/etc/slurmdbd.conf
   ```
4. Restart and enable `slurmdbd`:
   ```bash
   sudo systemctl restart slurmdbd
   sudo systemctl enable slurmdbd
   sudo systemctl status slurmdbd
   ```
5. Verify that accounting is active:
   ```bash
   sacct
   ```

---

## **7. Final Verification & Service Management**

1. Ensure all required services are enabled at boot on the `controller`:
   ```bash
   sudo systemctl enable mysql
   sudo systemctl enable munge
   sudo systemctl enable slurmctld
   sudo systemctl enable slurmdbd
   # sudo systemctl enable slurmd   # Uncomment if slurmd is also running on controller
   ```
2. Check the status of all services and verify cluster node states:
   ```bash
   sudo systemctl status munge
   sudo systemctl status slurmctld
   sudo systemctl status slurmdbd
   sudo systemctl status mysql
   sinfo
   ```

3. If u Have done any Changes in the slurm.conf then it should be copied on compute 1,2's slurm.conf because slurm.conf should be always same on all nodes:
   ```bash
   sudo scp -r /slurmdir/slurm-20.11.9/etc/slurm.conf hpcsa@compute1:/slurmdir/slurm-20.11.9/etc/slurm.conf
   sudo scp -r /slurmdir/slurm-20.11.9/etc/slurm.conf hpcsa@compute2:/slurmdir/slurm-20.11.9/etc/slurm.conf
   ```
