# Exchange Hybrid Configuration Wizard (HCW) – ClickOnce Launch Issue

## Issue

The Exchange Hybrid Configuration Wizard (HCW) does not open after downloading it from the Exchange Admin Center (EAC) or Microsoft Hybrid Configuration Wizard.

## Symptoms

- HCW downloads successfully.
- The ClickOnce application does not launch.
- No visible error message is displayed.
- The `.application` file is not associated with the ClickOnce Application Deployment Support Library.

## Cause

The `.application` file extension may no longer be associated with the ClickOnce Application Deployment Support Library.

This file association issue can prevent the Exchange Hybrid Configuration Wizard from launching correctly.

## Resolution

### Step 1 – Close Browser Windows

Close all open browser windows before starting the troubleshooting process.

### Step 2 – Create a Temporary Application File

Create a blank text file and rename it to:

`Temp.application`

### Step 3 – Associate the File with Notepad

Right-click `Temp.application`.

Select:

`Open with → Notepad`

If prompted, select:

`Always use this app`

### Step 4 – Associate the File with ClickOnce

Repeat the **Open with** process.

Select:

`ClickOnce Application Deployment Support Library`

Set it as the default application for `.application` files.

### Step 5 – Delete the Temporary File

Delete the `Temp.application` file after the file association has been restored.

### Step 6 – Launch HCW

Reopen the browser and download/launch the Exchange Hybrid Configuration Wizard again.

Microsoft Hybrid Configuration Wizard:

https://aka.ms/HybridWizard

## Expected Result

The Exchange Hybrid Configuration Wizard should launch normally after the `.application` file association is restored.

## Troubleshooting Notes

If the issue continues after correcting the `.application` file association, further investigation may be required for:

- ClickOnce configuration
- .NET Framework
- Windows application associations
- Browser configuration
- Windows security settings
- Exchange Hybrid Configuration Wizard prerequisites

## Disclaimer

This document is provided for technical troubleshooting and knowledge-sharing purposes.

Always validate the procedure in a test environment where possible and follow your organization's change-management procedures.

## Microsoft Reference

Microsoft Exchange Hybrid Configuration Wizard:

https://aka.ms/HybridWizard


https://support.microsoft.com/en-US/servicing/Exchange/server/can-t-install-or-open-exchange-server-hybrid-configuration-wizard-hcw
