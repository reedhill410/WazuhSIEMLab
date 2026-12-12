# WazuhSIEMLab

## Lab Overview

| Category | Details |
|---|---|
| Platform | Wazuh |
| Challenge | Setup and Launch a SIEM via Wazuh |
| Category | Security Information and Event Management |
| Tools Used | Unbuntu Linux, Wazuh |

## Objective

Deploy and configure a Wazuh SIEM platform within an Ubuntu virtual machine using VMware to establish a security monitoring environment. The objective is to gain hands-on experience with log collection, threat detection, and security event monitoring.

## 1. Tools Used

- VMware Workstation
- Ubuntu Linux
- Windows 11
- Wazuh SIEM
- Wazuh Agents
- Linux Terminal

## 2. Walkthrough Steps

# Step 1: Create Ubuntu Virtual Machine

1. Open VMware Workstation.
2. Select **Create a New Virtual Machine**.
3. Select the Ubuntu ISO file.
4. Complete the Ubuntu installation.
5. Log into Ubuntu.

<img width="2559" height="1439" alt="Screenshot 2026-12-01 150310" src="https://github.com/user-attachments/assets/d258ad2c-496c-4e0b-9eba-139c581bd37b" />
<img width="2559" height="1439" alt="Screenshot 2026-12-01 151148" src="https://github.com/user-attachments/assets/bf7f5496-70fb-460b-91c4-8f3e4aca6f8a" />


Install curl:

```bash
sudo apt-get install curl
```

<img width="1563" height="798" alt="Screenshot 2026-12-01 162213" src="https://github.com/user-attachments/assets/7a144946-c61d-439f-b166-17e14bb91341" />

# Step 2: Install Wazuh SIEM Server

On the Ubuntu VM, open the terminal.

Download and execute the Wazuh installation assistant:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
<img width="2559" height="1439" alt="Screenshot 2026-12-01 162617" src="https://github.com/user-attachments/assets/ff1bed34-0be6-492d-938a-cf06e7ae3555" />

This installs the following components:

- Wazuh Indexer
- Wazuh Server (Manager)
- Wazuh Dashboard

Allow the installation to finish.

### Save Login Credentials

The installation will generate an administrator username and password.

Save these credentials securely.

If you need to retrieve the generated passwords later:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

### Find Ubuntu IP Address

```bash
ip -a
```

<img width="2545" height="1439" alt="Screenshot 2026-12-01 162631" src="https://github.com/user-attachments/assets/3d79a806-c940-46f0-b839-3426a99ffae4" />

Record the IP address. This will be used when connecting monitoring agents to the Wazuh server.

# Step 3: Access Wazuh Dashboard

1. Open a web browser.
2. Enter the Ubuntu VM's IP address using HTTPS:

```text
https://YOUR-UBUNTU-IP
```

<img width="771" height="33" alt="Screenshot 2026-12-01 162757" src="https://github.com/user-attachments/assets/45a3efda-532b-4b03-bad5-995f5e0bab47" />


3. Accept the self-signed certificate warning in your lab environment.
4. Log in using the credentials generated during installation.

Explore the Wazuh dashboard.

<img width="2559" height="1439" alt="Screenshot 2026-12-01 163756" src="https://github.com/user-attachments/assets/8936870e-e801-46a5-89cc-cc410d1cdbb9" />
<img width="2559" height="1439" alt="Screenshot 2026-12-01 163826" src="https://github.com/user-attachments/assets/abdae81a-6f95-49ea-893c-08e2e4df4311" />

# Step 4: Configure Linux Monitoring Agent

On the second Ubuntu/Linux machine, open the terminal.

### Install Linux Agent

Since I'm using an Unbuntu VM, I'm going to select the Debian agent because Ubuntu is Debian-based Linux.

For the server address, you'll use the address of the Unbuntu machine.

Feel free to give the agent a name (mine being "Unbuntu-SIEM-User").

You'll then be given a generated command that can be copy and pasted into the Linux terminal.

Replace `YOUR-UBUNTU-IP` with the IP address of the Wazuh SIEM server.

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb && sudo WAZUH_MANAGER='YOUR-UNBUNTU-IP' WAZUH_AGENT_NAME='Ubuntu-SIEM-User' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
```

### Start Wazuh Agent

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

<img width="2559" height="1439" alt="Screenshot 2026-12-01 163954" src="https://github.com/user-attachments/assets/7e6fa4f4-5ee0-425c-9c12-a049dd30d088" />
<img width="2559" height="1439" alt="Screenshot 2026-12-01 171252" src="https://github.com/user-attachments/assets/3c160386-c927-4df0-9a88-69bca8fc67fb" />
<img width="2559" height="1439" alt="Screenshot 2026-12-01 171627" src="https://github.com/user-attachments/assets/8f6a920f-b838-4508-9b00-b7e39d92beee" />

Now you can let the agent collect data, let the Wazuh server analyze it, and then the dashboard will let you investigate what happened.

## 3. Skills Learned

- Ubuntu Linux installation and administration.
- VMware virtual machine configuration.
- Wazuh SIEM installation and deployment.
- Linux command-line administration.


## 4. Key Takeaways

This project provided hands-on experience deploying a SIEM environment.
I gained experience with Linux administration, virtualization, agent deployment, and SIEM environments by learning how a SIEM platform collects information from multiple systems and provides visibility into potential security threats.

## 5. References

- [Joshua Clarke – Wazuh SIEM Installation Walkthrough](https://www.youtube.com/watch?v=bltbJ2TUQWU)
- [Official Wazuh Documentation](https://documentation.wazuh.com/current/index.html)
- [Wazuh Quickstart Installation Guide](https://documentation.wazuh.com/current/quickstart.html)
