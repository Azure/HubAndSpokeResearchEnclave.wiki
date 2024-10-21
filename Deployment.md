# What you'll need

* Bicep
* VS Code, preferably with the Bicep and PowerShell extensions
* PowerShell 7
* The `Az` PowerShell modules

# Getting started

1. Clone this repo; or fork it to your account and then clone.
1. Open the cloned folder with VS Code.
1. Open a PowerShell 7 (pwsh) terminal in VS Code.

Key Vault for usernames and passwords

Gather info: network address space, security group, AD information (if using AD auth)

# Deploying the hub

1. Create a bicepparam file.
   - Start from a sample file or create a new file using the VS Code Bicep extension.
1. Complete all parameters required for your chosen deployment type.
1. Execute the deployment using the deploy.ps1 file with the following required parameters:
   - `-TemplateParameterFile`
   - `-TargetSubscriptionId`
   - `-Location`

   The script supports the `-WhatIf` and `-Verbose` parameters.

# Deploying a spoke

1. 