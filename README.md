# Linux APT Seni APT & DNF Repository DNF Repository

Kho gói chính thức cho **Seni** (Ubuntu, Debian, AlmaLinux, Rocky, RHEL & Fedora).

## Ubuntu & Debian (APT)
```bash
sudo mkdir -p /usr/share/keyrings
curl -fsSL https://hong98.github.io/linux-hub/key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/seni.gpg
echo "deb [signed-by=/usr/share/keyrings/seni.gpg] https://hong98.github.io/linux-hub stable main" | sudo tee /etc/apt/sources.list.d/seni.list
sudo apt update && sudo apt install -y seni
```

## AlmaLinux, Rocky & RHEL (DNF)
```bash
sudo tee /etc/yum.repos.d/seni.repo > /dev/null <<'REPO'
[seni]
name=Seni Repository
baseurl=https://hong98.github.io/linux-hub/rpm/$basearch
enabled=1
gpgcheck=1
gpgkey=https://hong98.github.io/linux-hub/key.gpg
REPO
sudo dnf install -y seni
```
