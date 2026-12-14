# Ansible on AWS EC2 -- Step-by-Step Beginner Demo

## Objective

Use one Ubuntu EC2 instance as the **Ansible control node** to manage
another Ubuntu EC2 instance (the **managed node**) over SSH. You will
install Ansible, configure SSH, create an inventory, test connectivity,
and install/start Apache remotely.

## 1. Architecture

  Instance               Role
  ---------------------- -------------------------------------
  `ansible-controller`   Runs Ansible commands
  `ansible-managed`      Receives and executes Ansible tasks

The controller connects to the managed node using SSH (TCP port 22).
Launch both in the same AWS Region and preferably the same VPC.

## 2. Launch two EC2 instances

In **AWS Console → EC2 → Instances → Launch instances**, launch two
instances:

-   Name them `ansible-controller` and `ansible-managed`.
-   Choose **Ubuntu Server 24.04 LTS**.
-   Select an instance type available to your account and suitable for a
    short lab.
-   Create/select a key pair and keep the private key secure.
-   Use the same VPC; preferably use the same subnet.

### Security group rules

-   Controller inbound: SSH (TCP 22) from **your current public IP**.
-   Managed node inbound: SSH (TCP 22) from the **controller's security
    group** (recommended), or the controller's private IP.
-   Do not expose SSH to `0.0.0.0/0`.
-   Record the controller's public IP and the managed node's private IP.

## 3. Connect to the controller and install Ansible

From your laptop, go to the folder containing your downloaded EC2 key:

``` bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@CONTROLLER_PUBLIC_IP
```

Replace the key filename and IP with your own values.

On the controller, run:

``` bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

The version command should display the installed Ansible version.
Ansible is installed on the control node; it does not need to be
installed on the managed Linux node.

## 4. Configure SSH from controller to managed node

### 4.1 Generate a key on the controller

Run on the controller:

``` bash
ssh-keygen -t ed25519
```

Press Enter to accept the default location. For this introductory lab,
you may leave the passphrase empty. In production, follow your
organization's key security policy.

Display the public key:

``` bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete output line. The files are:

-   `~/.ssh/id_ed25519` -- private key; never share it.
-   `~/.ssh/id_ed25519.pub` -- public key; add this to the managed node.

### 4.2 Add the public key to the managed node

Open a second terminal on your laptop and connect to the managed node
using the EC2 key pair:

``` bash
ssh -i my-key.pem ubuntu@MANAGED_PUBLIC_IP
```

On the managed node, run:

``` bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste the public key copied from the controller as one complete line.
Save and exit, then run:

``` bash
chmod 600 ~/.ssh/authorized_keys
exit
```

### 4.3 Test SSH from the controller

Return to the terminal connected to the controller:

``` bash
ssh ubuntu@MANAGED_PRIVATE_IP
```

Replace the placeholder with the managed node's private IP. The first
connection may ask you to confirm the host fingerprint. You should now
connect without specifying your laptop's EC2 private key. Exit the
managed node:

``` bash
exit
```

If this fails, check the username, private IP, security group source,
SSH key contents, and file permissions.

## 5. Create the inventory file

On the controller:

``` bash
mkdir -p ansible-demo
cd ansible-demo
nano inventory.ini
```

Add this content, replacing the private IP:

``` ini
[web]
webserver ansible_host=MANAGED_PRIVATE_IP ansible_user=ubuntu
```

Meaning: - `[web]` -- inventory group. - `webserver` -- inventory name
for the machine. - `ansible_host` -- actual IP address. - `ansible_user`
-- remote Linux username.

Check the inventory:

``` bash
ansible-inventory -i inventory.ini --list
```

## 6. Run your first Ansible ping

From the `ansible-demo` directory:

``` bash
ansible all -i inventory.ini -m ping
```

Expected output (format may vary):

``` text
webserver | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

-   `webserver` -- inventory hostname.
-   `SUCCESS` -- Ansible connected and ran the module.
-   `changed: false` -- no configuration change was made.
-   `ping: pong` -- Ansible's ping module succeeded.

