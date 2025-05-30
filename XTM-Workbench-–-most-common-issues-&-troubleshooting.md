# Table of Contents
1. [Introduction](#Introduction)
2. [Issue description & Solution](#Issue-description-&-Solution)
3. [After you open XTM Workbench for the affected project, you see the "INITIALIZATION_ERROR" message](#After-you-open-XTM-Workbench-for-the-affected-project,-you-see-the-"INITIALIZATION_ERROR"-message)
4. [Grey screen upon entering XTM Workbench](#Grey-screen-upon-entering-XTM-Workbench)
5. [XTM Workbench failed to open because it has already been opened in another tab](#XTM-Workbench-failed-to-open-because-it-has-already-been-opened-in-another-tab)
6. [XTM Workbench cannot be opened for subcontracted projects](#XTM-Workbench-cannot-be-opened-for-subcontracted-projects)
7. [Specific TM match is inserted automatically into the target segment](#Specific-TM-match-is-inserted-automatically-into-the-target-segment)
8. [The message New window cannot be opened due to browser settings pop-ups and redirects are not allowed. Please change the relevant browser settings and then refresh Workbench. displays when trying to open an XTM Workbench session in a separate tab/window in a browser](#The-message-New-window-cannot-be-opened-due-to-browser-settings-pop-ups-and-redirects-are-not-allowed.-Please-change-the-relevant-browser-settings-and-then-refresh-Workbench.-displays-when-trying-to-open-an-XTM-Workbench-session-in-a-separate-tab/window-in-a-browser)

# Introduction
XTM Workbench segments the source document into sentences and phrases. Below are the most common problems clients report in tickets concerning the XTM Workbench application.

# Issue description & Solution
## Session has expired when a user is working in XTM Workbench
An error like this might be caused by many different factors such as plugins, user mistakes, long periods of user inactivity (30 minutes), etc. However, there is **one frequent mistake** that clients make, that leads to the shutting down of an XTM Workbench session. This is the following:
* <ins>logging out from the XTM Cloud platform while working in XTM Workbench<ins>.

A few minutes after the user logs out, the session ends. This is a safety mechanism that prevents any unintended person from editing translation with just a particular Workbench session URL.

**Solution:** Bearing this in mind, ensure that you are not logging out from the XTM Cloud application at all.

If the above is not the case, we suggest that you check if you are using the latest version of your web browser and whether you have disabled any unnecessary plugins or add-ons. If the plugin in your browser affects cookies, it might also affect the session expiring. This issue can also occur when another user is logging into the same web browser at the time.

<ins>Basic steps you can take to identify the potential cause of this issue<ins>:
* Clear your browser's cache,
* Try a different browser,
* Try accessing XTM Cloud in a private window (“Incognito”),
* Run your browser without plugins or extensions,
* Check if your internet connection is stable,
* Check your proxy and firewall settings,
* Work in single browser mode.

<ins>If all these measures fail to improve the situation, send the XTM International Support team all the required information listed below<ins>:
* Exact date and time range when the issue occurred,
* XTM Workbench instance ID,
* Name of the project and of the file you were working on when the issue,
* Name of the user who is experiencing this problem.

| In XTM Workbench, you can work on more than one file/document at the same time. When the user has logged out from the PM GUI (from the current user account), the session opened in a separate tab should expire soon (after approximately 3-7 minutes). |
| --- |

## After you open XTM Workbench for the affected project, you see the "INITIALIZATION_ERROR" message
![Untitled31](https://github.com/user-attachments/assets/f2861438-8b0e-4b11-b24e-f6f6982d090e)
You will also encounter a problem with target file generation in **Project editor → Files**. The error will be labeled “Empty document manager“:

![Untitled32](https://github.com/user-attachments/assets/484dfdc4-7751-41aa-8820-6f73bf5bbf8b)

This issue stems from "deserialization" of file headers in the XTM Cloud back-end.

**Solution:** There are two solutions to this problem:
1. Reanalysis of the entire project;
2. Manual repair of the issue by the XTM International Support team.

If you cannot perform the reanalysis, use the second solution. In this case, raise a support ticket and provide details. In it, to save time, send the XTM Workbench ID from the moment the problem occurred. The XTM International Support team will take it from there.

| Once we inform you that the problem has been resolved, close the XTM Workbench tab, open the file up once again from the Project Editor → Workflow and check if it opens correctly. You can also generate a target file for the affected file. | 
| --- |

## Grey screen upon entering XTM Workbench
![Untitled33](https://github.com/user-attachments/assets/cb74b13e-550e-4357-878d-8509df838dc8)
**Solution:** The issue is most likely related to WebSockets.

## XTM Workbench failed to open because it has already been opened in another tab
![Untitled34](https://github.com/user-attachments/assets/77cfd1dd-774e-4c9c-841a-fb5020feb0ce)

The message:

`This document is already open in another window/tab. Continue your work in the opened window/tab or close it and reopen the document.`

informs you that you must already have an active XTM Workbench session containing this file open elsewhere in your browser. This is a security measure that prevents anyone from modifying the same part of a file from different places at the same time.

**Solution:** Ensure that you have only one XTM Workbench tab open at a time by closing the rest. If you still experience the issue, perform the basic troubleshooting steps specified in the first issue above. 

## XTM Workbench cannot be opened for subcontracted projects
![Untitled35](https://github.com/user-attachments/assets/ae48198b-9c45-403b-9e0d-019939616035)

In the vast majority of cases, the message above pops up when a Linguist opens XTM Workbench for projects which are subcontracted.

**Solution:** The issue is caused by the fact that there is an ongoing update/upgrade on the contractor server which blocks all the connections to it. Once the operation has finished, you should be able to access XTM Workbench without any issues. Stay in touch with your XTM Cloud project managers, to receive updates on process.

Alternatively, the connection between the servers has failed and both the Contractor and you would need to reestablish it by verifying the connection details in **Users → LSPs →** (select an LSP) **→ LSP editor → Connection → Connection information from the LSP**.

![Untitled36](https://github.com/user-attachments/assets/755cbd00-2eb1-4516-be4c-22de93dfcc56)

If the two above cases have been checked but you are still not able to access XTM Workbench for those projects, create a suitable ticket for the XTM International Support team and provide all the details.

## Specific TM match is inserted automatically into the target segment

When opening XTM Workbench, you might often find your target segments already populated with TM matches, or a TM match is inserted into a specific segment once you go to it.

**Solution:** As a matter of fact, there are two possible causes for such behavior.

1. When you open XTM Workbench and see that target segments are pre-populated with such TM match types as _ICE Match, Leveraged Match, Fuzzy Match_, or _Fuzzy Repeat_, it means that some of them have been enabled to populate the target automatically, in the global settings of your XTM instance [**Configuration → Settings → Translation → TM →** (ICE matches | Leveraged matches | Fuzzy matches | Fuzzy repeats) → **Populate target with match**]. Therefore, <ins>consult the settings with your XTM administrators<ins>.
![Untitled37](https://github.com/user-attachments/assets/11b498cd-f54f-4bec-8c34-d3d64f3ac3c7)
2. If you are switching between segments in XTM Workbench in the Edit mode and see that a TM match is inserted as you go, this behavior is caused by XTM Workbench shortcuts, specifically the one mapped to the Enter key. In XTM Workbench, go to **Settings → Shortcuts → Matches**:

* _Confirm, go to the next incomplete segment selecting best match_,
* _Confirm, go to next segment selecting best match if segment incomplete_.

![Untitled38](https://github.com/user-attachments/assets/7ca668b8-45d1-4124-b555-f74a7334ab09)
As has been shown in the screenshot above, by pressing <ins>enter<ins> **XTM will complete the segment, go to the next segment and select the best TM match**. If you would like to avoid this behavior, it would be best to re-map the enter key to a different shortcut, that has not yet been used in your mapping.

| The XTM Workbench shortcuts are set per user. |
| --- |

## The message: _New window cannot be opened due to browser settings pop-ups and redirects are not allowed. Please change the relevant browser settings and then refresh Workbench._ displays when trying to open an XTM Workbench session in a separate tab/window in a browser.
Sometimes you might want to open up an XTM Workbench session in a separate window/tab but you see the following message in the editor:
![Untitled39](https://github.com/user-attachments/assets/c12f7337-77ef-47fc-ac03-9e0ee3468347)

As the message suggests, the issue is related to the setup of **pop-ups** and **redirects** in your browser. You cannot open XTM Workbench in a new tab/window since your browser does not allow sending pop-ups and using redirects.

**Solution:** To resolve the problem, depending on the browser you are using, you need to find relevant browser-specific instructions for how to change proper settings – specifically, unblock pop-ups.

For example, here are the instructions with regard to Google Chrome: [Block or allow pop-ups in Chrome](https://support.google.com/chrome/answer/95472?hl=en&co=GENIE.Platform%3DDesktop#zippy=%2Callow-pop-ups-and-redirects-from-a-site).

## Unsupported browser impacts XTM Workbench

You might sometimes experience that issue that relates to XTM Workbench kicking your linguists out after translating every single segment where the application becomes unresponsive after a particular segment is confirmed, and the only solution is to close the file and open it again.

**Solution:** The problem stems from unsupported internet browsers. 

To ensure all the features of XTM Workbench are working correctly, XTM Cloud version 13.10 requires the latest version of modern internet browsers. Unfortunately, older operating systems such as Windows 8 do not support the installation of these newer browser versions, which may result in compatibility issues.

Unfortunately, it is not technically feasible for us to support outdated browser versions without compromising the platform's performance, security, and the ability to deliver future improvements.

To continue using XTM Workbench without disruption, we recommend upgrading your operating system to a version that supports the latest browsers.