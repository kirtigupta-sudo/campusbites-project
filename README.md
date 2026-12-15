# CampusBites MLOps Deployment — Complete Step-by-Step Guide

**This guide will walk you through deploying an ML project on AWS with every step detailed. Where to run each command, what to do in the browser — everything is documented. Works for both macOS and Windows users.**

---

## Important Concepts (Read This First)

### Your Computer vs EC2 Terminal — What's the Difference?

| Location         | Prompt You'll See                 | What to Do                 |
| ---------------- | --------------------------------- | -------------------------- |
| **Your Computer** | Your normal terminal prompt | Upload files, SSH into EC2 |
| **EC2 Terminal** | `[ec2-user@ip-172-31-xx-xxx ~]$`  | Run training, start API/dashboard    |

**Remember:**

- `scp` = Send files from your computer to EC2
- `ssh` = Enter the EC2 instance
- `python3`, `docker`, etc. = Run on EC2

> **Convention:** Throughout this guide, `YOUR_EC2_IP` refers to your EC2 instance's public IPv4 address (e.g., `54.210.45.89`). Replace it with your actual IP wherever you see it.

---

## Phase 1: AWS Account Setup (One-Time)

### Step 1.1: Create an AWS Account

1. Open your browser and go to: [https://aws.amazon.com](https://aws.amazon.com)
2. Click: **Create an AWS account**
3. Fill in:
   - Email address (use a personal email)
   - Account name: `campusbites-mlops`
   - Set a password
4. Account type: **Personal**
5. Add a credit/debit card (Free Tier won't charge you)
6. Identity verification:
   - Enter your phone number
   - You'll receive an SMS code — enter it
   - You'll receive a call with a verification code
7. Support plan: **Basic — Free**
8. Click: **Sign up**

**Wait** — account activation takes 5-10 minutes.

---

### Step 1.2: Create an IAM User (Don't Use Root)

1. Open AWS Console in your browser: [https://console.aws.amazon.com](https://console.aws.amazon.com)
2. Login as root user
3. In the search bar, type: **IAM** — click on it
4. In the left sidebar: **Users** → **Create user**
5. User name: `campusbites-admin`
6. Click: **Next**
7. Permissions:
   - Select: **Attach policies directly**
   - Search for: `AdministratorAccess`
   - Check the box
8. Click: **Next** → **Create user**
9. **Important:** Click on the user name
10. Click: **Security credentials** tab
11. Click: **Create access key**
12. Select: **Command Line Interface (CLI)**
13. Click: **Next** → **Create access key**
14. **Download the .csv file** — it contains your Access Key ID and Secret Access Key

---

### Step 1.3: Install AWS CLI

**macOS Terminal:**

```bash
# Download AWS CLI
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"

# Install it
sudo installer -pkg AWSCLIV2.pkg -target /

# Verify installation
aws --version
```

**Windows (PowerShell — Run as Administrator):**

```powershell
# Download and run the MSI installer
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

# After installation, restart PowerShell, then verify:
aws --version
```

**Linux (Ubuntu/Debian):**

```bash
# Install using pip
sudo apt update
sudo apt install -y python3-pip
pip3 install awscli --user

# Verify
aws --version
```

You should see output like: `aws-cli/2.x.x`

---

### Step 1.4: Configure AWS CLI

**In your terminal:**

```bash
aws configure
```

You'll be prompted for:

```
AWS Access Key ID [None]: <Copy from IAM .csv file>
AWS Secret Access Key [None]: <Copy from IAM .csv file>
Default region name [None]: us-east-1
Default output format [None]: json
```

**Verify:**

```bash
aws sts get-caller-identity
```

Output should show your Account ID and User ARN.

---

## Phase 2: Launch an EC2 Instance

### Step 2.1: Go to AWS Console

1. Open browser: [https://console.aws.amazon.com](https://console.aws.amazon.com)
2. In search bar: `EC2` — click on it
3. Click orange button: **Launch instance**

---

### Step 2.2: Configure the Instance

| Setting           | Value                                  |
| ----------------- | -------------------------------------- |
| **Name**          | `campusbites-server`                   |
| **OS**            | Amazon Linux 2023 (free tier eligible) |
| **Instance type** | `t2.micro` (Free Tier)                 |
| **Key pair**      | Click "Create new key pair"            |

**Creating Key Pair:**

- Key pair name: `campusbites-key`
- Type: RSA
- Format: `.pem`
- Click: **Create key pair**
- A `.pem` file will download — this is **IMPORTANT!**

---

### Step 2.3: Secure the Key Pair

**macOS / Linux Terminal:**

```bash
# Create .ssh folder if it doesn't exist
mkdir -p ~/.ssh

# Move key from Downloads to .ssh (adjust path if saved elsewhere)
mv ~/Downloads/campusbites-key.pem ~/.ssh/

# Set permissions (MANDATORY)
chmod 400 ~/.ssh/campusbites-key.pem

# Verify
ls -la ~/.ssh/campusbites-key.pem
```

**Windows (PowerShell):**

```powershell
# Create .ssh folder if it doesn't exist
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"

# Move key from Downloads to .ssh
Move-Item "$env:USERPROFILE\Downloads\campusbites-key.pem" "$env:USERPROFILE\.ssh\"

# Verify
Get-ChildItem "$env:USERPROFILE\.ssh\campusbites-key.pem"
```

> **Windows users:** If you get a permission error when moving the file, manually copy `campusbites-key.pem` from your Downloads folder to `C:\Users\YourUsername\.ssh\` using File Explorer.

---

### Step 2.4: Configure Security Group

**In your browser — EC2 Console:**

1. Left sidebar: **Security Groups**
2. Click: **Create security group**
3. Fill in:
   - Security group name: `campusbites-sg`
   - Description: `Allow SSH and API access`
4. **Inbound rules** section:
   - Click: **Add rule**

   | Type       | Port | Source               |
   | ---------- | ---- | -------------------- |
   | SSH        | 22   | Anywhere (0.0.0.0/0) |
   | Custom TCP | 8000 | Anywhere             |
   | Custom TCP | 5000 | Anywhere             |
   | Custom TCP | 8501 | Anywhere             |

5. Click: **Create security group**

> **Port 8501** is for the Streamlit dashboard. Add this rule to access the prediction dashboard from your browser.

---

### Step 2.5: Attach Security Group to Instance

**In your browser — EC2 Console:**

1. Left sidebar: **Instances**
2. Select: `campusbites-server`
3. Click: **Actions** → **Security** → **Change security groups**
4. Add: `campusbites-sg`
5. Click: **Save**
6. Select the instance — in **Instance details**, copy the **Public IPv4 address**
   - Example: `54.210.45.89`

> **Note your EC2 IP:** This is your `YOUR_EC2_IP` for the rest of this guide. Example: `54.210.45.89`

---

## Phase 3: Upload Project to EC2

### Step 3.1: Upload Files from Your Computer

**macOS / Linux Terminal:**

```bash
# Go to project folder (adjust path to where you saved campusbites-mlops)
cd /path/to/campusbites-mlops

# Upload to EC2 (replace YOUR_EC2_IP with your instance IP)
scp -i ~/.ssh/campusbites-key.pem -r /path/to/campusbites-mlops ec2-user@YOUR_EC2_IP:~/
```

**Windows (PowerShell):**

```powershell
# Go to project folder (adjust path to where you saved campusbites-mlops)
cd "C:\path\to\campusbites-mlops"

# Upload to EC2 using scp (Windows 10/11 has built-in ssh/scp)
scp -i "$env:USERPROFILE\.ssh\campusbites-key.pem" -r "C:\path\to\campusbites-mlops" ec2-user@YOUR_EC2_IP:~/
```

> **Windows users:** If `scp` is not recognized, use **WinSCP** or **FileZilla** (SFTP clients) to upload the `campusbites-mlops` folder to your EC2 instance. Use the same `.pem` key file for authentication.

**Wait** — upload takes 2-5 minutes.

**Successful output:**

```
campusbites-mlops/           100%  ...  ...KB/s  ...s
```

---

### Step 3.2: SSH into EC2

**macOS / Linux Terminal:**

```bash
ssh -i ~/.ssh/campusbites-key.pem ec2-user@YOUR_EC2_IP
```

**Windows (PowerShell or Command Prompt):**

```powershell
ssh -i "$env:USERPROFILE\.ssh\campusbites-key.pem" ec2-user@YOUR_EC2_IP
```

**First time prompt:**

```
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type: `yes` → Press Enter

**Now you're on EC2!** Prompt will show:

```
[ec2-user@ip-172-31-xx-xxx ~]$
```

---

## Phase 4: Setup EC2 Environment

All commands in this phase run **on the EC2 instance** (after SSH).

### Step 4.1: Update System

**In EC2 Terminal:**

```bash
sudo yum update -y
```

Wait — this takes 2-3 minutes.

---

### Step 4.2: Install Docker and Git

**In EC2 Terminal:**

```bash
# Install Docker
sudo yum install -y docker

# Install git
sudo yum install git -y

# Start Docker
sudo service docker start

# Add yourself to docker group
sudo usermod -a -G docker ec2-user
```

---

### Step 4.3: Install Python 3 and pip

**In EC2 Terminal:**

```bash
# Install Python 3 and pip
sudo yum install -y python3 python3-pip

# Verify installation
python3 --version
pip3 --version
```

You should see:

```
Python 3.9.x
pip 21.x.x from ...
```

---

### Step 4.4: Install Python Packages

**In EC2 Terminal:**

```bash
pip3 install --user pandas numpy scikit-learn joblib fastapi uvicorn pydantic mlflow shap lime streamlit
```

> **Note:** `streamlit` is now included for the dashboard.

Wait — this takes 2-3 minutes.

---

### Step 4.5: Logout and Login Again (Activate Docker Group)

**In EC2 Terminal:**

```bash
exit
```

This exits EC2 — you'll be back on your computer's terminal.

**Reconnect to EC2:**

**macOS / Linux Terminal:**

```bash
ssh -i ~/.ssh/campusbites-key.pem ec2-user@YOUR_EC2_IP
```

**Windows (PowerShell):**

```powershell
ssh -i "$env:USERPROFILE\.ssh\campusbites-key.pem" ec2-user@YOUR_EC2_IP
```

Now you're back on EC2.

---

### Step 4.6: Verify Setup

**In EC2 Terminal:**

```bash
docker --version
python3 --version
pip3 --version
```

Output should show:

```
Docker version 25.x.x
Python 3.9.x
pip 21.x.x from ...
```

---

## Phase 5: Train the Model

### Step 5.1: Navigate to Project Folder

**In EC2 Terminal:**

```bash
cd ~/campusbites-mlops
ls -la
```

You should see: `data/`, `models/`, `src/`, `app.py`, etc.

---

### Step 5.2: Generate the Training Data

Before training, you need to generate the synthetic dataset.

**In EC2 Terminal:**

```bash
# Navigate to the data folder
cd ~/campusbites-mlops/data

# Run the data generation script
python3 generate_data.py

# Verify the data file was created
ls -la
```

You should see `orders.csv` (or similar data file) in the output.

**Return to the project root folder:**

```bash
cd ~/campusbites-mlops
```

---

### Step 5.3: Start MLflow Server

**In EC2 Terminal:**

```bash
# Start MLflow server
nohup mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:///mlflow.db --default-artifact-root ./mlruns > mlflow.log 2>&1 &

# Wait for server to start
sleep 5

# Check if MLflow is running
curl http://localhost:5000/health
```

**Expected output:** `OK`

---

### Step 5.4: Fix MLflow If It Fails (Troubleshooting)

If MLflow fails to start (you see `Exit 1` or connection refused), the database may be corrupted. Fix it:

**In EC2 Terminal:**

```bash
# Check the error log
cat mlflow.log

# Remove corrupted database
rm -f mlflow.db

# Start MLflow fresh
nohup mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:///mlflow.db --default-artifact-root ./mlruns > mlflow.log 2>&1 &

# Wait
sleep 5

# Verify
curl http://localhost:5000/health
```

**Expected output:** `OK`

---

### Step 5.5: Run Training

**In EC2 Terminal:**

```bash
cd ~/campusbites-mlops

# Run your existing training script
python3 src/training/train.py
```

**Expected Output:**

```
Loading data...
Creating pipeline...
Training...
Accuracy: 0.xxxx
Precision: 0.xxxx
Recall: 0.xxxx
F1: 0.xxxx
Model saved to models/pipeline_model.joblib!
```

**Time:** 30-60 seconds

---

## Phase 6: Deploy the API

### Step 6.1: Start the API

**In EC2 Terminal:**

```bash
nohup uvicorn src.inference.app:app --host 0.0.0.0 --port 8000 > api.log 2>&1 &
```

Wait 3 seconds:

```bash
sleep 3
```

---

### Step 6.2: Check API Status

**In EC2 Terminal:**

```bash
curl http://localhost:8000/health
```

Output: `OK`

---

### Step 6.3: Test API from Browser

**Open browser on your computer:**

```
http://YOUR_EC2_IP:8000/docs
```

You'll see Swagger UI — test the API from here.

---

## Phase 7: Deploy the Streamlit Dashboard

The Streamlit app (`app.py`) provides a visual dashboard for making predictions and viewing results.

### Step 7.1: Start the Streamlit App

**In EC2 Terminal:**

```bash
cd ~/campusbites-mlops

# Start Streamlit on port 8501
nohup streamlit run app.py --server.port 8501 --server.address 0.0.0.0 > streamlit.log 2>&1 &
```

Wait 5 seconds:

```bash
sleep 5
```

---

### Step 7.2: Check Streamlit Status

**In EC2 Terminal:**

```bash
# Check if Streamlit is running
ps aux | grep streamlit

# View the log for any errors
tail -20 streamlit.log
```

---

### Step 7.3: Access the Dashboard from Browser

**Open browser on your computer:**

```
http://YOUR_EC2_IP:8501
```

> **First load may take 10-15 seconds** as Streamlit initializes. You should see the CampusBites prediction dashboard with input fields for order details.

---

### Step 7.4: Using the Dashboard

1. Open: `http://YOUR_EC2_IP:8501`
2. Fill in the order details in the sidebar/form:
   - Order value, delivery time, number of items
   - Customer age, past orders, rating
   - Discount, weekend, coupon
   - Campus zone, payment method, food category
   - Day of week, time slot
3. Click: **Predict** button
4. View the prediction result on the dashboard

---

### Step 7.5: Troubleshooting Streamlit

If the dashboard doesn't load:

**In EC2 Terminal:**

```bash
# Check if port 8501 is open
curl http://localhost:8501

# Check Streamlit log for errors
cat streamlit.log

# Restart Streamlit if needed
pkill -f streamlit
nohup streamlit run app.py --server.port 8501 --server.address 0.0.0.0 > streamlit.log 2>&1 &
```

---

## Phase 8: Test the API

### Option A: Browser (Swagger UI)

1. Open browser: `http://YOUR_EC2_IP:8000/docs`
2. Click: **POST /predict** → **Try it out**
3. Fill request body:

```json
{
  "order_value": 245.5,
  "delivery_time_mins": 28,
  "num_items": 3,
  "customer_age_days": 180,
  "num_past_orders": 5,
  "avg_rating_given": 4.2,
  "discount_pct": 10.0,
  "is_weekend": 0,
  "has_coupon": 1,
  "campus_zone": "hostel_north",
  "payment_method": "UPI",
  "food_category": "burger",
  "day_of_week": "Wednesday",
  "time_slot": "evening"
}
```

4. Click: **Execute**
5. You'll see the prediction response

---

### Option B: Terminal (curl)

**In EC2 Terminal:**

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"order_value": 245.5, "delivery_time_mins": 28, "num_items": 3, "customer_age_days": 180, "num_past_orders": 5, "avg_rating_given": 4.2, "discount_pct": 10.0, "is_weekend": 0, "has_coupon": 1, "campus_zone": "hostel_north", "payment_method": "UPI", "food_category": "burger", "day_of_week": "Wednesday", "time_slot": "evening"}'
```

---

## Quick Reference Card

### Commands Summary

| Command                                                                                                                                       | Where to Run | Purpose                 |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------- |
| `scp -i ~/.ssh/campusbites-key.pem -r /path/to/campusbites-mlops ec2-user@YOUR_EC2_IP:~/`                                                           | Your Computer | Upload files            |
| `ssh -i ~/.ssh/campusbites-key.pem ec2-user@YOUR_EC2_IP`                                                                                               | Your Computer | Enter EC2               |
| `sudo yum update -y`                                                                                                                          | EC2 Terminal | Update system           |
| `sudo yum install -y python3 python3-pip`                                                                                                     | EC2 Terminal | Install Python and pip  |
| `pip3 install --user pandas numpy scikit-learn joblib fastapi uvicorn pydantic mlflow shap lime streamlit`                                              | EC2 Terminal | Install Python packages |
| `python3 data/generate_data.py`                                                                                                               | EC2 Terminal | Generate training data  |
| `nohup mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:///mlflow.db --default-artifact-root ./mlruns > mlflow.log 2>&1 &` | EC2 Terminal | Start MLflow            |
| `python3 src/training/train.py`                                                                                                               | EC2 Terminal | Train model             |
| `nohup uvicorn src.inference.app:app --host 0.0.0.0 --port 8000 > api.log 2>&1 &`                                                             | EC2 Terminal | Start API               |
| `nohup streamlit run app.py --server.port 8501 --server.address 0.0.0.0 > streamlit.log 2>&1 &`                                                             | EC2 Terminal | Start Streamlit dashboard               |
| `curl http://localhost:8000/health`                                                                                                           | EC2 Terminal | Check API               |

---

### URLs

| Purpose          | URL                                  |
| ---------------- | ------------------------------------ |
| API Swagger UI   | `http://YOUR_EC2_IP:8000/docs`       |
| API Health Check | `http://YOUR_EC2_IP:8000/health`     |
| MLflow UI        | `http://YOUR_EC2_IP:5000`            |
| Streamlit Dashboard | `http://YOUR_EC2_IP:8501`         |
| AWS Console      | `https://console.aws.amazon.com`     |
| EC2 Dashboard    | `https://console.aws.amazon.com/ec2` |

---

### Troubleshooting

| Problem                         | Solution                                                    |
| ------------------------------- | ----------------------------------------------------------- |
| `Permission denied (publickey)` | Set key permissions: `chmod 400 ~/.ssh/campusbites-key.pem` |
| `Connection refused`            | Open port in Security Group                                 |
| `No such file or directory`     | Files not uploaded — run `scp` command                      |
| `command not found: python3`    | Run: `sudo yum install -y python3`                          |
| `command not found: pip3`       | Run: `sudo yum install -y python3-pip`                      |
| `command not found: mlflow`     | Run: `pip3 install --user mlflow`                           |
| `command not found: streamlit`     | Run: `pip3 install --user streamlit`                           |
| MLflow fails to start           | Delete corrupted DB: `rm -f mlflow.db` and restart MLflow   |
| API not accessible from browser | Allow port 8000 in Security Group                           |
| Streamlit not accessible | Allow port 8501 in Security Group                           |

---

### Cost Estimate (Free Tier)

| Service       | Free Tier       | Notes              |
| ------------- | --------------- | ------------------ |
| EC2 t2.micro  | 750 hours/month | Free for 12 months |
| EBS Storage   | 30 GB/month     | Included           |
| Data Transfer | 100 GB/month    | Outbound free      |

**Total Monthly Cost:** $0 (within Free Tier)

---

## Deployment Checklist

- [ ] AWS Account created
- [ ] IAM User created with AdminAccess
- [ ] AWS CLI installed and configured
- [ ] Key Pair created and saved in `~/.ssh/`
- [ ] EC2 Instance launched
- [ ] Security Group configured (Ports 22, 8000, 5000, 8501)
- [ ] Files uploaded via `scp`
- [ ] SSH into EC2 successful
- [ ] Python 3 and pip installed
- [ ] Python packages installed (including MLflow and Streamlit)
- [ ] Training data generated via `generate_data.py`
- [ ] MLflow server started
- [ ] Model training completed
- [ ] API running on port 8000
- [ ] Streamlit dashboard running on port 8501
- [ ] API accessible from browser
- [ ] Dashboard accessible from browser
