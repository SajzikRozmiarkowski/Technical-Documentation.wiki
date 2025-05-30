# Table of Contents
1. [Introduction - Paragraph vs. sentence](#Introduction---Paragraph-vs.-sentence)
2. [How to merge/unmerge segments?](#How-to-merge/unmerge-segments?)
3. [Repetitions](#Repetitions)

# Introduction - Paragraph vs. sentence
1. It is only possible to merge or split segments between sentences that are in the same paragraph in a source file. In XTM Workbench, such segments are separated by the **intermittent line**:
![Untitled20](https://github.com/user-attachments/assets/e4e7830c-bbdd-4feb-8ae9-37f038056450)
2. The **solid line** indicates a boundary between two paragraphs Neighboring segments in different paragraphs cannot be merged.
![Untitled21](https://github.com/user-attachments/assets/3a4f60de-a503-412b-86dd-02dd53a877c0)

| **IMPORTANT!** |
| --- |
| You also cannot merge segments in the **Review** step. |

# How to merge/unmerge segments?
## Merging
Right-click on the second segment you want to merge, go to Segment options and click Merge with preceding segments.
![Untitled22](https://github.com/user-attachments/assets/c333d2c7-4c8a-4488-b18b-ad2a00233536)
In place of the second segment, you will see a message that it has been merged with the preceding segment.
![Untitled23](https://github.com/user-attachments/assets/acac59ee-3687-414b-bb33-28bec140cc89)

## Unmerging
Only segments that have previously been merged in XTM Workbench can be unmerged. Right-click on the second segment you want to unmerge, go to **Segment options** and click **Unmerge with preceding segments**.
![Untitled24](https://github.com/user-attachments/assets/96ea9cd9-dd3d-4249-a283-78582a8b2bf5)
| **IMPORTANT!** |
| --- |
| Keep in mind that once you have reanalyzed the project, the previously merged segments will be unmerged again. |

# TM matches in merged segments vs. Metrics
In Metrics, merged segments are still stored as two separate “counts". The tendency is that, when segments that have some TM matches, such as ICE or Leveraged matches, are merged, those TM matches become Fuzzy matches in the process. **However, a new TM match is not reflected in the Metrics since the original TM match in the preceding segment always takes priority**. In other words, the existence of new matches that result from merging segments do not affect the current project Metrics at all.

<ins>Consider the following scenario:<ins>
1. We have a project that contains one ICE match in the first segment.
![Untitled25](https://github.com/user-attachments/assets/c1ed891d-481e-485d-83cc-5618c2fd7566)
2. Now we decide to merge first two segments. The existing match is transformed into a Fuzzy Match. However, there is still an ICE match in Metrics.
![Untitled26](https://github.com/user-attachments/assets/6f0f1628-b5d4-4bad-b06f-5e23332272db)
3. If we now unmerge those segments, the TM match will revert to the original one.
![Untitled27](https://github.com/user-attachments/assets/9eee6241-8973-43ec-a3c2-740898b7f93e)

| **IMPORTANT!** |
| --- |
| After you select the **Show character counter** option in XTM Workbench settings (**Settings → General → XTM Workbench window → Show character counter**), you might see what you could consider an "incorrect" character count in the bottom panel:
![Untitled28](https://github.com/user-attachments/assets/4e0dbd1a-7bf9-4175-9ca9-bdd534381c95)
The actual value might be misleading. The number that is displayed at the bottom once a particular segment is active does not represent the total character count for the segment itself but shows the total length of the segments that can be merged with one another (note that there is an intermittent line between segments of this kind). In other words, the character count number is the total character count for the paragraph that a particular segment is part of. This is expected behavior.|

| The value on the left indicates the number of characters in the source paragraph and the value on the right indicates the number of characters in the target. |
| --- |

# Repetitions
One of the restrictions imposed by this functionality is that it is not possible merge repeated segments.
![Untitled29](https://github.com/user-attachments/assets/199a04fb-7e5a-4fa7-aff2-1559543d7a73)