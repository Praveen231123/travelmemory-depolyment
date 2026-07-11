# travelmemory-depolyment
This assignment is long, and giving every command in one response would exceed the response limit. The best way is to complete it in phases.

### Deployment Plan

1. **Part 1:** AWS Setup (EC2, Security Groups, SSH, Install Node, Nginx, Git, PM2)
2. **Part 2:** Clone the TravelMemory project and configure the Backend
3. **Part 3:** Configure MongoDB Atlas and `.env`
4. **Part 4:** Configure React Frontend
5. **Part 5:** Nginx Reverse Proxy
6. **Part 6:** PM2 Process Manager
7. **Part 7:** Create Multiple Backend and Frontend Instances
8. **Part 8:** AWS Application Load Balancer
9. **Part 9:** Cloudflare Domain Configuration
10. **Part 10:** Documentation with screenshots
11. **Part 11:** Draw.io Architecture Diagram
12. **Part 12:** GitHub Submission

---

# PART 1 – AWS EC2 SETUP

## Step 1 Create AWS Account

Login to AWS Console.

Open

```
https://console.aws.amazon.com
```

---

## Step 2 Launch EC2

Search

```
EC2
```

Click

```
Launch Instance
```

Name

```
travel-memory
```

AMI

```
Ubuntu Server 22.04 LTS
```

Instance Type

```
t2.micro
```

Key Pair

```
Create New Key Pair
```

Name

```
travel-key
```

Download

```
travel-key.pem
```

Save it.

---

## Step 3 Security Group

Create security group

Allow

| Type  | Port |
| ----- | ---- |
| SSH   | 22   |
| HTTP  | 80   |
| HTTPS | 443  |

Click

```
Launch Instance
```

Wait until running.

---

## Step 4 Connect to EC2

Open terminal

Move to the folder where `.pem` exists

Run

```bash
chmod 400 travel-key.pem
```

Connect

```bash
ssh -i travel-key.pem ubuntu@EC2_PUBLIC_IP
```

Example

```bash
ssh -i travel-key.pem ubuntu@54.196.xxx.xxx
```

---

# Step 5 Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 6 Install Git

```bash
sudo apt install git -y
```

Check

```bash
git --version
```

---

# Step 7 Install NodeJS 20

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
```

Then

```bash
sudo apt install nodejs -y
```

Verify

```bash
node -v
npm -v
```

---

# Step 8 Install Nginx

```bash
sudo apt install nginx -y
```

Start

```bash
sudo systemctl start nginx
```

Enable

```bash
sudo systemctl enable nginx
```

Check

```bash
systemctl status nginx
```

Visit

```
http://YOUR_PUBLIC_IP
```

You should see

```
Welcome to nginx
```

---

# Step 9 Install PM2

```bash
sudo npm install -g pm2
```

Verify

```bash
pm2 -v
```

---

# Step 10 Clone Repository

Go home

```bash
cd ~
```

Clone

```bash
git clone https://github.com/UnpredictablePrashant/TravelMemory.git
```

Go inside

```bash
cd TravelMemory
```

Check folders

```bash
ls
```

You should see something like

```
backend
frontend
README.md
```

---

# Step 11 Install Backend Packages

```bash
cd backend
```

Install

```bash
npm install
```

---

# Step 12 Install Frontend Packages

Go back

```bash
cd ..
```

Go frontend

```bash
cd frontend
```

Install

```bash
npm install
```

---

At this point your EC2 server is completely ready.

---

## What comes next

The next part covers:

* MongoDB Atlas setup
* Creating the `.env` file
* Running the backend
* Configuring the React frontend (`urls.js`)
* Setting up Nginx as a reverse proxy
* Running the app with PM2

After that, we'll cover:

* Multiple backend/frontend instances
* AWS Application Load Balancer
* Cloudflare custom domain
* Draw.io architecture diagram
* Complete documentation with screenshots for submission.

Following these steps in order will satisfy all the requirements listed in your assignment.
