## What you'll need

You can use Azure Cloud Shell which comes preloaded with all necessary tools. If you prefer to use your own workstation.

### Windows

* Bicep

  Install Bicep using `winget install -e -h -s winget --id Microsoft.Bicep`.

* VS Code, preferably with the Bicep and PowerShell extensions

  Recommended VS Code extensions:
  * Bicep
  * PowerShell

  Install VS Code using 
  `winget install -e -h -s winget --id Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'`.

* PowerShell 7

  Install PowerShell 7 using `winget install -e -h -s winget --id Microsoft.PowerShell`.

* The `Az` PowerShell modules

  Install the Az modules using `Install-Module Az`.

### Linux

* Bicep

```sh
curl -Lo bicep https://github.com/Azure/bicep/releases/latest/download/bicep-linux-x64
chmod +x ./bicep
sudo mv ./bicep /usr/local/bin/bicep
```

* Powershell 7

Debian-based:
```sh
sudo apt-get update
sudo apt-get install -y wget
source /etc/os-release
wget -q https://packages.microsoft.com/config/debian/$VERSION_ID/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install -y powershell
```

Fedora-based:
```sh
# Get version of RHEL
source /etc/os-release
if [ ${VERSION_ID%.*} -lt 8 ]
then majorver=7
elif [ ${VERSION_ID%.*} -lt 9 ]
then majorver=8
else majorver=9
fi

curl -sSL -O https://packages.microsoft.com/config/rhel/$majorver/packages-microsoft-prod.rpm
sudo rpm -i packages-microsoft-prod.rpm
rm packages-microsoft-prod.rpm
sudo dnf -y update
# Install PowerShell
sudo dnf -y install powershell
```

* The `Az` PowerShell Modules

Launch a new PowerShell shell session
```sh
pwsh
```

```powershell
Install-Module Az
```

### Optional, but strongly recommended

Create a Key Vault to hold certain deployment time secrets, such as the usernames and passwords for VMs and domain.

## Getting started

1. Clone this repo; or fork it to your account and then clone.
1. Open the cloned repo with VS Code.
   If using Cloud Shell, you don't need to open the entire repo.
1. If using VS Code, open a PowerShell 7 (pwsh) terminal.

Gather info: network address space, security group, AD information (if using AD auth)

### Deploying the hub

1. Create a bicepparam file.
   - Start from a sample file or create a new file using the VS Code Bicep extension.
1. Complete all parameters required for your chosen deployment type.
1. Ensure you're logged in to Azure with an account with the appropriate permissions on your research hub subscription. Owner is the recommended role (because RBAC assignments are made), but User Access Administrator combined with Contributor also works.
1. Execute the deployment using the deploy.ps1 file with the following required parameters:
   - `-TemplateParameterFile`
   - `-TargetSubscriptionId`
   - `-Location`

   The script supports the `-WhatIf` and `-Verbose` parameters.

### Deploying a spoke

Content pending.