# Linux Hub - Kho gói APT & DNF

Kho gói chính thức cho **Seni** (Ubuntu, Debian, AlmaLinux, Rocky, RHEL & Fedora).

## Ubuntu & Debian (APT)
```bash
sudo mkdir -p /usr/share/keyrings && \
curl -fsSL https://hong98.github.io/linux-hub/key.gpg | sudo gpg --dearmor --yes -o /usr/share/keyrings/seni.gpg && \
echo "deb [signed-by=/usr/share/keyrings/seni.gpg] https://hong98.github.io/linux-hub stable main" | sudo tee /etc/apt/sources.list.d/seni.list > /dev/null && \
sudo apt update && sudo apt install -y seni
```

## AlmaLinux, Rocky & RHEL (DNF)
```bash
printf '[seni]\nname=Seni Repository\nbaseurl=https://hong98.github.io/linux-hub/rpm/$basearch\nenabled=1\ngpgcheck=1\ngpgkey=https://hong98.github.io/linux-hub/key.gpg\n' | sudo tee /etc/yum.repos.d/seni.repo > /dev/null && \
sudo dnf install -y seni
```
