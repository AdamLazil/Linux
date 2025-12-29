### 1. Virtual Machine & Network Setup

- VM connected to **private network**
- Static IP assigned manually

Example network configuration:

```text
IP address: 192.168.10.21
Netmask:    255.255.255.0
Gateway:    192.168.10.20
```

Verification commands

```bash
ip a
ip route
ping
```

### 2. Initial System setup

```bash
sudo apt update && sudo apt upgrade -y
```

### 3. User management

```bash
sudo adduser sysadmin
sudo usermod -aG sudo sysadmin

groups sysadmin
```

### 4. SSK Key

generation RSA key on **Host machine**

```bash
ssh-keygen -t rsa -b 4096

```

...in progres
