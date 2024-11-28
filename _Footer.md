<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;}
@font-face
	{font-family:Aptos;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:8.0pt;
	margin-left:0in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Aptos",sans-serif;}
a:link, span.MsoHyperlink
	{color:#467886;
	text-decoration:underline;}
.MsoChpDefault
	{font-size:11.0pt;}
.MsoPapDefault
	{margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:8.5in 11.0in;
	margin:1.0in 1.0in 1.0in 1.0in;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0in;}
ul
	{margin-bottom:0in;}
-->
</style>

</head>

<body lang=EN-US link="#467886" vlink="#96607D" style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal>==========================================================</p>
<p class=MsoNormal><b>Disclaimer</b></p>
<p class=MsoNormal>The content presented in this wiki is derived from
Microsoft's public documentation and is intended solely for the purpose of
assisting others in understanding complex scenarios. While we strive to ensure
the accuracy and relevance of the information, there are no guarantees or
warranties regarding its completeness or applicability to specific situations.
The information is provided &quot;as is&quot; and is meant to serve as a
helpful resource, not as a definitive guide. Users are encouraged to consult official
Microsoft documentation and other authoritative sources for comprehensive
guidance.</p>

<p class=MsoNormal>==========================================================</p>

<p class=MsoNormal><b>Exchange mailbox quota Full :(</b></p>

<p class=MsoNormal>There are many configuration related with this topic and
we'll covered this on this document.</p>

<p class=MsoNormal>Out of the box, the mailbox quota is 100Gbs for E5 uses, all
limits are documented in this link:</p>

<p class=MsoNormal><a
href="https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#mailbox-folder-limits-1">https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#mailbox-folder-limits-1</a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>And there is an easy way to check this:</p>

<p class=MsoNormal>Get-MailboxStatistics mbx1 | fl
TotalItemSize,TotalDeletedItemSize #For achive -Achive</p>

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c73feedb-6422-4a2f-8e22-72c0f63614f2">


<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>And to see the content:</p>

<p class=MsoNormal>Get-MailboxStatistics mbx1 | fl
TotalItemSize,TotalDeletedItemSize #For achive -Achive</p>

<img width="498" alt="image" src="https://github.com/user-attachments/assets/3200e47a-6efe-43f7-b47e-798d4df9bf44">


<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>1.TotalDeletedItemSize and TotalItemSize???</b></p>

<img width="112" alt="image" src="https://github.com/user-attachments/assets/35637836-0255-46b4-a107-2be92d2c9ee0">


<p class=MsoNormal>&nbsp;</p>

<ul style='margin-top:0in' type=disc>
 <li class=MsoNormal><b>TotalItemSize</b>&nbsp;and&nbsp;<b>ItemCount</b>&nbsp;&nbsp;&nbsp;These
     values indicate the size and number of items currently in the mailbox. The
     value of&nbsp;<i>TotalItemSize</i>&nbsp;is the size of the mailbox. This
     value is compared to the mailbox quotas that are configured on the
     mailbox.</li>
 <li class=MsoNormal><b>TotalDeletedItemSize</b>&nbsp;and&nbsp;<b>DeletedItemCount</b>&nbsp;&nbsp;&nbsp;These
     values don't indicated the size and number of<u> items in the Deleted
     Items folder</u>. Instead, they indicate the size and number of items in
     the hidden Recoverable Items folder in the mailbox. The Recoverable Items
     folder is also known as the&nbsp;<i>dumpster</i>. Items enter the
     Recoverable Items folder in one of the following ways:</li>
 <li class=MsoNormal>Deleting items from the Deleting Items folder.</li>
 <li class=MsoNormal>Using&nbsp;<b>Shift+Delete</b>&nbsp;to permanently delete
     mailbox items.</li>
</ul>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>The size of the Recoverable Items folder isn't counted in
the size of the mailbox. The Recoverable Items folder has its own separate and
unconfigurable quotas that are set by the mailbox plan that's assigned to the
mailbox. These quotas are the&nbsp;<i>RecoverableItemsQuota</i>&nbsp;and
the&nbsp;<i>RecoverableItemsWarningQuota</i>.</p>

<p class=MsoNormal><b>Note</b>&nbsp;&nbsp;&nbsp;Items in the Recoverable Items
folder are retained for 14 days by default and then purged by Microsoft
Exchange. In Microsoft Office 365 for enterprises, when a mailbox is put on
litigation hold, the Recoverable Items folder isn't purged and items in this
folder are retained indefinitely.</p>

<p class=MsoNormal>&nbsp;</p>

<img width="661" alt="image" src="https://github.com/user-attachments/assets/4c80783c-3c71-4392-9220-9658903bd2c5">


<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Add and important information that not mentioned before:</p>

<p class=MsoNormal>The mailbox size that the user sees isn't the actual size <b>because
it doesn't include the Recoverable</b>&nbsp;Items folder. This folder isn't
visible to users.</p>

<p class=MsoNormal><a
href="https://docs.microsoft.com/en-us/office365/troubleshoot/archive-mailboxes/mailbox-full-warning-though-not-reached-quota">https://docs.microsoft.com/en-us/office365/troubleshoot/archive-mailboxes/mailbox-full-warning-though-not-reached-quota</a>
</p>

<p class=MsoNormal>Recoverable Items folder in Exchange Online</p>

<p class=MsoNormal><a
href="https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder">https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder</a></p>

<p class=MsoNormal>&nbsp;</p>

<img width="559" alt="image" src="https://github.com/user-attachments/assets/108ed583-361b-403c-89e0-880df2f145ad">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>2.Archive Mailbox and auto expand archive + Hold ??? MMM
to many things ;)</b></p>

<p class=MsoNormal>In base of this parameters (add remove enable or disabled),
the quota will be change in a different ways.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Let's first address Hold, and first the meaning:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i>Here's a brief summary of the difference between Legal
Hold and Litigation Hold in Exchange Online:</i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b><i>Litigation Hold:</i></b></p>

<p class=MsoNormal><i>Preserves all mailbox items unconditionally.</i></p>

<p class=MsoNormal><i>Can be set for a specific duration or indefinitely.</i></p>

<p class=MsoNormal><i>Applies to the entire mailbox without granular control.</i></p>

<p class=MsoNormal><b><i>In-Place Hold:</i></b></p>

<p class=MsoNormal><i>Preserves items based on query parameters.</i></p>

<p class=MsoNormal><i>Allows for multiple holds with different criteria.</i></p>

<p class=MsoNormal><i>Can be set for a specific duration or indefinitely.</i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i>In essence, Litigation Hold is a blanket hold on all
mailbox items, while In-Place Hold is more flexible and allows for targeted
preservation based on specific conditions. Both can be used simultaneously to
meet different eDiscovery needs.</i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal> In both cases is for Audit proposes, in NOT a backup
solution ;), and many administrators confound this.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>How I can check it???</b></p>