**Important:** Ansible's `ping` module is not the same as the Linux
`ping` command. It tests Ansible connectivity and module execution over
SSH; it is not an ICMP network test.

## 7. Install Apache remotely

Run on the controller:

``` bash
ansible all -i inventory.ini -m apt -a "name=apache2 state=present update_cache=yes" -b
```

-   `all` -- target all inventory hosts.
-   `-i inventory.ini` -- use this inventory.
-   `-m apt` -- use the Ubuntu/Debian package module.
-   `name=apache2` -- package to install.
-   `state=present` -- ensure it is installed.
-   `update_cache=yes` -- refresh package cache.
-   `-b` -- use privilege escalation (become root).

The remote `ubuntu` user needs sudo privileges. If sudo requires a
password, add `-K` to ask for it.

## 8. Start and verify Apache

Start the service and enable it at boot:

``` bash
ansible all -i inventory.ini -m service -a "name=apache2 state=started enabled=yes" -b
```

Verify:

``` bash
ansible all -i inventory.ini -m command -a "systemctl is-active apache2"
```

Expected result includes:

``` text
active
```

## 9. Optional: View the Apache page

To view Apache in a browser, add an inbound HTTP rule to the managed
node's security group:

-   Type: HTTP
-   Protocol: TCP
-   Port: 80
-   Source: your public IP (recommended for this demo)

Open `http://MANAGED_PUBLIC_IP` in your browser. Use the managed node's
public IP. Do not open HTTP to the internet unless needed.

## 10. Troubleshooting

  -----------------------------------------------------------------------
  Symptom                             What to check
  ----------------------------------- -----------------------------------
  `UNREACHABLE`                       Private IP, SSH access, routes, and
                                      security group

  `Permission denied (publickey)`     `ansible_user`, authorized key, SSH
                                      permissions

  Connection timeout                  Port 22, security groups, network
                                      ACLs, routes

  Python interpreter error            Python 3 on the managed Ubuntu node

  Become/sudo error                   Remote user sudo privileges; use
                                      `-K` if a password is required

  Apache install fails                Package repository access and
                                      outbound internet/NAT connectivity
  -----------------------------------------------------------------------

Useful checks:

``` bash
ssh ubuntu@MANAGED_PRIVATE_IP
ansible all -i inventory.ini -m ping -vvv
```

`-vvv` displays detailed diagnostic information.

## 11. Student submission checklist

-   [ ] Screenshot showing both EC2 instances running.
-   [ ] Screenshot of `ansible --version`.
-   [ ] `inventory.ini` file.
-   [ ] Screenshot of successful SSH from controller to managed node.
-   [ ] Screenshot of successful Ansible ping.
-   [ ] Screenshot showing Apache installation and active service.
-   [ ] Short explanation of control node, managed node, inventory, SSH,
    and ad-hoc commands.

## 12. Clean up

When finished:

1.  Terminate both lab EC2 instances if they are no longer needed.
2.  Remove lab-only security group rules or security groups that are no
    longer needed.
3.  Check for other resources created during the lab.

Stopping an EC2 instance may not stop all charges; attached EBS volumes
can continue to incur costs. Terminate lab instances when you no longer
need them. Keep SSH private keys secure and never upload them to GitHub.

## Quick command reference

``` bash
# Install Ansible on controller
sudo apt update
sudo apt install ansible -y
ansible --version

# Generate controller SSH key
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub

# Create inventory
mkdir -p ansible-demo
cd ansible-demo
nano inventory.ini

# Test Ansible connectivity
ansible all -i inventory.ini -m ping

# Install Apache
ansible all -i inventory.ini -m apt -a "name=apache2 state=present update_cache=yes" -b

# Start Apache
ansible all -i inventory.ini -m service -a "name=apache2 state=started enabled=yes" -b

# Verify Apache
ansible all -i inventory.ini -m command -a "systemctl is-active apache2"
```
