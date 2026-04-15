



## 🏷️ Title

**Apache Hadoop 3.3.6 Single Node Setup on Ubuntu (Debugged & Working)**

---

## 📌 Description

This project demonstrates the complete setup of a **single-node Apache Hadoop cluster (v3.3.6)** on Ubuntu. It includes installation, configuration, debugging, and successful execution of all Hadoop daemons like NameNode, DataNode, ResourceManager, and NodeManager.

The setup follows a pseudo-distributed architecture where all Hadoop components run on a single machine, simulating a real distributed environment.

Hadoop is a **distributed big data framework** used for storing and processing large datasets across multiple machines using HDFS and YARN. ([Wikipedia][1])

---

## 🧠 What this project covers

* Hadoop installation from scratch
* SSH passwordless authentication
* HDFS configuration
* YARN setup
* Debugging real-world errors
* Running Hadoop cluster locally

---

## ⚙️ Technologies Used

* Ubuntu (Linux)
* Java (OpenJDK 8)
* Apache Hadoop 3.3.6
* SSH

---

## 🚀 Steps Performed

### 1. Install Java

```bash
sudo apt update
sudo apt install openjdk-8-jdk
```

---

### 2. Create Hadoop User

```bash
sudo adduser hadoop
su - hadoop
```

👉 Separate user is recommended for security & isolation ([Virtono.com][2])

---

### 3. Setup SSH (Passwordless)

```bash
ssh-keygen -t rsa
mkdir -p ~/.ssh
cat hadoo.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

---

### 4. Fix SSH Key Issue (IMPORTANT)

```bash
mv ~/hadoo ~/.ssh/id_rsa
mv ~/hadoo.pub ~/.ssh/id_rsa.pub
```

---

### 5. Download Hadoop

```bash
wget https://downloads.apache.org/hadoop/common/hadoop-3.3.6/hadoop-3.3.6.tar.gz
tar -xvzf hadoop-3.3.6.tar.gz
mv hadoop-3.3.6 hadoop
```

---

### 6. Set JAVA_HOME

```bash
nano ~/.bashrc
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-arm64/jre
source ~/.bashrc
```

---

### 7. Fix Hadoop JAVA path

```bash
nano ~/hadoop/etc/hadoop/hadoop-env.sh
```

---

### 8. Configure core-site.xml

```xml
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://pratgud:9000</value>
  </property>
</configuration>
```

---

### 9. Configure hdfs-site.xml

```xml
<property>
  <name>dfs.replication</name>
  <value>1</value>
</property>

<property>
  <name>dfs.namenode.name.dir</name>
  <value>file:///home/hadoop/hadoopdata/hdfs/namenode</value>
</property>

<property>
  <name>dfs.datanode.data.dir</name>
  <value>file:///home/hadoop/hadoopdata/hdfs/datanode</value>
</property>
```

---

### 10. Create Storage Directories

```bash
mkdir -p ~/hadoopdata/hdfs/namenode
mkdir -p ~/hadoopdata/hdfs/datanode
```

---

### 11. Format NameNode

```bash
hdfs namenode -format
```

---

### 12. Start Hadoop

```bash
start-all.sh
```

---

### 13. Verify

```bash
jps
```

---

## ✅ Final Output

```
NameNode
DataNode
SecondaryNameNode
ResourceManager
NodeManager
```

---

## 🌐 Web UI

```
http://localhost:9870
```

---

## 🐞 Real Errors Faced & Fixes

### ❌ 1. JAVA_HOME does not exist

✔️ Fixed by correcting Java path in:

* `.bashrc`
* `hadoop-env.sh`

---

### ❌ 2. SSH password asking

✔️ Cause: Wrong key name (`hadoo`)
✔️ Fix: Rename to `id_rsa`

---

### ❌ 3. Permission denied (publickey)

✔️ Fix:

```bash
chmod 700 ~/.ssh
chmod 600 authorized_keys
```

---

### ❌ 4. NameNode not starting

✔️ Cause: Missing HDFS directories
✔️ Fix: Add paths in `hdfs-site.xml`

---

### ❌ 5. Invalid URI (file:///)

✔️ Cause: Wrong `core-site.xml`
✔️ Fix:

```xml
hdfs://pratgud:9000
```

---

### ❌ 6. XML Parsing Error

✔️ Cause: Missing `</configuration>`
✔️ Fix: Correct XML structure

---

### ❌ 7. ResourceManager already running

✔️ Fix:

```bash
kill -9 <PID>
rm -rf /tmp/hadoop-*
```

---

## 📊 What you built

👉 A **mini Hadoop cluster on your laptop**
👉 Simulates real distributed systems
👉 Can process large-scale data

---

## ⚡ Key Learnings

* Distributed systems basics
* Debugging Linux + config issues
* Hadoop architecture (HDFS + YARN)
* Real-world DevOps troubleshooting

---

## 🔗 Reference

Guide followed:
[Hadoop Installation Guide (Medium)](https://medium.com/%40abhikdey06/apache-hadoop-3-3-6-installation-on-ubuntu-22-04-14516bceec85?utm_source=chatgpt.com)

---

## 💯 Final Line

👉 This project demonstrates a **complete end-to-end Hadoop setup with real debugging experience**, making it highly valuable for Big Data / SDE / DevOps roles.

---

