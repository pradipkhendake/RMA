```bash
sudo apt install gcc make libtool libhwloc-dev libx11-dev libxt-dev libedit-dev libical-dev ncurses-dev perl postgresql-server-dev-all postgresql-contrib python3-dev tcl-dev tk-dev swig libexpat-dev libssl-dev libxext-dev libxft-dev autoconf automake g++ libcjson-dev
sudo apt install expat libedit2 postgresql python3 postgresql-contrib sendmail-bin tcl tk libical3 postgresql-server-dev-all
sudo mkdir /pbsdir
sudo chmod 777 /pbsdir
cd /pbsdir/
wget https://github.com/openpbs/openpbs/archive/refs/heads/master.tar.gz
ls
tar -zxvf master.tar.gz
```



# Installing OpenPBS on Ubuntu 24.04

This guide documents building and installing **OpenPBS** from source on **Ubuntu 24.04** using the `configure` workflow and workspace setup in `/pbsdir`[cite: 1].

> **Note:** Ubuntu does not use SELinux by default and uses `apt` rather than `dnf`/`yum`, so the SELinux disable step in the upstream `INSTALL` guide does not apply on a standard Ubuntu setup[cite: 1].

---

## 1. Install Build & Runtime Prerequisites and Download Source

Run the prerequisite installations, create `/pbsdir`, download the OpenPBS source archive, and extract it[cite: 1]:

```bash
sudo apt install gcc make libtool libhwloc-dev libx11-dev libxt-dev libedit-dev libical-dev ncurses-dev perl postgresql-server-dev-all postgresql-contrib python3-dev tcl-dev tk-dev swig libexpat-dev libssl-dev libxext-dev libxft-dev autoconf automake g++ libcjson-dev
sudo apt install expat libedit2 postgresql python3 postgresql-contrib sendmail-bin tcl tk libical3 postgresql-server-dev-all
sudo mkdir /pbsdir
sudo chmod 777 /pbsdir
cd /pbsdir/
wget [https://github.com/openpbs/openpbs/archive/refs/heads/master.tar.gz](https://github.com/openpbs/openpbs/archive/refs/heads/master.tar.gz)
ls
tar -zxvf master.tar.gz
```

* **Verification:** Check `ls -la /pbsdir` and confirm both `master.tar.gz` and the extracted `openpbs-master` directory are present.

---

## 2. Enter Source Directory and Generate Build Files

Move into the extracted source directory and generate the `configure` script[cite: 1]:

```bash
cd /pbsdir/openpbs-master
./autogen.sh
```

* **Verification:** Confirm `./autogen.sh` finishes without errors and generates the `configure` script[cite: 1].

---

## 3. Configure and Compile OpenPBS

Configure the installation prefix to `/opt/pbs` and compile the binaries[cite: 1]:

```bash
./configure --prefix=/opt/pbs
make
```

* **Verification:** Confirm `./configure` reports no missing dependencies and `make` completes with exit status `0`[cite: 1].

---

## 4. Install and Run Post-Install Configuration

Install OpenPBS into `/opt/pbs` and run `pbs_postinstall` to initialize configuration and spool directories[cite: 1]:

```bash
sudo make install
sudo /opt/pbs/libexec/pbs_postinstall
```

* **Verification:** Confirm `/etc/pbs.conf` and `/opt/pbs/sbin/pbs_server` exist[cite: 1].

---

## 5. Configure Services, Permissions, and Start PBS

For a single-node setup running both server and execution daemons, enable `PBS_START_MOM=1` in `/etc/pbs.conf`, apply `setuid` permissions (`4755`) to `pbs_iff` and `pbs_rcp`, and start the PBS service[cite: 1]:

```bash
sudo sed -i 's/^PBS_START_MOM=.*/PBS_START_MOM=1/' /etc/pbs.conf
sudo chmod 4755 /opt/pbs/sbin/pbs_iff /opt/pbs/sbin/pbs_rcp
sudo /etc/init.d/pbs start
```

* **Verification:** Run `ps -ef | grep pbs_` and confirm the PBS daemons (`pbs_server`, `pbs_sched`, `pbs_comm`, `pbs_mom`) are running[cite: 1].

---

## 6. Load Environment and Verify Job Execution

Source `/etc/profile.d/pbs.sh` (or log out and log back in) and verify server status, node availability, and job submission[cite: 1]:

```bash
. /etc/profile.d/pbs.sh
qstat -B
pbsnodes -a
echo "sleep 60" | qsub
qstat -a
```

* **Verification:** Confirm `qstat -B` shows `Active`, `pbsnodes -a` shows the node in `free` state, and `qstat -a` displays the submitted test job[cite: 1].

---

## Troubleshooting Notes

* **Hostname Resolution:** Make sure the machine's hostname resolves properly in `/etc/hosts` before starting PBS services.
* **PostgreSQL & Shell Paths:** If `pbs_postinstall` encounters issues initializing the database on Ubuntu 24.04, check logs under `/var/spool/pbs` for exact error details.
