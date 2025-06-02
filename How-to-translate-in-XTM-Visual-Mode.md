# Table of Contents
1. [Introduction](#Introduction)
2. [Supported formats](#Supported-formats)
3. [Instructions](#Instructions)
4. [Match-based text highlighting](#Match-based-text-highlighting)
5. [Visual mode preview](#Visual-mode-preview)
6. [Good to know!](#Good-to-know!)

# Introduction
The purpose of XTM Visual mode is to generate and display a preview of the source and target file so that the Linguist can click on the text in the preview and enter a translation in the relevant target segment. The target preview is immediately updated with the translation. This enables the Linguist to see the full context of the translation as they are working on it.
![Untitled50](https://github.com/user-attachments/assets/e7cdbd0e-6e32-4af4-b7fd-12321d849530)

## Supported formats
XTM Visual mode in XTM Workbench supports the following formats:

| **InDesign** (_IDML_ is recommended) |
| --- |
| **HTML** |
| **MS Office Word** (only _DOCSX_ and PowerPoint (_PPT_)) |
| **PDF** (only editable _PDF_ files are supported) |
| **XML** |
| **PowerPoint** (_PPTX_). It works for files up to 50 MB |

| **IMPORTANT!** |
| --- |
| InDesign is a paid feature and requires a special connector with XTM Cloud. Contact the XTM Customer Success team for more information by writing to the following email address: sales@xtm.cloud. |

Furthermore, to enable XML files to be viewed in XTM Visual mode, the relevant XSLT style sheets must be added to the system configuration before a project containing XML files is created. To do so, create a suitable issue request for the XTM International Support team and request for assistance.

# Instructions

1. When you open XTM Workbench for a particular file (see [How to open a file for translation in XTM Workbench, in a created project](https://github.com/SajzikRozmiarkowski/Technical-Documentation/wiki/How-to-open-a-file-for-translation-in-XTM-Workbench,-in-a-created-project) for more information), you will notice an additional option in a popup window: **Open in XTM Visual mode**. Select this option and proceed…
![Untitled51](https://github.com/user-attachments/assets/dee6f1fb-f302-473a-9f6a-7e26f6948b6c)

You can also switch over to XTM Visual mode directly from Workbench by selecting **In-context preview → Open Visual mode** in XTM Workbench.
![Untitled52](https://github.com/user-attachments/assets/3d0ff7af-6b69-46a9-b9be-5ad6531381f4)

2. Click some text in the visual view to display the corresponding segment in XTM Workbench, then enter your translation there, and confirm the segment. The editable text is highlighted in **yellow**.
![Untitled53](https://github.com/user-attachments/assets/3cac9aa9-4828-4f31-bbd6-5fa25accff12)

## Match-based text highlighting
Apart from the currently active text being displayed in **yellow** (as shown above), the text in which either an **ICE match** or **MT (machine translation)** match has been inserted is highlighted in **light green** and **purple** in the target language.
![Untitled54](https://github.com/user-attachments/assets/a3e1b641-069f-413a-858d-fc5638f02abf)

You can disable highlighting entirely by selecting **Hide decoration** in the **XTM Visual mode** settings:
![Untitled55](https://github.com/user-attachments/assets/b346c734-8557-4867-8d73-6365f2037676)

As shown above, you can also disable visual mode by selecting **Disable** from the dropdown.

## Visual mode preview
You can also open preview mode in a separate tab by selecting **Open XTM Visual mode preview in secondary window** from the "three dots" icon menu located on the top right corner of the page:
![Untitled56](https://github.com/user-attachments/assets/6cd0f90d-8333-4430-bcb7-650a898bb440)

# Good to know!
Using the **Preview files** section in **Project editor → General info**, you can enable Visual Mode for the vast majority of extensions supported in XTM Cloud, if you use a matching HTML file for this purpose.
![Untitled57](https://github.com/user-attachments/assets/b9e0694f-4bdc-478d-a5a9-a1aa4903a948)


