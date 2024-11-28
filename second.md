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

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>==========================================================</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Disclaimer</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The content presented in this wiki is derived from
Microsoft's public documentation and is intended solely for the purpose of
assisting others in understanding complex scenarios. While we strive to ensure
the accuracy and relevance of the information, there are no guarantees or
warranties regarding its completeness or applicability to specific situations.
The information is provided &quot;as is&quot; and is meant to serve as a
helpful resource, not as a definitive guide. Users are encouraged to consult official
Microsoft documentation and other authoritative sources for comprehensive
guidance.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>==========================================================</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Exchange mailbox quota Full :(</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>There are many configuration related with this topic and
we'll covered this on this document.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Out of the box, the mailbox quota is 100Gbs for E5 uses,
all limits are documented in this link:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#mailbox-folder-limits-1">https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#mailbox-folder-limits-1</a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>And there is an easy way to check this:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Get-MailboxStatistics mbx1 | fl
TotalItemSize,TotalDeletedItemSize #For achive -Achive</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=666 height=142 id="Picture 42"
src="Dumpster_files/image001.jpg"
alt="A screenshot of a computer error&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>And to see the content:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Get-MailboxStatistics mbx1 | fl
TotalItemSize,TotalDeletedItemSize #For achive -Achive</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=664 height=112 id="Picture 41"
src="Dumpster_files/image002.jpg"
alt="A screen shot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>1.TotalDeletedItemSize and TotalItemSize???</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=149 height=122 id="Picture 40"
src="Dumpster_files/image003.jpg"
alt="A person looking at the camera&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<ul style='margin-top:0in' type=disc>
 <li class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
     font-family:"Calibri",sans-serif'>TotalItemSize</span></b><span
     style='font-size:14.0pt;line-height:107%;font-family:"Calibri",sans-serif'>&nbsp;and&nbsp;<b>ItemCount</b>&nbsp;&nbsp;&nbsp;These
     values indicate the size and number of items currently in the mailbox. The
     value of&nbsp;<i>TotalItemSize</i>&nbsp;is the size of the mailbox. This
     value is compared to the mailbox quotas that are configured on the
     mailbox.</span></li>
 <li class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
     font-family:"Calibri",sans-serif'>TotalDeletedItemSize</span></b><span
     style='font-size:14.0pt;line-height:107%;font-family:"Calibri",sans-serif'>&nbsp;and&nbsp;<b>DeletedItemCount</b>&nbsp;&nbsp;&nbsp;These
     values don't indicated the size and number of<u> items in the Deleted
     Items folder</u>. Instead, they indicate the size and number of items in
     the hidden Recoverable Items folder in the mailbox. The Recoverable Items
     folder is also known as the&nbsp;<i>dumpster</i>. Items enter the
     Recoverable Items folder in one of the following ways:</span></li>
 <li class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
     "Calibri",sans-serif'>Deleting items from the Deleting Items folder.</span></li>
 <li class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
     "Calibri",sans-serif'>Using&nbsp;<b>Shift+Delete</b>&nbsp;to permanently
     delete mailbox items.</span></li>
</ul>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The size of the Recoverable Items folder isn't counted in
the size of the mailbox. The Recoverable Items folder has its own separate and
unconfigurable quotas that are set by the mailbox plan that's assigned to the
mailbox. These quotas are the&nbsp;<i>RecoverableItemsQuota</i>&nbsp;and
the&nbsp;<i>RecoverableItemsWarningQuota</i>.</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Note</span></b><span style='font-size:14.0pt;
line-height:107%;font-family:"Calibri",sans-serif'>&nbsp;&nbsp;&nbsp;Items in
the Recoverable Items folder are retained for 14 days by default and then
purged by Microsoft Exchange. In Microsoft Office 365 for enterprises, when a
mailbox is put on litigation hold, the Recoverable Items folder isn't purged
and items in this folder are retained indefinitely.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=881 height=238 id="Picture 39"
src="Dumpster_files/image004.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Add and important information that not mentioned before:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The mailbox size that the user sees isn't the actual size
<b>because it doesn't include the Recoverable</b>&nbsp;Items folder. This
folder isn't visible to users.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://docs.microsoft.com/en-us/office365/troubleshoot/archive-mailboxes/mailbox-full-warning-though-not-reached-quota">https://docs.microsoft.com/en-us/office365/troubleshoot/archive-mailboxes/mailbox-full-warning-though-not-reached-quota</a>
</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Recoverable Items folder in Exchange Online</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder">https://docs.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder</a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=745 height=436 id="Picture 38"
src="Dumpster_files/image005.png" alt="Recoverable Items folder."></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>2.Archive Mailbox and auto expand archive +
Hold ??? MMM to many things ;)</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>In base of this parameters (add remove enable or
disabled), the quota will be change in a different ways.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Let's first address Hold, and first the meaning:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Here's a brief summary of the difference
between Legal Hold and Litigation Hold in Exchange Online:</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Litigation Hold:</span></i></b></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Preserves all mailbox items unconditionally.</span></i></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Can be set for a specific duration or
indefinitely.</span></i></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Applies to the entire mailbox without
granular control.</span></i></p>

