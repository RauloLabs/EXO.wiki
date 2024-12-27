<p>==========================================================<br><strong>Disclaimer:</strong><br>The content presented in this wiki is derived from Microsoft's public documentation and is intended solely for the purpose of assisting others in understanding complex scenarios. While we strive to ensure the accuracy and relevance of the information, there are no guarantees or warranties regarding its completeness or applicability to specific situations. The information is provided "as is" and is meant to serve as a helpful resource, not as a definitive guide. Users are encouraged to consult official Microsoft documentation and other authoritative sources for comprehensive guidance.<br>==========================================================</p>

# Exchange mailbox quota Full :(
There are many configuration related with this topic and we'll covered this on this document.
Out of the box, the mailbox quota is 100Gbs for E5 uses, all limits are documented in this link:
https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#mailbox-folder-limits-1

And there is an easy way to check this:
```PowerShell
Get-MailboxStatistics mbx1 | fl TotalItemSize,TotalDeletedItemSize #For achive -Achive
```
![image](https://github.com/user-attachments/assets/82bd3e2e-7409-42ae-8197-9c87767d76be)

And to see the content:
```PowerShell
Get-MailboxStatistics mbx1 | fl TotalItemSize,TotalDeletedItemSize #For achive -Achive
```
![image](https://github.com/user-attachments/assets/4d31fdc6-1ff4-4605-a0ad-a99b2579e913)

## 1.TotalDeletedItemSize and TotalItemSize???
![image](https://github.com/user-attachments/assets/d81f541d-d04f-4e43-bc5c-fab85555c0f6)

**TotalItemSize and ItemCount** :These values indicate the size and number of items currently in the mailbox. The value of TotalItemSize is the size of the mailbox. This value is compared to the mailbox quotas that are configured on the mailbox.

**TotalDeletedItemSize and DeletedItemCount** :These values don't indicated the size and number of items in the Deleted Items folder. Instead, they indicate the size and number of items in the hidden Recoverable Items folder in the mailbox. The Recoverable Items folder is also known as the dumpster. Items enter the Recoverable Items folder in one of the following ways:

Deleting items from the Deleting Items folder.
Using **_Shift+Delete_** to permanently delete mailbox items.
	 
The size of the Recoverable Items folder isn't counted in the size of the mailbox. The Recoverable Items folder has its own separate and unconfigurable quotas that are set by the mailbox plan that's assigned to the mailbox. These quotas are the RecoverableItemsQuota and the RecoverableItemsWarningQuota.

**Note:**
<p>Items in the Recoverable Items folder are retained for 14 days by default and then purged by Microsoft Exchange. In Microsoft Office 365 for enterprises, <mark>when a mailbox is put on litigation hold, the Recoverable Items folder isn't purged and items in this folder are retained indefinitely.</mark></p>

![image](https://github.com/user-attachments/assets/eb10e561-eb5d-4fc1-a40a-b47463f888d2)

Add and important information that not mentioned before:
<p><mark>The mailbox size that the user sees isn't the actual size because it doesn't include the Recoverable Items folder</mark>. This folder isn't visible to users.</p>

https://docs.microsoft.com/en-us/office365/troubleshoot/archive-mailboxes/mailbox-full-warning-though-not-reached-quota 

<p>Recoverable Items folder in Exchange Online<br>
<a href="https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder">https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder</a>
</p>

![image](https://github.com/user-attachments/assets/d1d07722-0d02-4604-857f-5c8cac25dba0)

## 2.Archive Mailbox and auto expand archive + Hold ??? MMM to many things ;)

In base of this parameters (add remove enable or disabled), the quota will be change in a different ways.
	
Let's first address Hold, and first the meaning:
	
Here's a brief summary of the difference between Legal Hold and Litigation Hold in Exchange Online:
	
**Litigation Hold:**
Preserves all mailbox items unconditionally.
Can be set for a specific duration or indefinitely.
Applies to the entire mailbox without granular control.
**In-Place Hold:**
Preserves items based on query parameters.
Allows for multiple holds with different criteria.
Can be set for a specific duration or indefinitely.
	
In essence, Litigation Hold is a blanket hold on all mailbox items, while In-Place Hold is more flexible and allows for targeted preservation based on specific conditions. Both can be used simultaneously to meet different eDiscovery needs.
	
In both cases is for Audit proposes, **_in NOT a backup solution ;), and many administrators confound this._**

## How I can check it???
![image](https://github.com/user-attachments/assets/d4f204de-eaa4-4d28-93b1-b2d630acd6bf)

From EXO side with those command (Org and ate Mailbox level):

![image](https://github.com/user-attachments/assets/cb77e3e1-f4c5-4474-a0b9-7e64afc3789c)

**The most common scenario……………………………..**

![image](https://github.com/user-attachments/assets/4bce2465-eecd-4a6c-84a5-8b1b808694da)

In base of experience, many companies set a legal hold at Org level from compliance portal (https://compliance.microsoft.com/informationgovernance)

![image](https://github.com/user-attachments/assets/f40d4e91-f73b-449a-8beb-ed8208f91332)

```PowerShell
#Retention Policy
Connect-IPPSSession
Get-RetentionCompliancePolicy -DistributionDetail -RetentionRuleTypes | fl *name*,identity,ExchangeObjectId,*rule*,*Location
Get-OrganizationConfig | fl *hold*
```
![image](https://github.com/user-attachments/assets/ef1ffd2e-0c29-49be-9940-ba77f15c32af)


mbx26b57bf3775645ae84efebfae8637b1a:_**3**_  >>>>> what's mean this number :3 at th end of the policy???
https://learn.microsoft.com/en-us/purview/ediscovery-identify-a-hold-on-an-exchange-online-mailbox?view=o365-worldwide#understanding-the-format-of-the-inplaceholds-value-for-retention-policies

![image](https://github.com/user-attachments/assets/0a7d7a9b-536f-4c99-80fb-673a19f68ee0)

## How impacted this on the mailbox quota???????????????????

![image](https://github.com/user-attachments/assets/57eeaf0e-1455-4df6-9ae4-d95afd175575)

Let's keep working with our friend MBX1 and let see how the quota changed after to apply the policy:

![image](https://github.com/user-attachments/assets/0526b6df-a374-43d2-8b07-c9139f893adb)

As you can see, an extra 70GB has been added , and he reason why is inside of this folder an subfolders we'll save data related to audit (Point1)

## 3.Move items to archive (MRM),an mailbox full and what 's is the next????????????
![image](https://github.com/user-attachments/assets/f3bb100d-a74c-4417-a0c5-09f045c382bd)

Is important to mentioned that MRM is not the same than retention compliance policy.
**MRM Exchange Policies** manage email lifecycle within Exchange using retention tags and policies, while **Compliance Retention** Policies apply across Microsoft 365 services for data retention and preservation.

![image](https://github.com/user-attachments/assets/e362b04f-d311-4da4-90d8-9cc561ae0c57)

After to enable the archive for our friend MBX1, this that will be happened:

![image](https://github.com/user-attachments/assets/723e09f9-bb59-4188-bafc-92ea0a27db01)

![image](https://github.com/user-attachments/assets/eb612956-3d6a-4c45-a026-fdc4a8b57fe0)

<p>The process number (1) is defined by mailbox MRM policy TAG, for example move to archive after 60 days.<br>
The process number (2), is more complex, and related with recoverable items folder tag (know as well as dumpster):</p>

===============================================================
Message ID: MC288630
Published date: 01/10/2021
Category: Stay informed
Tags: Admin impact
	
We are rolling out an update which will automatically move any mailbox items preserved in the “Purges”, “Versions”, and “Discovery Holds” folders in the primary mailbox to the archive mailbox daily. Customers will no longer be required to create separate policies for archiving email content in the “Recoverable Items” folders mentioned. Once this change finishes rolling out, the existing archiving policies created by customers for these folders will be ignored. This change does not impact the “Deletions” folder which is also part of the “Recoverable items” folder.
	
[When this will happen:]
We will begin rolling out this in mid-October and expect to complete it by end of October.
	
[How this will affect your organization:]
When this feature rolls out, the mailbox items in the “Purges”, “Versions”, and **“Discovery Holds”** folders of the “Recoverable Items” folder will **start moving to the archive mailbox 1 day** after they come into those folders.

https://techcommunity.microsoft.com/t5/public-sector-blog/october-2021-microsoft-365-us-public-sector-roadmap-newsletter/ba-p/2843419

===============================================================

```PowerShell
$mailbox = Get-Mailbox mbx1
$tag = Get-RetentionPolicy $mailbox.RetentionPolicy | select -ExpandProperty RetentionPolicyTagLinks
$tag | Get-RetentionPolicyTag | fl name,RetentionAction,RetentionEnabled,type
```
![image](https://github.com/user-attachments/assets/e20193d7-dcb6-472e-8603-8c8ef992d500)

In addition, we have this values _(ElcProcessingDisabled and RetentionHoldEnabled)_, depending of the setting will be impacted the MRM processing but not :
https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/mailbox-retention-hold#difference-between-elcprocessingdisabled-and-retentionholdenabled
However, the Managed Folder Assistant will **continue to process items in the Recoverable Items folder,** including purging expired items. So setting ElcProcessingDisabled to True is more restrictive and has more consequences than setting the RetentionHoldEnabled property to True.

## 4.Archive + auto expand archive???

<p>I'm not forget previous process 3/4 ;) <BR>The process number (3/4) are directly relate with Auto expand archive, remember that the limit of the archive is 1,5TB, <mark>but is not a simple mailbox, those are a combination of many</mark>.
<BR>All is related with timing (and this is not the F1, this need time)!!</p>

![image](https://github.com/user-attachments/assets/7a8f5f10-b494-4602-a494-a92c16a6a553)

### Regarding hold and MRM:
![image](https://github.com/user-attachments/assets/3de3546a-6c13-4a5d-9505-c79b7c0f33db)

https://learn.microsoft.com/en-us/purview/ediscovery-increase-the-recoverable-quota-for-mailboxes-on-hold

**Now put focus and see what happened when enable auto expand archive….**
As you can see, after to enable the auto expand archive, and extra space is added on RecoverableItemsQuota

![image](https://github.com/user-attachments/assets/0647c2bd-32fc-45c0-8cf9-63a65b4c005f)


After you turn on auto-expanding archiving, an archive mailbox is converted to an auto-expanding archive when the archive mailbox (including the Recoverable Items folder) reaches 90 GB. It can take up to 30 days for the additional storage space to be provisioned.
The storage quota for the user's primary archive mailbox is increased by 10 GB (from 100 GB to 110 GB). The archive warning quota is also increased by 10 GB (from 90 GB to 100 GB).

https://learn.microsoft.com/en-us/purview/enable-autoexpanding-archiving
	
<p><strong>All QA included here:</strong><br>
<a href="https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784">https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784</a>
</p>





