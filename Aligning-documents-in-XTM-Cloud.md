# Table of Contents
1. [Introduction](#Introduction)
2. [Learn how to align documents in XTM Cloud](#Learn-how-to-align-documents-in-XTM-Cloud)
3. [Aligning process](#Aligning-process)
4. [Instructions](#Instructions)
5. [Prerequisites](#Prerequisites)
6. [Steps](#Steps)
7. [Result](#Result)
8. [Additional information](#Additional-information)

# Introduction

**Aligning** involves pairing source file segments (untranslated) with target file segments (the source file translations). During the aligning process, the output XLSX file, containing segments pairs, is created. After small modifications (deleting the appropriate columns and rows in the file), the output file can be used as translation memory and be imported into XTM Cloud.

## Learn how to align documents in XTM Cloud

In this article, you will learn how to quickly and easily **create bitexts** (parallel texts) from your previously translated documents, in XTM Cloud. The bitext contains a source document and its translation aligned at the segment level. The bitext can then be uploaded as translation memory into XTM Cloud for use in future projects. 

### Aligning process

1. The process is started by uploading the source files and choosing the following options:
![align1](https://github.com/user-attachments/assets/14a7d8c9-203f-47f9-a3c9-ad012056c697)
2. After the process is started, the analysis of the input files is performed to create XLF files in the back-end that are used for alignment.
3. Once the alignment has been performed, the output files are created which are downloadable in the XTM Cloud UI:
![align2](https://github.com/user-attachments/assets/4f4420f1-029c-41c7-9baa-9f20c967f21c)

# Instructions

## Prerequisites

There are a couple of prerequisites you have to meet before you will be able to align documents in XTM Cloud:

1. First of all, as a user, you need to have the **Project Manager** role with the **Align** right enabled in the user's settings.
2. Secondly, Not all language combinations that can be selected from the Source language and Target language dropdowns will work in this case. See a complete list of languages which are supported by the Align feature: [Supported  ALIGN list.txt](https://github.com/user-attachments/files/20383380/Supported.ALIGN.list.txt). If needed, the languages within each combination can be inverted.
4. Thirdly, the files which are to be aligned should be of the same format (e.g. if this is a DOCX file, both files should be DOCX, etc.). 
3. Lastly, XTM Align is not available on freelance XTM Cloud and group accounts. You need align access rights to use these features!

## Steps
1. Log into **XTM Cloud**.
2. Go to **TM → Align**.
![align3](https://github.com/user-attachments/assets/effb9122-2e82-49bd-8662-ebe197a1399d)
3. Enter a Reference name, select **Source** and **Target** **languages**, select** Source** and **Target files**, select **Customer** and then select additional options if needed. For instance, select **Filter template** if you want your aligned content to go through certain file-processing rules (e.g. conversion of variables into inline tags, etc.). Finally, click **Align**.
![align4](https://github.com/user-attachments/assets/5f4a7b9c-493e-4f68-94b3-03b7397f50e5)
4. The requested alignment is displayed in the **Alignment history**. Wait until the **Status** changes from _In progress_ to _Done_.
![align5](https://github.com/user-attachments/assets/241ec725-112e-4377-a1fa-58769471e594)
5. When the status has changed to _Done_, click **Download**.
![align6](https://github.com/user-attachments/assets/c30f86fa-a881-4e97-b175-d825fa404f26)

## Result

That is it! You have successfully aligned documents in XTM Cloud, Once you download the file, you should obtain a ZIP file that always contains two Excel files:
* **Aligned.xlsx** contains all aligned segments;
* **Aligned.90+.xlsx** file only contains the segments with a match probability value that is higher than 90%.

See a sample file:
[Align project-2025-05-22.zip](https://github.com/user-attachments/files/20384018/Align.project-2025-05-22.zip)


# Additional information

Keep in mind that the alignment process might take some time when the glossaries are generated for the first time. It depends on the size of the documents. If no bilingual dictionaries exist in XTM Cloud, the process is slower.