# คู่มือติดตั้ง WSL2 + Docker Engine (ไม่ใช้ Docker Desktop) บน Windows 11 Pro

คู่มือนี้ใช้ Docker Engine ที่ลงตรงในตัว WSL distro แทน Docker Desktop เพื่อเลี่ยงเงื่อนไข license ที่ Docker Desktop กำหนดไว้สำหรับหน่วยงานรัฐ ฟังก์ชันการใช้งาน (`docker`, `docker compose`) เหมือนกันทุกอย่าง ต่างกันแค่ไม่มีหน้า GUI

---

## ขั้นที่ 1: เปิดใช้งาน WSL2 และลง Ubuntu

เปิด **PowerShell แบบ Run as Administrator** แล้วรันคำสั่ง:

```powershell
wsl --install -d Ubuntu
```

คำสั่งนี้จะเปิดใช้ฟีเจอร์ WSL2 ที่จำเป็นทั้งหมด และติดตั้ง Ubuntu ให้อัตโนมัติ หลังจบให้ **รีสตาร์ทเครื่อง**

หลังรีสตาร์ท Ubuntu จะเปิดเองและให้ตั้ง username/password ของผู้ใช้ใน Linux (คนละชุดกับ Windows ได้)

ตรวจสอบว่าใช้ WSL เวอร์ชัน 2 และอัปเดตล่าสุด:

```powershell
wsl --update
wsl -l -v
```

ในคอลัมน์ VERSION ต้องเป็น `2`

---

## ขั้นที่ 2: เปิดใช้ systemd ใน WSL (จำเป็นสำหรับ Docker)

ใน Ubuntu (WSL) สร้าง/แก้ไฟล์ `/etc/wsl.conf`:

```bash
sudo nano /etc/wsl.conf
```

ใส่เนื้อหานี้ลงไป:

```ini
[boot]
systemd=true
```

บันทึกไฟล์ (Ctrl+O, Enter, Ctrl+X) แล้วปิด WSL ทั้งหมดจาก PowerShell:

```powershell
wsl --shutdown
```

แล้วเปิด Ubuntu ขึ้นมาใหม่อีกครั้ง

---

## ขั้นที่ 3: ติดตั้ง Docker Engine

อัปเดตแพ็กเกจก่อน:

```bash
sudo apt update && sudo apt upgrade -y
```

ลงไลบรารีที่ต้องใช้สำหรับเพิ่ม repository ของ Docker:

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

เพิ่ม repository ของ Docker เข้าไปใน apt:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```

ติดตั้ง Docker Engine พร้อม plugin ที่จำเป็น (รวม `docker compose`):

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## ขั้นที่ 4: เปิดใช้งาน Docker service

เนื่องจากเปิด systemd ไว้แล้วในขั้นที่ 2 ให้ตั้งให้ Docker เริ่มทำงานเองทุกครั้งที่เปิด WSL:

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

ถ้าเห็นสถานะ `active (running)` แสดงว่าใช้งานได้แล้ว

---

## ขั้นที่ 5: ใช้คำสั่ง docker โดยไม่ต้อง sudo ทุกครั้ง

เพิ่ม user ปัจจุบันเข้ากลุ่ม `docker`:

```bash
sudo usermod -aG docker $USER
```

ปิดและเปิด WSL ใหม่เพื่อให้สิทธิ์มีผล:

```powershell
wsl --shutdown
```

เปิด Ubuntu ใหม่ แล้วทดสอบ:

```bash
docker run hello-world
```

ถ้าเห็นข้อความ "Hello from Docker!" แสดงว่าทุกอย่างพร้อมใช้งาน

---

## ขั้นที่ 6: ตั้งค่า Shell (เลือก zsh หรือใช้ bash ต่อ)

ถ้าต้องการ UX ที่ดีขึ้น (autocomplete, theme, history search) แนะนำ zsh:

```bash
sudo apt install -y zsh
chsh -s $(which zsh)
```

ลง oh-my-zsh เพื่อให้ตั้งค่า/ใช้ plugin ได้ง่าย:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

ปิดและเปิด terminal ใหม่อีกครั้งเพื่อให้ zsh เป็น shell หลัก

> หมายเหตุ: ถ้าจะเขียนสคริปต์อัตโนมัติ ให้เขียนด้วย bash เสมอ (`#!/bin/bash`) ส่วน zsh ใช้เป็น interactive shell ตอนพิมพ์คำสั่งเองก็พอ

---

## ขั้นที่ 7: ตั้งค่าเสริมที่ช่วยให้ทำงานลื่นขึ้น

**เก็บไฟล์โปรเจกต์ไว้ใน WSL filesystem** อย่าทำงานผ่าน `/mnt/c/...` เพราะ Docker volume mount จาก Windows filesystem จะช้ากว่ามาก:

```bash
mkdir -p ~/projects
cd ~/projects
```

**ใช้ VS Code กับ WSL โดยตรง** ลง extension ชื่อ "WSL" ใน VS Code บน Windows จากนั้นในเทอร์มินัล WSL พิมพ์:

```bash
cd ~/projects/your-project
code .
```

VS Code จะเปิดและทำงานเชื่อมกับไฟล์ใน WSL โดยตรง ไม่ใช่ผ่าน network share

**ติดตั้ง Windows Terminal** (จาก Microsoft Store) แล้วตั้ง Ubuntu เป็น default profile จะใช้งานสะดวกกว่า terminal ของ WSL ที่เปิดมาเอง

---

## สรุปคำสั่งตรวจสอบทั้งระบบ

```bash
docker --version
docker compose version
docker run hello-world
```

ถ้าทั้งสามคำสั่งทำงานได้ปกติ แปลว่าระบบ WSL2 + Docker Engine (ไม่มี Docker Desktop) พร้อมใช้งานเต็มรูปแบบแล้ว