<img width="176" alt="image" src="https://github.com/user-attachments/assets/1f20f7bf-5761-439f-ba08-c28c09f85f4e">

<p class=MsoNormal>From EXO side with those command (Org and ate Mailbox
level):</p>

<p class=MsoNormal>&nbsp;</p>

<img width="294" alt="image" src="https://github.com/user-attachments/assets/9a249e1d-6e1f-4668-8378-b167a414a2a5">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>The most common scenario           ..</b></p>

<img width="135" alt="image" src="https://github.com/user-attachments/assets/5e6b8ca7-84ec-4317-8474-feb299c6e286">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>In base of experience, many companies set a legal hold at
Org level from compliance portal (<a
href="https://compliance.microsoft.com/informationgovernance">https://compliance.microsoft.com/informationgovernance</a>)</p>

<p class=MsoNormal>&nbsp;</p>

<img width="682" alt="image" src="https://github.com/user-attachments/assets/28a3bae1-bcbc-42e5-9e86-0f12a3c7891e">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>#Retention Policy</p>

<p class=MsoNormal>Connect-IPPSSession</p>

<p class=MsoNormal>Get-RetentionCompliancePolicy -DistributionDetail
-RetentionRuleTypes | fl *name*,identity,ExchangeObjectId,*rule*,*Location</p>

<p class=MsoNormal>Get-OrganizationConfig | fl *hold*</p>

<p class=MsoNormal>&nbsp;</p>

<img width="863" alt="image" src="https://github.com/user-attachments/assets/01603685-f063-4765-a593-5471b6132fa5">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>mbx26b57bf3775645ae84efebfae8637b1a<b>:3</b>  
&gt;&gt;&gt;&gt;&gt; what's mean this number :3 at th end of the policy???</p>

<p class=MsoNormal><a
href="https://learn.microsoft.com/en-us/purview/ediscovery-identify-a-hold-on-an-exchange-online-mailbox?view=o365-worldwide#understanding-the-format-of-the-inplaceholds-value-for-retention-policies">https://learn.microsoft.com/en-us/purview/ediscovery-identify-a-hold-on-an-exchange-online-mailbox?view=o365-worldwide#understanding-the-format-of-the-inplaceholds-value-for-retention-policies</a></p>

<img width="759" alt="image" src="https://github.com/user-attachments/assets/b12375fd-d027-4fc6-bad8-b4e5abc2b5da">

<p class=MsoNormal><b>How impacted this on the mailbox quota???????????????????</b></p>

<img width="100" alt="image" src="https://github.com/user-attachments/assets/cc1020c2-47fd-42ce-8352-0a8b3bb6d954">

<p class=MsoNormal>Let's keep working with our friend MBX1 and let see how the
quota changed after to apply the policy:</p>

<img width="612" alt="image" src="https://github.com/user-attachments/assets/e5b568d8-deff-481c-a598-026bfa8672a4">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>As you can see, an extra 70GB has been added , and he reason
why is inside of this folder an subfolders we'll save data related to audit
(Point1)</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>3.Move items to archive (MRM),an mailbox full and what 's
is the next????????????</b></p>

<img width="194" alt="image" src="https://github.com/user-attachments/assets/f226e54f-1937-49df-be2c-575ff2927966">

<p class=MsoNormal>Is important to mentioned that MRM is not the same than
retention compliance policy.</p>

<p class=MsoNormal><b>MRM Exchange Policies</b> manage email lifecycle within
Exchange using retention tags and policies, while <b>Compliance Retention
Policies</b> apply across Microsoft 365 services for data retention and
preservation.</p>

<img width="225" alt="image" src="https://github.com/user-attachments/assets/23bf1a92-c2cd-4911-a4fc-bb57bee6dbd5">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>After to enable the archive for our friend MBX1, this that
will be happened:</p>

<img width="677" alt="image" src="https://github.com/user-attachments/assets/76cdea93-2aee-4d50-9009-df160545ef77">

<p class=MsoNormal>&nbsp;</p>

<img width="416" alt="image" src="https://github.com/user-attachments/assets/73439c71-cb22-4339-8358-91315490717f">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>The process number (1) is defined by mailbox MRM policy TAG,
for example move to archive after 60 days.</p>

<p class=MsoNormal>The process number (2), is more complex, and related with
recoverable items folder tag (know as well as dumpster):</p>

<p class=MsoNormal><b><i>=================================================================================================================</i></b></p>

<p class=MsoNormal><b><i><span lang=EN-GB>Message ID: MC288630</span></i></b></p>

<p class=MsoNormal><i><span lang=EN-GB>Published date: 01/10/2021</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB>Category: Stay informed</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB>Tags: Admin impact</span></i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i><span lang=EN-GB>We are rolling out an update which will <b>automatically
move any mailbox items preserved in the  Purges ,  Versions , and  Discovery
Holds  folders in the primary mailbox to the archive mailbox daily</b>.
Customers will no longer be required to create separate policies for archiving
email content in the  Recoverable Items  folders mentioned. Once this change
finishes rolling out, the existing archiving policies created by customers for
these folders will be ignored. This change does not impact the  Deletions 
folder which is also part of the  Recoverable items  folder.</span></i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i><span lang=EN-GB>[When this will happen:]</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB>We will begin rolling out this in
mid-October and expect to complete it by end of October.</span></i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i><span lang=EN-GB>[How this will affect your
organization:]</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB>When this feature rolls out, the mailbox
items in the  Purges ,  Versions , and  <b>Discovery Holds</b>  folders of the
 Recoverable Items  folder will <b>start moving to the archive mailbox 1 </b>day
after they come into those folders.</span></i></p>

<p class=MsoNormal><span lang=EN-GB>&nbsp;</span></p>

<p class=MsoNormal><span lang=IT><a
href="https://techcommunity.microsoft.com/t5/public-sector-blog/october-2021-microsoft-365-us-public-sector-roadmap-newsletter/ba-p/2843419"><i><span
lang=EN-GB>https://techcommunity.microsoft.com/t5/public-sector-blog/october-2021-microsoft-365-us-public-sector-roadmap-newsletter/ba-p/2843419</span></i></a></span></p>

<p class=MsoNormal><b><i>===============================================================================================================</i></b></p>

<p class=MsoNormal>$mailbox = Get-Mailbox mbx1</p>

<p class=MsoNormal>$tag = Get-RetentionPolicy $mailbox.RetentionPolicy | select
-ExpandProperty RetentionPolicyTagLinks</p>

<p class=MsoNormal>$tag | Get-RetentionPolicyTag | fl
name,RetentionAction,RetentionEnabled,type</p>

<p class=MsoNormal>&nbsp;</p>

<img width="233" alt="image" src="https://github.com/user-attachments/assets/2e217275-3bbb-4684-8eb8-13099b7da7c4">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>In addition, we have this values (ElcProcessingDisabled and
RetentionHoldEnabled), depending of the setting will be impacted the MRM
processing but not :</p>

<p class=MsoNormal><a
href="https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/mailbox-retention-hold#difference-between-elcprocessingdisabled-and-retentionholdenabled">https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/mailbox-retention-hold#difference-between-elcprocessingdisabled-and-retentionholdenabled</a></p>

<p class=MsoNormal><i>However, the Managed Folder Assistant will c<b>ontinue to
process items in the Recoverable Items folder</b>, including purging expired
items. So setting&nbsp;ElcProcessingDisabled&nbsp;to&nbsp;True&nbsp;is more
restrictive and has more consequences than setting the&nbsp;RetentionHoldEnabled&nbsp;property
to&nbsp;True.</i></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>4.Archive + auto expand archive???</b></p>

<p class=MsoNormal>I'm not forget previous process 3/4 ;) </p>

<p class=MsoNormal>The process number (3/4) are directly relate with Auto
expand archive, remember that the limit of the archive is 1,5TB, <b>but is not
a simple mailbox, those are a combination of many.</b></p>

<p class=MsoNormal>All is related with timing (and this is not the F1, this
need time)!!</p>

<img width="185" alt="image" src="https://github.com/user-attachments/assets/ac27b952-42c6-4dd7-99c4-63649addef7e">

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>Regarding hold and MRM:</b></p>

<img width="414" alt="image" src="https://github.com/user-attachments/assets/d166caa5-c514-4f1d-9619-2a9fbee7b29d">

<p class=MsoNormal><a
href="https://learn.microsoft.com/en-us/purview/ediscovery-increase-the-recoverable-quota-for-mailboxes-on-hold">https://learn.microsoft.com/en-us/purview/ediscovery-increase-the-recoverable-quota-for-mailboxes-on-hold</a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b>Now put focus and see what happened when enable auto
expand archive .</b></p>

<p class=MsoNormal>As you can see, after to enable the auto expand archive, and
extra space is added on RecoverableItemsQuota</p>

<img width="407" alt="image" src="https://github.com/user-attachments/assets/16a63ff4-5fdb-4d06-8bca-1c3bfc3c9bac">


<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i>After you turn on auto-expanding archiving, an archive
mailbox is converted to an auto-expanding archive when the archive mailbox
(including the Recoverable Items folder) <u>reaches 90 GB. It can take up to 30
days for the additional storage space to be provisioned.</u></i></p>

<p class=MsoNormal><i>The storage quota for the user's primary archive mailbox
is increased by 10 GB (from 100 GB to 110 GB). The archive warning quota is
also increased by 10 GB (from 90 GB to 100 GB).</i></p>

<p class=MsoNormal><a
href="https://learn.microsoft.com/en-us/purview/enable-autoexpanding-archiving"><i>https://learn.microsoft.com/en-us/purview/enable-autoexpanding-archiving</i></a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><i>All QA included here:</i></p>

<p class=MsoNormal><a
href="https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784"><i>https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784</i></a></p>

<p class=MsoNormal>&nbsp;</p>

</div>

</body>

</html>
