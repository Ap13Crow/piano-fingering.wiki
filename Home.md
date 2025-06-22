# Welcome to our wiki

## Setup

### 1 Create an Ubuntu 22.04 VM (10 min)

**1.1 Resource group (portal)**

Go to portal.azure.com → Resource groups → + Create.
Name it e.g. piano-fingering-rg, choose a region near you, click Review + Create → Create.

**1.2 Virtual machine**

Inside the new RG click + Create ▸ Azure virtual machine.
Basics
VM name: piano-fingering-vm
Image: Ubuntu 24.04 LTS (Jammy)
Size: B2s (2 vCPU, 4 GB) is enough for dev.
Authentication: SSH public key → paste ~/.ssh/id_rsa.pub (create with ssh-keygen if needed).
Inbound ports → open SSH (22).
Review + Create → Create. Wait for the “Deployment succeeded” toast.
[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal?utm_source=chatgpt.com)
CLI shortcut (same result):
az group create -n piano-fingering-rg -l westeurope
az vm create -g piano-fingering-rg -n piano-fingering-vm \
    --image UbuntuLTS --size Standard_B2s \
    --admin-username azureuser --generate-ssh-keys

### 2 Remote-SSH from VS Code (3 min)

Install the Remote – SSH extension if VS Code proposes it.
Press ⌘⇧P → Remote-SSH: Add New Host… → paste the SSH line from the portal (Connect blade, e.g. ssh azureuser@<public-ip>).
[code.visualstudio.com](https://code.visualstudio.com/docs/remote/ssh-tutorial?utm_source=chatgpt.com)
⌘⇧P → Remote-SSH: Connect to Host… → pick the entry; a new VS Code window opens, green “SSH: piano-fingering-vm” indicator appears—✅ connection done.

### 3 First-time VM configuration (8 min)

**3.1 Update & essentials**

`sudo apt update && sudo apt upgrade -y`
`sudo apt install -y git curl build-essential`

**3.2 Install Python 3.12 via Deadsnakes PPA**

`sudo add-apt-repository ppa:deadsnakes/ppa -y`
`sudo apt update`
`sudo apt install -y python3.12 python3.12-venv python3.12-dev`
`python3.12 --version   # expect Python 3.12.x`


**3.3 Git LFS**

`curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash`
`sudo apt install -y git-lfs`
`git lfs install`


**3.4 Docker Engine + Compose plugin**

`curl -fsSL https://get.docker.com | sudo sh`
`sudo usermod -aG docker $USER`
`newgrp docker    # refresh group without logging out`
`docker run hello-world   # prints “Hello from Docker!”  ✅`
[docs.docker.com](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com)

### 4 Clone your GitHub repo & set up the project (5 min)

`mkdir ~/src && cd ~/src`
`git clone https://github.com/<your-user>/piano-fingering-csp.git`
`cd piano-fingering-csp`
`python3.12 -m venv .venv && source .venv/bin/activate`
`pip install --upgrade pip`
`pip install music21 python-constraint pytest`
`pytest    # green dots = environment is ready`

music21 installs its own dependencies; no system packages needed.


Create some new data folder for the PDF and XML format of the music sheets

`mkdir -p /var/src/piano-fingering/data/pdf /var/src/piano-fingering/data/xml /var/src/piano-fingering/projects/audiveris-builds`

Get music sheet from IMSLP
A. Direct import using wget

`wget -O bach_invention8.pdf   https://s9.imslp.org/files/imglnks/usimg/6/6e/IMSLP93859-PMLP03267-Bach_invention_No_8_%282008_RSB%29.pdf`

B. Crawler with search function

...

### 5. use toprock/audiveris (one-liner)

_toprock/audiveris_ is the same container the original weidi/audiveris-docker project documents; its entry-point scans everything under /input and writes MusicXML to /output 
[github.com](https://github.com/weidi/audiveris-docker?utm_source=chatgpt.com)
[hub.docker.com](https://hub.docker.com/r/toprock/audiveris)
.

`docker pull toprock/audiveris             # ~680 MB download  :contentReference[oaicite:1]{index=1}`

`docker run --rm \`
  `-v ~/data/pdf:/input \`
  `-v ~/data/xml:/output \`
  `toprock/audiveris`



Checkpoint: You can inspect a MusicXML quickly with music21:

from music21 import converter
s = converter.parse('~/data/xml/bach_invention8.mxl')
s.show('text')


