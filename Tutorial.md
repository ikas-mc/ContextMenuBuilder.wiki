# Tutorial


## Table of Contents

* [Prerequisites](#prerequisites)
* [Step 1 · Install WinApp CLI](#step-1--install-winapp-cli)
* [Step 2 · Configure App Settings](#step-2--configure-app-settings)
* [Step 3 · Create a Signing Certificate](#step-3--create-a-signing-certificate)
* [Step 4 · Import a Template Package](#step-4--import-a-template-package)
* [Step 5 · Manage and Install Menu Packages](#step-5--manage-and-install-menu-packages)
* [Troubleshooting](#troubleshooting)

---

## Prerequisites

| Requirement | Details |
|---|---|
| Operating System | Windows 11 (Windows 11 Shell is required for context menu extensions) |
| Account Privileges | **Administrator rights** are required when installing certificates |
| Network Access | Required to download tools and template packages from GitHub |

---

## Step 1 · Install WinApp CLI

> Corresponds to **Step 1 · Install WinApp CLI** in the Setup Wizard.
> WinApp CLI is a command-line tool published by Microsoft. It is used to build MSIX packages, generate certificates, and perform related signing operations.

### 1.1 Download

1. Click **"Open WinApp CLI releases"** on the Wizard page, or navigate directly to:
   ```
   https://github.com/microsoft/winappcli/releases
   ```
2. Locate the latest release and select the appropriate file for your CPU architecture:

   | File | Description |
   |---|---|
   | `winappcli_x64.msix` | MSIX installer package — double-click to install (recommended) |
   | `winappcli-x64.zip` | Archive — must be extracted and the executable path configured manually |

   > ⚠️ The majority of modern Windows 11 machines use the x64 (AMD64) architecture. If you are running an ARM-based device (e.g., Surface Pro X, Snapdragon-powered laptops), select the arm64 variant instead.

### 1.2 Install via MSIX (Recommended)

1. Double-click the downloaded `winappcli_x64.msix` file.
2. Click **Install** in the system installer dialog and wait for the installation to complete.
3. Once installed, `winapp.exe` is typically located at:
   ```
   C:\Program Files\WindowsApps\Microsoft.WinAppCLI_<version>_x64__<publisherId>\winapp.exe
   ```
   > This path is managed by Windows and may vary across versions. If `winapp.exe` has been added to the system `PATH` environment variable during installation, you can simply enter `winapp.exe` in the Settings field and the OS will resolve it automatically.

### 1.3 Install via ZIP (Manual)

1. Extract `winappcli-x64.zip` to a stable, permanent directory, for example:
   ```
   C:\Tools\winappcli\
   ```
2. Verify that `winapp.exe` is present in the extracted directory.
3. Note the **full absolute path** to `winapp.exe`, for example:
   ```
   C:\Tools\winappcli\winapp.exe
   ```
   You will need to enter this path in Settings in the next step.

---

## Step 2 · Configure App Settings

> Configure all required paths and options so the app can locate your tools, template files, and output directories.

### 2.1 Open Settings

Click **"Open settings"** on the Wizard page, or select **Settings** from the left navigation panel.

### 2.2 Required Configuration Fields

| Field | Description | Example Value |
|---|---|---|
| **WinApp CLI path** | Full absolute path to `winapp.exe` | `C:\Tools\winappcli\winapp.exe`, or just `winapp.exe` if it is on `PATH` |
| **Menu package prefix** | Prefix string used to filter and query installed menu packages | `CMC.` (note the trailing period) |
| **Menu backup folder** | Directory where menu file backups are stored | `C:\CMCBackup\` |
| **Menu package template folder** | Directory containing the imported template files | `C:\CMCTemplate\` |

### 2.3 Configuration Steps

1. Enter the path to `winapp.exe` (recorded in Step 1) in the **WinApp CLI path** field.
2. Enter a package name prefix in the **Menu package prefix** field, e.g., `CMC.`. This value is used to filter installed packages when querying on the Menus page.
3. Click the folder picker next to **Menu backup folder** and select or create a dedicated backup directory.
4. Click the folder picker next to **Menu package template folder** and select the template directory. This can be left empty for now and filled in after completing Step 4.
5. Settings are persisted automatically. Return to the Wizard page when done.

---

## Step 3 · Create a Signing Certificate

> An MSIX package must be digitally signed before it can be installed on Windows. This step covers generating or importing the PFX certificate used for signing.

### 3.1 Open the Certificate Page

Click **"Open certificate page"** on the Wizard page, or select **Certificate** from the left navigation panel.

### 3.2 Create a New Certificate (Recommended for New Users)

Switch to the **"Create certificate"** tab and fill in the following fields:

| Field | Description | Recommended Value |
|---|---|---|
| **Subject** | The X.509 distinguished name (DN) for the certificate subject | `CN=CMC-TEST` |
| **Valid days** | Certificate validity period in days | `3650` (approximately 10 years) |
| **PFX password** | Password used to protect the exported PFX file | A custom password of your choice, or leave blank to use the default `password` |

1. Click the **"Create"** button.
2. Monitor the output area at the bottom of the page. A success message indicates the PFX file has been generated and saved to the app data directory.

### 3.3 Install the Certificate as Trusted (Required)

For a locally-signed MSIX package to install without errors, its signing certificate must be present in the system's trusted certificate store:

1. Switch to the **"Certificate info"** tab and confirm the certificate has been loaded correctly.
2. Click **"Install As Trusted Cert"** to install the certificate via WinApp CLI into the Local Machine trusted store.
   - Alternatively, click **"Install locally"** to install it directly into the **Local Machine > Trusted People** store.
   - Both operations require **elevated (administrator) privileges**. A UAC prompt will appear — click **Yes** to proceed.
3. After a successful installation, the status area will display:
   ```
   Installed(Local Machine > Trusted People): Yes
   ```

### 3.4 Import an Existing Certificate (Optional)

If you already have a `.pfx` certificate file, switch to the **"Import existing certificate"** tab:
1. Click **"Select cert PFX"** and select your existing `.pfx` file.
2. If the file is password-protected, enter the password in the **Password** field. Check **Remember password** to avoid re-entering it on subsequent loads.
3. Click **"Import"** to complete the import.

---

## Step 4 · Import a Template Package

> The template package (ContextMenuCustomAnyPackage) provides the MSIX scaffolding — including the `AppxManifest.xml` and required package structure — that all custom menu packages are built from. It must be imported before any menu package can be generated.

### 4.1 Open the Template Page

Click **"Open template page"** on the Wizard page, or select **Template** from the left navigation panel.

### 4.2 Download the Template

Switch to the **"Import template"** tab and click **"Download template"**. Your browser will open the download page.

> **Important:** You must download the file whose name contains `CMC_ANY`, for example:
> ```
> ContextMenuCustom-CMC_ANY-x.x.x.zip
> ```
> After downloading, **extract** the ZIP archive to obtain the `.msix` file inside (e.g., `ContextMenuCustomAnyPackage_x_x.msix`).
>
> ⚠️ Only template packages matching the `*CMC_ANY*` naming pattern are supported. Other variants are incompatible and will fail to import.

### 4.3 Import the Template

1. On the **"Import template"** tab, click **"Select file"**.
2. In the file picker dialog, navigate to and select the `.msix` file extracted in the previous step.
3. Click **"Import"** and wait for the status area to show `Template imported.`
4. Switch to the **"Template info"** tab and verify that the **Identity** and **Display name** fields have been populated correctly.
5. Optionally, click **"Open template folder"** to reveal the directory where template files were extracted. Copy this path and paste it into the **Menu package template folder** field in Settings.

---

## Step 5 · Manage and Install Menu Packages

> With all prerequisites in place, you can now create, sign, install, and edit custom Windows 11 context menu packages.

### 5.1 Open the Menus Page

Click **"Open menus page"** on the Wizard page, or select **Menus** from the left navigation panel.

### 5.2 Create a New Menu Package

1. On the **Menu Packages** page, click **"Add"** to open the menu package editor.
2. Fill in the following fields:

   | Field | Description | Example |
   |---|---|---|
   | **Package ID** | A globally unique identifier for the package | `CMC.MyMenu` |
   | **App display name** | The display name registered with Windows (must be unique across packages) | `cmc` |
   | **Package version** | The four-part version number of the package | `1.0.0.0` |

3. Click **"Generate and sign"**. The app will automatically:
   - Copy files from the imported template directory
   - Update `AppxManifest.xml` with the specified identity and version
   - Invoke WinApp CLI to build and sign the MSIX package using the configured certificate
4. Once packaging succeeds, click **"Install"** to install the package on the local machine.

### 5.3 Edit Menu JSON Files

After the package is installed, you can add or modify menu definitions:
1. On the **Menus** page, select your package from the list and click **"Menus"** to open the menu detail page.
2. Click **"New"** to create a new menu definition file. Enter a file name (e.g., `menu.json`).
3. Write your menu configuration in JSON format in the built-in editor, then click **"Save"**.
4. After saving, click **"Upgrade"** to re-package and upgrade the installed package. The updated context menu entries will take effect immediately after the upgrade completes.

### 5.4 Backup and Restore

- Click **"Backup"** to copy the current menu files to the backup directory configured in Settings.
- Click **"Restore"** to overwrite the current menu files with the most recent backup.
- Click **"Open Backup Folder"** to open the backup directory in File Explorer.

---

## Troubleshooting

### Q1: "Generate and sign" fails with `Failed to start WinApp CLI`

**Cause:** The WinApp CLI executable path is not configured correctly or the file does not exist at the specified location.

**Resolution:**
1. Open the **Settings** page.
2. Verify that the **WinApp CLI path** field points to a valid `winapp.exe` file.
3. If using the ZIP installation method, ensure the full absolute path is entered (e.g., `C:\Tools\winappcli\winapp.exe`).
4. Save the settings and retry the operation.

---

### Q2: Installing a menu package fails with an untrusted certificate error

**Cause:** The signing certificate has not been installed into the system's trusted certificate store.

**Resolution:**
1. Open the **Certificate** page.
2. On the **"Certificate info"** tab, click **"Install As Trusted Cert"** or **"Install locally"**. Administrator privileges are required.
3. Confirm the status reads `Installed(Local Machine > Trusted People): Yes`, then retry the package installation.

---

### Q3: The package list is empty after clicking "Query"

**Cause:** The **Menu package prefix** setting is either not configured or does not match the prefix used in the installed package names.

**Resolution:**
1. Open **Settings** and verify that **Menu package prefix** is set to the correct value (e.g., `CMC.`).
2. Return to the **Menus** page, enter the prefix in the query input field (e.g., `CMC.`), and click **"Query"**.

---

### Q4: Template import fails with `AppxManifest not found`

**Cause:** The selected file is not a valid `CMC_ANY` template package, or the `.msix` file is corrupted or incomplete.

**Resolution:**
1. Confirm that the downloaded archive contains `CMC_ANY` in its file name.
2. Re-extract the archive and verify the `.msix` file is intact.
3. Retry the import on the **Template** page.

---

### Q5: A newly installed or upgraded menu package does not appear in the context menu

**Cause:** Windows Shell may cache the previous context menu state and require a restart to reflect the changes.

**Resolution:**
1. Right-click on a file or an empty area on the desktop and select **Show more options** (or press `Shift + F10`) to open the legacy context menu. Your custom entries should appear there.
2. If entries are still missing, restart Windows Explorer: open Task Manager → locate **Windows Explorer** → right-click → **Restart**.

---

*Wiki: https://github.com/ikas-mc/ContextMenuBuilder/wiki/Help*