<p class=MsoNormal><b><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>In-Place Hold:</span></i></b></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Preserves items based on query parameters.</span></i></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Allows for multiple holds with different
criteria.</span></i></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Can be set for a specific duration or
indefinitely.</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>In essence, Litigation Hold is a blanket hold
on all mailbox items, while In-Place Hold is more flexible and allows for
targeted preservation based on specific conditions. Both can be used
simultaneously to meet different eDiscovery needs.</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'> In both cases is for Audit proposes, in NOT a backup
solution ;), and many administrators confound this.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>How I can check it???</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=234 height=165 id="Picture 37"
src="Dumpster_files/image006.jpg"
alt="A person in a kitchen holding his head&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>From EXO side with those command (Org and ate Mailbox
level):</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=392 height=517 id="Picture 36"
src="Dumpster_files/image007.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>The most common scenario           ..</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=180 height=189 id="Picture 35"
src="Dumpster_files/image008.jpg"
alt="A person standing in front of a sign&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>In base of experience, many companies set a legal hold at
Org level from compliance portal (<a
href="https://compliance.microsoft.com/informationgovernance">https://compliance.microsoft.com/informationgovernance</a>)</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=909 height=387 id="Picture 34"
src="Dumpster_files/image009.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>#Retention Policy</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Connect-IPPSSession</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Get-RetentionCompliancePolicy -DistributionDetail
-RetentionRuleTypes | fl *name*,identity,ExchangeObjectId,*rule*,*Location</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Get-OrganizationConfig | fl *hold*</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=1150 height=462 id="Picture 33"
src="Dumpster_files/image010.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>mbx26b57bf3775645ae84efebfae8637b1a<b>:3</b>  
&gt;&gt;&gt;&gt;&gt; what's mean this number :3 at th end of the policy???</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://learn.microsoft.com/en-us/purview/ediscovery-identify-a-hold-on-an-exchange-online-mailbox?view=o365-worldwide#understanding-the-format-of-the-inplaceholds-value-for-retention-policies">https://learn.microsoft.com/en-us/purview/ediscovery-identify-a-hold-on-an-exchange-online-mailbox?view=o365-worldwide#understanding-the-format-of-the-inplaceholds-value-for-retention-policies</a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=1012 height=120 id="Picture 32"
src="Dumpster_files/image011.jpg"></span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>How impacted this on the mailbox
quota???????????????????</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=133 height=127 id="Picture 31"
src="Dumpster_files/image012.jpg"
alt="A person looking at the camera&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Let's keep working with our friend MBX1 and let see how
the quota changed after to apply the policy:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=816 height=138 id="Picture 30"
src="Dumpster_files/image013.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>As you can see, an extra 70GB has been added , and he
reason why is inside of this folder an subfolders we'll save data related to
audit (Point1)</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>3.Move items to archive (MRM),an mailbox full
and what 's is the next????????????</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=259 height=172 id="Picture 29"
src="Dumpster_files/image014.jpg"
alt="A large load of goods on a cargo plane&#10;&#10;Description automatically generated with medium confidence"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>Is important to mentioned that MRM is not the same than
retention compliance policy.</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>MRM Exchange Policies</span></b><span
style='font-size:14.0pt;line-height:107%;font-family:"Calibri",sans-serif'>
manage email lifecycle within Exchange using retention tags and policies, while
<b>Compliance Retention Policies</b> apply across Microsoft 365 services for
data retention and preservation.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=300 height=117 id="Picture 28"
src="Dumpster_files/image015.jpg"
alt="A screenshot of a computer&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>After to enable the archive for our friend MBX1, this
that will be happened:</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=902 height=212 id="Picture 27"
src="Dumpster_files/image016.jpg"
alt="A computer screen with white text&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=868 height=452 id="Picture 26"
src="Dumpster_files/image017.png"
alt="A diagram of a mailbox&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The process number (1) is defined by mailbox MRM policy
TAG, for example move to archive after 60 days.</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The process number (2), is more complex, and related with
recoverable items folder tag (know as well as dumpster):</span></p>

<p class=MsoNormal><b><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>=================================================================================================================</span></i></b></p>

<p class=MsoNormal><b><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>Message ID: MC288630</span></i></b></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>Published date: 01/10/2021</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>Category: Stay informed</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>Tags: Admin impact</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>We are rolling out an update which will <b>automatically
move any mailbox items preserved in the  Purges ,  Versions , and  Discovery
Holds  folders in the primary mailbox to the archive mailbox daily</b>.
Customers will no longer be required to create separate policies for archiving
email content in the  Recoverable Items  folders mentioned. Once this change
finishes rolling out, the existing archiving policies created by customers for
these folders will be ignored. This change does not impact the  Deletions 
folder which is also part of the  Recoverable items  folder.</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>[When this will happen:]</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>We will begin rolling out this in
mid-October and expect to complete it by end of October.</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>[How this will affect your
organization:]</span></i></p>

<p class=MsoNormal><i><span lang=EN-GB style='font-size:14.0pt;line-height:
107%;font-family:"Calibri",sans-serif'>When this feature rolls out, the mailbox
items in the  Purges ,  Versions , and  <b>Discovery Holds</b>  folders of the
 Recoverable Items  folder will <b>start moving to the archive mailbox 1 </b>day
after they come into those folders.</span></i></p>

<p class=MsoNormal><span lang=EN-GB style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span lang=IT style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'><a
href="https://techcommunity.microsoft.com/t5/public-sector-blog/october-2021-microsoft-365-us-public-sector-roadmap-newsletter/ba-p/2843419"><i><span
lang=EN-GB>https://techcommunity.microsoft.com/t5/public-sector-blog/october-2021-microsoft-365-us-public-sector-roadmap-newsletter/ba-p/2843419</span></i></a></span></p>

<p class=MsoNormal><b><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>===============================================================================================================</span></i></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>$mailbox = Get-Mailbox mbx1</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>$tag = Get-RetentionPolicy $mailbox.RetentionPolicy |
select -ExpandProperty RetentionPolicyTagLinks</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>$tag | Get-RetentionPolicyTag | fl
name,RetentionAction,RetentionEnabled,type</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=475 height=345 id="Picture 25"
src="Dumpster_files/image018.png"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>In addition, we have this values (ElcProcessingDisabled
and RetentionHoldEnabled), depending of the setting will be impacted the MRM
processing but not :</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/mailbox-retention-hold#difference-between-elcprocessingdisabled-and-retentionholdenabled">https://learn.microsoft.com/en-us/exchange/security-and-compliance/messaging-records-management/mailbox-retention-hold#difference-between-elcprocessingdisabled-and-retentionholdenabled</a></span></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>However, the Managed Folder Assistant will c<b>ontinue
to process items in the Recoverable Items folder</b>, including purging expired
items. So setting&nbsp;ElcProcessingDisabled&nbsp;to&nbsp;True&nbsp;is more
restrictive and has more consequences than setting the&nbsp;RetentionHoldEnabled&nbsp;property
to&nbsp;True.</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>4.Archive + auto expand archive???</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>I'm not forget previous process 3/4 ;) </span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>The process number (3/4) are directly relate with Auto
expand archive, remember that the limit of the archive is 1,5TB, <b>but is not
a simple mailbox, those are a combination of many.</b></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>All is related with timing (and this is not the F1, this
need time)!!</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=247 height=129 id="Picture 24"
src="Dumpster_files/image019.jpg"
alt="A race car on a track&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Regarding hold and MRM:</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=552 height=103 id="Picture 23"
src="Dumpster_files/image020.jpg"
alt="A close up of a text&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://learn.microsoft.com/en-us/purview/ediscovery-increase-the-recoverable-quota-for-mailboxes-on-hold">https://learn.microsoft.com/en-us/purview/ediscovery-increase-the-recoverable-quota-for-mailboxes-on-hold</a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>Now put focus and see what happened when
enable auto expand archive .</span></b></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>As you can see, after to enable the auto expand archive,
and extra space is added on RecoverableItemsQuota</span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><img border=0 width=843 height=341 id="Picture 22"
src="Dumpster_files/image021.png"
alt="A screenshot of a computer program&#10;&#10;Description automatically generated"></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>After you turn on auto-expanding archiving,
an archive mailbox is converted to an auto-expanding archive when the archive
mailbox (including the Recoverable Items folder) <u>reaches 90 GB. It can take
up to 30 days for the additional storage space to be provisioned.</u></span></i></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>The storage quota for the user's primary
archive mailbox is increased by 10 GB (from 100 GB to 110 GB). The archive
warning quota is also increased by 10 GB (from 90 GB to 100 GB).</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://learn.microsoft.com/en-us/purview/enable-autoexpanding-archiving"><i>https://learn.microsoft.com/en-us/purview/enable-autoexpanding-archiving</i></a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

<p class=MsoNormal><i><span style='font-size:14.0pt;line-height:107%;
font-family:"Calibri",sans-serif'>All QA included here:</span></i></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'><a
href="https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784"><i>https://techcommunity.microsoft.com/blog/exchange/office-365-auto-expanding-archives-faq/607784</i></a></span></p>

<p class=MsoNormal><span style='font-size:14.0pt;line-height:107%;font-family:
"Calibri",sans-serif'>&nbsp;</span></p>

</div>

</body>

</html>
