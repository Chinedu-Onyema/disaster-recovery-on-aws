# Designing an E-Commerce Infrastructure for Disaster Recovery on AWS

## INTRODUCTION

Disaster Recovery (DR) is the practice of restoring an application, its runtime dependencies, and its persistent data after an outage so the business satisfies its Recovery Time Objective (RTO) (maximum acceptable downtime) and Recovery Point Objective (RPO) (maximum acceptable data loss measured in time). 

In this hands-on module, an NGINX-backed e-commerce storefront, initially deployed in Europe (Ireland) eu-west-1 and reading live order records from /e-commerce-data/orders.txt via a symlink in /usr/share/nginx/html/orders.txt, is exercised across three failure scenarios: EC2 instance downtime, EBS data loss/corruption, and full AWS Region failure with failover to Europe (London) eu-west-2.

### WATCH VIDEO WALKTHROUGH HERE: https://youtu.be/olOGPSJ9oHI

## CORE ARCHITECTURE AND RESILIENCE PATTERNS COVERED IN THIS LAB INCLUDE:

1) Recovery Targets & Isolation:

Separates OS/application binaries on the root EBS volume from customer order data on a dedicated 5 GiB EBS data volume mounted at /e-commerce-data and persisted via /etc/fstab

Uses AWS Systems Manager Session Manager (dr-role) for keyless access so instances do not depend on SSH ports or key pairs

Scenario 1 — EC2 Server Downtime (RTO):

Captures a non-reboot AMI (E-COMMERCE-IMAGE) to relaunch the web tier quickly while reattaching the surviving data volume

Scenario 2 — Data Loss / Volume Corruption (RPO):

Restores a point-in-time EBS snapshot (DATA-EBS-VOLUME-SNAPSHOT) into a replacement volume (DATA-EBS-VOLUME-DR) in the same Availability Zone

Scenario 3 — Regional Outage (Cross-Region DR):

Replicates the AMI (E-COMMERCE-IMAGE-LONDON) and data snapshot to eu-west-2, then rebuilds the instance (E-COMMERCE-INSTANCE-LONDON) and data volume (DATA-EBS-VOLUME-LONDON)

## STEP-BY-STEP DEPLOYMENT & VERIFICATION INSTRUCTIONS

### PHASE 1: Baseline Infrastructure & Storefront Setup (eu-west-1)

1) Create IAM role dr-role for EC2 with AmazonSSMManagedInstanceCore and AmazonSSMFullAccess attached (scope to least privilege in production).

2) In eu-west-1, create security group dr-SG allowing inbound HTTP (80), then launch E-COMMERCE-INSTANCE with dr-SG and dr-role attached, recording its Availability Zone.

3) Connect via Session Manager, update packages, install and enable NGINX, and replace /usr/share/nginx/html/index.html with the e-commerce page:
```
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
sudo rm -f /usr/share/nginx/html/index.html
sudo tee /usr/share/nginx/html/index.html
```

4) Create `/e-commerce-data` and symlink `/e-commerce-data/orders.txt` into NGINX's document root:

```bash
sudo mkdir -p /e-commerce-data
sudo ln -sf /e-commerce-data/orders.txt /usr/share/nginx/html/orders.txt
ls -la /usr/share/nginx/html
```

5) Create AMI `E-COMMERCE-IMAGE` from `E-COMMERCE-INSTANCE` with Reboot instance unchecked.
    
6) Create a **5 GiB** EBS volume named **`ECOMMERCE-EBS-DATA-VOLUME`** in the **same Availability Zone** as `E-COMMERCE-INSTANCE`, attach it at `/dev/sdf`, format, mount, persist in `/etc/fstab` (using `nofail` so failed mounts never block boot), and seed initial order records:

