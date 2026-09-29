# Getting Started

## Introduction

The screenshots in this document have been taken using group ID **`000`** and system **`D22`**. We **do not recommend** using group ID **`000`**. 

Please note that ADT dialogs and views, as well as Fiori UIs, may change in future releases.

You've either already received user credentials from the SAP event team (see the note _About Login Details_ below), **or** you've created an account on the SAP BTP ABAP environment Trial.

Now, let's get started!

> [!NOTE]  
> **About Login Details**:    
> Participants of SAP-led events (e.g. **ABAP Developer Day** or **SAP CodeJam**) will receive logon details - i.e. system information and user credentials - to a dedicated ABAP system from the SAP team via e-mail prior to the event or during the respective event.
> Please inform the workshop instructor if you haven't received your login details.


- [Group ID](#group-id)
- [Create an _ABAP Cloud Project_ or an _ABAP Project_ in ADT](#create-an-abap-cloud-project-or-an-abap-project-in-adt)
- [Helpful Information](#helpful-information)
  - Find/Replace
  - Modern ABAP Syntax
  - Useful ADT Shortcuts
- [Summary](#summary)


## Group ID

> In this exercise you will define a group ID that you will need in the course of this workshop to uniquely identify your repository artefacts 
> and separate them from those of other users conducting the same workshop on this system.
>
> The group ID will be used to replace all occurences of the placeholder **`###`** in the different exercises of this workshop.
> 
> ⚠ **Please note:** ⚠    
> If you've been assigned a group ID by the SAP team, then please skip this section and go directly ahead with the next one to create an _ABAP Cloud Project_ or an _ABAP Project_ in ADT.  

<details>
  <summary>Click to expand!</summary>
   
As the ABAP environment is used by many people, we've defined a naming pattern for each artefact you are going to create to make sure it doesn't conflict with other ones. 
  
For this, you'll find the placeholder **`###`** used in object names that must be replaced with the group ID of your choice during the exercises. 
  
The group ID can contain **a maximum of 3 characters (numbers and/or letters)** - e.g. `123`, `XY1`, or `ABC`. 

You can check for **already used group IDs** by choosing **Open ABAP Development Object** or pressing **Ctrl+Shift+A**, and searching for e.g. **`zcodejam_*###`**, where **`###`** is your chosen suffix. All artefacts fitting that pattern will be listed.  

We **do not recommend** using group ID **`000`**. Try to add e.g. your initials, followed by a number to verify nobody else is already using this group ID. 

_**No results**_ means this group ID seems to be available. You can note it as your group ID somewhere and use it in the next exercises.

Once you've found an available group ID, choose **Cancel**.

</details>   

## Create an _ABAP Cloud Project_ or an _ABAP Project_ in ADT

> In this step, you will create a connection to the ABAP system in your ADT installation. To do this, you need to create an _**ABAP Project**_ or an _**ABAP Cloud Project**_.
>
> If you're working on an SAP S/4HANA, on-prem or private cloud edition, you must create an _**ABAP Project**_ in ADT. Otherwise, create an _**ABAP Cloud Project**_ if you're working on an *SAP BTP ABAP Environment system* or an *SAP S/4HANA Cloud, public edition, system*.
>
> ⚠ **Please note:** ⚠    
> If you've already created an *ABAP Cloud Project* or an *ABAP Project* in the ABAP Development Tools for Eclipse (ADT), then skip this section.  

### Create an _ABAP Cloud Project_ in ADT

> Create an _**ABAP Cloud Project**_ in your ADT installation to connect it to the *SAP BTP ABAP Environment* or *SAP S/4HANA Cloud (public edition)* system.
>
> ⚠️ Skip this step if you're working on _SAP S/4HANA system, on-prem or private cloud edition_, including CAL instances. 

<details>
  <summary>Click to expand!</summary>
   
1. Open the **ABAP** perspective if not yet done.

2. Now create the _**ABAP Cloud Project**_ by going to **File → New → ABAP Cloud Project** and following the wizard:
   - Select **SAP BTP ABAP Environment** or **SAP S/4HANA Cloud, public edition**
   - Enter the service instance URL provided by the SAP event team
   - Log on with the user credentials provided to you

</details>

### Create an _ABAP Project_ in ADT

> Create an _**ABAP Project**_ in your ADT installation to connect it to the *SAP S/4HANA system, on-prem or private cloud edition* system, including CAL Instances.
>
> ⚠️ Skip this step if you're working on _SAP BTP ABAP Environment_ or _SAP S/4HANA Cloud, public edition_.

<details>
  <summary>Click to expand!</summary>
   
1. Open the **ABAP** perspective if not yet done.

2. Now create the _**ABAP Project**_ by going to **File → New → ABAP Project** and following the wizard.
  
   Enter the system information (SID, System IP, and Instance number) provided to you by the SAP event team.

</details>

## Helpful Information

> This section contains some helpful information for the exercises: _Find/Replace_ functionality, modern ABAP syntax, and useful ADT shortcuts.

<details>
  <summary>Click to expand!</summary>
 
### Find/Replace

In the course of these exercises you will frequently see the task to "_replace the placeholder **`###`** with your group ID_". 

For this it's recommended to make use of the **Find/Replace** feature of the Eclipse Editor. It can be opened either via the menu (**_Edit -> Find/Replace..._**) or via **Ctrl+F**.

Choosing **Replace All** allows you to replace all ocurrences of **`###`** with your group ID.

  
### Modern ABAP Syntax

The modern, declarative, and expression-oriented ABAP language syntax will be used in the different exercises. It allows developers to write more simple and concise source code using new language features like inline declarations, constructor expressions.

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


## Summary 

Now that you have set up your Eclipse ADT connection and know your group ID, you are ready to start with the exercises.
