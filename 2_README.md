# About: Comet Logistics

## Machine Information
* **Machine Name:** Comet Logistics
* **Chosen Domain:** Web Exploitation[cite: 2]
* **Operating System:** Ubuntu 24.04 LTS (Single Target Machine)[cite: 2, 3]
* **Difficulty:** Intermediate to Advanced
* **Resource Limits:** Designed to run within 8 vCPU, 16 GB RAM, and 100 GB storage limits.

---

## Short Scenario Description
**Comet Logistics** is a fictional supply chain and delivery management web application. The attacker is provided with a low-privileged employee account as initial access. 
The attack chain involves a multi-stage vulnerability exploration path:
1. **Initial Enumeration & BOLA/IDOR:** Enumerating application features and endpoints to identify Broken Object Level Authorization (BOLA) and Insecure Direct Object References (IDOR).
2. **Broken Function Level Authorization (BFLA):** Accessing restricted tabs or unauthorized administrative functions.
3. **OS Command Injection:** Leveraging a command execution vulnerability through the Manager1 role to achieve initial system command execution.
4. **Privilege Escalation:** Escalating privileges to root level (`secret_admin.txt`) to achieve complete system compromise.

---

## Milestones & Proof of Compromise
* **Milestone 1:** Successful enumeration and unauthorized access to other user orders or support tickets via IDOR/BOLA.
* **Milestone 2:** Exploitation of OS Command Injection through the manager interface.
* **Milestone 3:** Capturing the admin password located at `/Comet/secret_admin/secret_admin.txt`.
* **Final Objective:** Cracking the hashed password located at `Comet/secret_admin/secret_admin.txt`.

---

## Deployment Instructions

Starting from a clean installation of **Ubuntu 24.04 LTS**, follow these steps to deploy the challenge environment automatically:

1. Transfer all challenge source files and scripts into the target machine.
2. Open a terminal and navigate to the directory containing `setup.sh`.
3. Make the setup script executable:
   chmod +x setup.sh
4. Run the script with root (sudo) privileges[cite: 3]:
   sudo ./setup.sh
5. The script will automatically install all required packages (Python, Nginx, SQLite, etc.), configure application directories, create system users, set up flags, and start the systemd and Nginx services.

Health Checks & Verification
To verify that the application and environment are running correctly after deployment:
1. Check the status of the background web service:
   sudo systemctl status comet.service
2. Verify Nginx reverse proxy status:
   sudo systemctl status nginx
3. Test local HTTP response using curl:
   curl -I http://localhost/

Reset Instructions
To completely reset the environment, remove application files, stop services, and clear configurations back to a clean state:

1. Make the reset script executable (if not already):
   chmod +x reset.sh
2. Run the reset script with root privileges:
   sudo ./reset.sh
3. The environment will be completely cleaned, allowing you to run setup.sh again for a fresh deployment[cite: 3].

Attribution & References:
1. Developed completely as an original challenge for security assessment.   
2. Framework: Python Flask & SQLite backend with an Nginx reverse proxy.
