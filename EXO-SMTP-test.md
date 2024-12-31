<p>==========================================================<br><strong>Disclaimer:</strong><br>The content presented in this wiki is derived from Microsoft's public documentation and is intended solely for the purpose of assisting others in understanding complex scenarios. While we strive to ensure the accuracy and relevance of the information, there are no guarantees or warranties regarding its completeness or applicability to specific situations. The information is provided "as is" and is meant to serve as a helpful resource, not as a definitive guide. Users are encouraged to consult official Microsoft documentation and other authoritative sources for comprehensive guidance.<br>==========================================================</p>

# Demystified SMTP connection issues.
![image](https://github.com/user-attachments/assets/5ce13718-731a-4827-a0f2-9f8d2bba64e3)

Understanding and resolving SMTP connection issues can be challenging. One of the most common scenarios involves an application failing to connect to Exchange Online (EXO) using SMTP. It's important to know that there are three different methods available for establishing this connection.

Option 1: Authenticate your device or application directly with a Microsoft 365 or Office 365 mailbox, and send mail using SMTP AUTH client submission
Option 2: Send mail directly from your printer or application to Microsoft 365 or Office 365 (direct send)
Option 3: Configure a connector to send emails using Microsoft 365 or Office 365 (SMTP relay)

All details here:

https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365

**Important:**
Although SMTP AUTH is available now, we announced Exchange Online **_will permanently remove support for Basic authentication with Client Submission (SMTP AUTH) in September 2025._** We strongly encourage customers to move away from using Basic authentication with SMTP AUTH as soon as possible. For more Information about alternative options, please see our announcement here-  

https://techcommunity.microsoft.com/t5/exchange-team-blog/exchange-online-to-retire-basic-auth-for-client-submission-smtp/ba-p/4114750

### The quick test Send-MailMessage???
This procedure has a due date because it is already deprecated, although still active. It uses Basic authentication, which will soon be phased out.

<p><mark>The Send-MailMessage cmdlet is obsolete. This cmdlet doesn't guarantee secure connections to SMTP servers. While there is no immediate replacement available in PowerShell, we recommend you do not use Send-MailMessage.</mark></p>

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/send-mailmessage?view=powershell-7.4

Here an example:
```PowerShell
$msolcred = get-credential
Send-MailMessage -From smtpuser@contoso.com -To EXOUser2@contoso.com -Subject "SMTP Client Submission PowerShell Test" -Body "SMTP Client Submission." -SmtpServer smtp.office365.com -Credential $msolcred -UseSSL -Port 587 
```
# How to test with a use authentication?

![image](https://github.com/user-attachments/assets/80d41c10-7bb3-417e-8fc8-d22712f0a477)


Let's delve deeply into the detailed basis of this publicly available article or procedure.

**_Base on :_**

https://github.com/richfaj/SmtpClientDiag?tab=readme-ov-file  

<p>==========================================================<br>
<strong>Important:</strong><br>
Install-Module -Name SmtpClientDiag -MinimumVersion 1.4.0.2 -Scope CurrentUser   
<strong style="background-color: yellow;">>>>>> Use last version</strong> 
<a href="https://www.powershellgallery.com/packages/SmtpClientDiag/1.4.0.2">https://www.powershellgallery.com/packages/SmtpClientDiag/1.4.0.2</a><br>
==========================================================</p>

### 1  Submit mail without credentials. NOT supported by EXO

```PowerShell
Test-SmtpClientSubmission -From <FromAddress> -To <RecipientAddress> -UseSsl -SmtpServer smtp.contoso.com -Port 25 -Force
```

https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365#option-1-authenticate-your-device-or-application-directly-with-a-microsoft-365-or-office-365-mailbox-and-send-mail-using-smtp-auth-client-submission
