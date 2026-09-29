# Getting Started

## Introduction

As the ABAP environment is used by many people, we've defined a naming pattern for each artefact you are going to create to make sure it doesn't conflict with other ones. 
  
For this, you'll find the placeholder **`###`** used in object names that must be replaced with the group ID of your choice during the exercises.

> [!NOTE]  
> **About Login Details**:    
> Participants of SAP-led events (e.g. **ABAP Developer Day** or **SAP CodeJam**) will receive logon details - i.e. system information and user credentials - to a dedicated ABAP system from the SAP team via handout prior to the event.
> Please inform the workshop instructor if you haven't received your login details.


## Install Eclipse and ADT

> Skip this section if Eclipse with ADT is already installed on your machine.

### Install Eclipse

<details>
  <summary>Click to expand!</summary>

1. Go to [https://www.eclipse.org/downloads/packages/](https://www.eclipse.org/downloads/packages/).

2. Download the **Eclipse IDE for Java Developers** package for your operating system (Windows or macOS).

3. Extract the downloaded archive and open the extracted folder.

4. Launch **`eclipse.exe`** (Windows) or **`Eclipse.app`** (macOS).

5. Set your workspace path when prompted and click **Launch**.

6. Close the Welcome tab once Eclipse opens.

   > ℹ️ Java is bundled with Eclipse — no separate Java installation is needed.  
   > ℹ️ Windows users may need the [Microsoft Visual C++ v14 Redistributable x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) if not already installed.

</details>

### Install the ADT Plugin

<details>
  <summary>Click to expand!</summary>

1. In Eclipse, go to **Help → Install New Software**.

2. In the **"Work with"** field, enter:
   ```
   https://tools.hana.ondemand.com/latest
   ```
   and press **Enter**.

3. Select **ABAP Development Tools** from the list and click **Next**.

4. Review the items to be installed and click **Next** again.

5. Accept the license agreement and click **Finish**.

6. Trust all certificates when prompted.

7. **Restart Eclipse** when prompted.

8. After restart, switch to the ABAP perspective:  
   **Window → Perspective → Open Perspective → Other → ABAP → Open**

   > ℹ️ For more details see the official tutorial: [Install ADT](https://developers.sap.com/tutorials/abap-install-adt.html)

</details>

## Create an _ABAP Cloud Project_ in ADT Eclipse

> Create an _**ABAP Cloud Project**_ in your ADT installation to connect it to the *SAP BTP ABAP Environment* system.
   
1. Open the **ABAP** perspective if not yet done.

2. Now create the _**ABAP Cloud Project**_ by going to **File → New → ABAP Cloud Project** and following the wizard:
   - Select **SAP BTP ABAP Environment** or **SAP S/4HANA Cloud, public edition**
   - Enter the service instance URL provided by the SAP event team
   - Log on with the user credentials provided to you

### Helpful Information

> This section contains some helpful information for the exercises: _Find/Replace_ functionality, modern ABAP syntax, and useful ADT shortcuts.

<details>
  <summary>Click to expand!</summary>
 
### Find/Replace

In the course of these exercises you will frequently see the task to "_replace the placeholder **`###`** with your group ID_". 

For this it's recommended to make use of the **Find/Replace** feature of the Eclipse Editor. It can be opened either via the menu (**_Edit -> Find/Replace..._**) or via **Ctrl+F**.

Choosing **Replace All** allows you to replace all ocurrences of **`###`** with your group ID.

> **Find more information in the ABAP Keyword Documentation**: [ABAP - Programming Language](https://help.sap.com/doc/abapdocu_cp_index_htm/CLOUD/en-US/index.htm?file=abenabap_reference.htm) 
 
### Useful ADT Shortcuts

Here are some useful ADT keyboard shortcuts for the ABAP development in Eclipse.

| Shortcut | Action |
|---|---|
| **Ctrl+Shift+A** | Open ABAP Development Object |
| **Ctrl+F** | Find/Replace |
| **Ctrl+1** | Quick Fix |
| **Ctrl+Shift+L** | Show Key Assist (full shortcut list) |
| **F3** | Navigate to definition |
| **Alt+Shift+A** | Block selection mode |

More useful ADT shortcuts can be found on the SAP Help Portal: [Keyboard Shortcuts for ABAP Development](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/keyboard-shortcuts-for-abap-development).

> **Info**: You can display the full list of available shortcuts in the **Show Key Assist** in ADT by pressing **Ctrl+Shift+L**.
 
</details>


## Connect Visual Studio Code to Your ABAP System

> In this section you will install Visual Studio Code, add the ADT extension, and connect it to your ABAP system.
>
> ⚠ **Please note:** ⚠  
> If you are using Eclipse ADT (see section above), you can skip this section.

### Install Visual Studio Code

1. Open a browser and go to [https://code.visualstudio.com/](https://code.visualstudio.com/).

2. Download the installer for your operating system (Windows, macOS, or Linux).

3. Run the installer and follow the on-screen instructions.

4. Launch **Visual Studio Code** once installation is complete.

   > ℹ️ Ensure you are running a recent stable version. Go to **Help > About** to check your version.

### Install the ADT for Visual Studio Code Extension

1. Open **Visual Studio Code**.

2. Open the **Extensions** view by pressing **`Ctrl+Shift+X`** (macOS: **`Cmd+Shift+X`**), or clicking the Extensions icon in the Activity Bar.

3. In the search bar, type:
   ```
   ABAP Development Tools
   ```

4. Locate the **"ABAP Development Tools"** extension published by **SAP** and click **Install**.

5. Verify the installation by opening the **Command Palette** (**`Ctrl+Shift+P`**) and typing `ABAP`. You should see commands such as `ABAP: New Destination...` and `ABAP: Open Object...`.

### Connect Visual Studio Code to Your ABAP System

> Choose the connection type that matches your system:
> - **HTTP** — SAP BTP ABAP Environment or SAP S/4HANA Cloud, public edition
> - **RFC** — SAP S/4HANA on-premise or SAP S/4HANA Cloud, private edition (requires SAP Logon configured on your machine)

#### HTTP destination (Cloud systems)

1. Open the **Command Palette** (**`Ctrl+Shift+P`**).

2. Type `ABAP: New Destination` and select **"ABAP: New Destination..."**.

3. Select **HTTP** as the connection type.

4. Enter the **system URL** of your ABAP Cloud system (provided by the SAP event team).

5. Enter a short **ID** for this destination (e.g., `BTP_DEV`) and press **Enter**.

---

#### Add the destination to your workspace

1. Open the **Command Palette** (**`Ctrl+Shift+P`**).

2. Type `ABAP: Add Destination as Folder` and select **"ABAP: Add Destination as Folder to the Workspace..."**.

3. Select your newly created destination.

4. For **HTTP** systems: a browser window opens — log in with your ABAP system credentials.  
   For **RFC** systems: the connection is established using your SAP Logon credentials.

5. Your system connection appears as a **folder** in the Visual Studio Code Explorer view.

### Useful VS Code Shortcuts for ABAP Development

| Action | Windows/Linux | macOS |
|--------|---------------|-------|
| Command Palette | **`Ctrl+Shift+P`** | **`Cmd+Shift+P`** |
| Open ABAP Object | **`Ctrl+Shift+A`** | **`Cmd+Shift+A`** |
| Activate object | **`Ctrl+F3`** | **`Cmd+F3`** |
| Find/Replace | **`Ctrl+H`** | **`Cmd+H`** |
| Extensions view | **`Ctrl+Shift+X`** | **`Cmd+Shift+X`** |

> ℹ️ Use **Find/Replace** (**`Ctrl+H`**) to replace all occurrences of `###` with your group ID at once in any file.


## Summary 

Now that you have set up your development environment (Eclipse ADT or VS Code) and know your group ID, you are ready to start with the exercises.