```bash
lsblk
sudo mkfs.ext4 /dev/nvme1n1
sudo mount /dev/nvme1n1 /e-commerce-data
sudo blkid /dev/nvme1n1
sudo cp /etc/fstab /etc/fstab.bak
echo 'UUID="<YOUR-VOLUME-UUID>" /e-commerce-data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab

sudo tee /e-commerce-data/orders.txt <<'EOF'
ORDER-ID-1001 | CUSTOMER: Chinedu | AMOUNT: 30,500 | STATUS: PAID
ORDER-ID-1002 | CUSTOMER: Onyema | AMOUNT: 40,000 | STATUS: PENDING
ORDER-ID-1003 | CUSTOMER: Oremus | AMOUNT: 50,500 | STATUS: NULL
EOF
curl -I http://localhost/orders.txt
```

7) Open `http://<PUBLIC_IPV4>` in a browser to confirm the storefront displays the order rows.

### PHASE 2: Scenario 1 — EC2 Server Downtime (RTO Recovery)

1) Create an EBS snapshot of `ECOMMERCE-EBS-DATA-VOLUME` (labeled **`DATA-EBS-VOLUME-SNAPSHOT`**) to establish your RPO baseline, then append additional orders to `/e-commerce-data/orders.txt`:

```bash
cat <<'EOF' | sudo tee -a /e-commerce-data/orders.txt
ORDER-ID-1004 | CUSTOMER: Ngozi | AMOUNT: 70,500 | STATUS: PAID
ORDER-ID-1005 | CUSTOMER: Nnenna | AMOUNT: 80,000 | STATUS: PENDING
ORDER-ID-1006 | CUSTOMER: Munachi | AMOUNT: 100,500 | STATUS: PAID
EOF
```

2) Terminate/delete `E-COMMERCE-INSTANCE` and confirm the root volume is deleted while `ECOMMERCE-EBS-DATA-VOLUME` remains intact.
 
3) Launch **`E-COMMERCE-INSTANCE-DR`** from `E-COMMERCE-IMAGE` in the data volume's Availability Zone with `dr-SG` and `dr-role` attached.
 
4) Attach `ECOMMERCE-EBS-DATA-VOLUME` at `/dev/sdf`, connect via **Session Manager**, verify NGINX and the block mount (`sudo systemctl status nginx && lsblk`), and refresh the browser to confirm order recovery.


### PHASE 3: Scenario 2 — Data Loss / Volume Corruption (RPO Recovery)

1) Simulate data/volume loss by removing `/e-commerce-data/orders.txt`, detaching `ECOMMERCE-EBS-DATA-VOLUME`, and confirming the browser displays the missing-order error:

```bash
cd /e-commerce-data && ls
sudo rm -f orders.txt
```

2) Create a new volume named **`DATA-EBS-VOLUME-DR`** from `DATA-EBS-VOLUME-SNAPSHOT` in the same Availability Zone, attach it to the running instance at `/dev/sdf`, and mount the detected NVMe device (`nvme1n1` or `nvme2n1`, whichever corresponds to the new volume):

```bash
cd /
lsblk
sudo mount /dev/nvme1n1 /e-commerce-data
ls -la /e-commerce-data
```

3) Refresh the browser to verify the orders are restored to the snapshot point.

### PHASE 4: Scenario 3 — Regional Outage & Cross-Region Failover (`eu-west-2`)

1) Clean up the temporary `eu-west-1` DR instance and detached test volume (`E-COMMERCE-INSTANCE-DR` and `DATA-EBS-VOLUME-DR`).

2) Copy **`E-COMMERCE-IMAGE`** (as **`E-COMMERCE-IMAGE-LONDON`**) and **`DATA-EBS-VOLUME-SNAPSHOT`** from `eu-west-1` to **`eu-west-2`.

3) Switch to **`eu-west-2`**, confirm both the AMI and snapshot arrived, launch **`E-COMMERCE-INSTANCE-LONDON`** from the copied AMI with HTTP access and `dr-role`, and create **`DATA-EBS-VOLUME-LONDON`** from the copied snapshot in the same Availability Zone.

4) Attach `DATA-EBS-VOLUME-LONDON` at `/dev/sdf`, verify/mount it to `/e-commerce-data` via Session Manager (`lsblk` and `sudo mount /dev/nvme1n1 /e-commerce-data` if needed), and refresh the browser to confirm cross-region recovery.

5) Stop or terminate lab instances and delete unused EBS volumes/snapshots after testing to avoid ongoing charges.
   
