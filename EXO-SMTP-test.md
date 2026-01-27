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
# How to test with a user authentication?

![image](https://github.com/user-attachments/assets/1dbfb620-9e08-46b8-9817-e5b0481cd0f7)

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

Keep in mid the same previous point regarding with basic authentication:

```PowerShell
Test-SmtpClientSubmission -From <FromAddress> -To <RecipientAddress> -UseSsl -SmtpServer smtp.contoso.com -Port 25 -Force
```

https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365#option-1-authenticate-your-device-or-application-directly-with-a-microsoft-365-or-office-365-mailbox-and-send-mail-using-smtp-auth-client-submission

<p>==========================================================<br>

### 2  Submit mail using legacy authentication.

```PowerShell
Test-SmtpClientSubmission -From <FromAddress> -To <RecipientAddress> -UseSsl -SmtpServer smtp.contoso.com -Port 587 -Credential <PSCredential>
```

Repro In lab:

```PowerShell
$msolcred = get-credential
Test-SmtpClientSubmission -From EXOUser1@contoso.com -To EXOUser2@contoso.com -UseSsl -SmtpServer smtp.office365.com -Port 587 -Credential $msolcred
```
![image](https://github.com/user-attachments/assets/ff8d56e0-c2ad-4d25-b01d-1da7e5277c9a)

<p>==========================================================<br>

### 3  Submit mail using modern authentication (Delegation Authentication).

```PowerShell
Test-SmtpClientSubmission -From <FromAddress> -To <RecipientAddress> -UseSsl -SmtpServer smtp.contoso.com -Port 587 -UserName <MailboxSmtp> -ClientId 99111-16f4-4683-aaaaaaaaaaaa -TenantId 1da11111-60dd-4404-8418-aaaaaaaaaaaa
```

**How to configure the app:**

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
</head>
<body>
    <h3>AZURE -- Azure AD - App Registration</h3>
    <p>We will start by registering a new application in Azure AD.</p>
    <ol>
        <li>Open: <a href="https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade/quickStartType~/null/sourceType/Microsoft_AAD_IAM">Azure AD App Registration</a></li>
        <li>Click on: <strong>+ New registration</strong>.</li>
        <li>Provide a name for the application to be registered: (for example) <em>SMTP - Auth Code - Readiness</em></li>
        <li>Keep <strong>Single tenant</strong> option selected for this example.</li>
        <li>Click <strong>Register</strong>.</li>
    </ol>
</body>
</html>

![image](https://github.com/user-attachments/assets/0f763300-0b57-49a9-8035-3d624ccf8234)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <p>Azure AD - Set App Permissions</p>
    <p>Now, it is time to set the permissions.</p>
    <ol start="6">
        <li>Move to <strong>API permissions</strong> section in the left tree menu.</li>
        <li>Click on <strong>+ Add permission</strong>.</li>
        <li>Ensure you are in the <strong>Microsoft APIs</strong> tab.</li>
        <li>Select: <strong>Microsoft Graph</strong>.</li>
        <li>Select: <strong>Delegated permissions</strong>.</li>
        <li>In the <strong>Select permissions</strong> search field, search for <em>SMTP</em> and select <strong>SMTP.Send</strong>.</li>
        <li>Click on <strong>Add permissions</strong>.</li>
        <li>You can <strong>Grant admin consent for XXXXXX</strong> on behalf of your users, so they won't be prompted for this.</li>
    </ol>
</body>
</html>

![image](https://github.com/user-attachments/assets/625a61cd-8be7-4efc-8baf-f17446fa9282)

**Azure AD - Set RedirectUri**
A redirect URI, or reply URL, is the location where the authorization server sends the user once the app has been successfully authorized and granted an authorization code or access token.
This value is defined by the Client Application itself, the application provider (or the customer in case of a custom app) needs to provide us with this value.
While we are adding a RedirectUri in Azure AD app, we need to specify if the Client Application is a Desktop App or a Web App. This value also depends on the application itself.
In our case, we will be using Powershell + MSAL.ps library to get the access token (More details on https://www.powershellgallery.com/packages/MSAL.PS/4.37.0.0 ). This means that we are using a Desktop app and the RedirectUri used by MSAL.ps library for Authorization Code flow is:

![image](https://github.com/user-attachments/assets/eaa47f4d-a858-4afa-b791-e6080f8e1d0d)

In this procedure select this option:

![image](https://github.com/user-attachments/assets/3ff1c314-d428-497b-aad3-a5e7aba5ef66)

**Repro In lab:**

```PowerShell
$AppID = "25hsy5t5-d17f-475f-bb95-1111111111"
$TenantID = "25hsy5t5-d17f-475f-bb95-1111111111"
Test-SmtpClientSubmission -From EXOUser1@contoso.com -To EXOUser2@contoso.com -UseSsl -SmtpServer smtp.office365.com -Port 587 -UserName EXOUser1@contoso.com -ClientId $AppID -TenantId $TenantID
```
![image](https://github.com/user-attachments/assets/6b173446-cf0a-432b-b9a0-c1155395ef9f)

![image](https://github.com/user-attachments/assets/04683136-87eb-480b-b6a2-295b2b384f3b)

<p>==========================================================<br>

### 4  Submit mail using modern authentication (Application Authentication).

<p>Test-SmtpClientSubmission -From <FromAddress> -To <RecipientAddress> -UseSsl -SmtpServer smtp.contoso.com -Port 587 -UserName <MailboxSmtp> <mark> -ClientId 9954180a-16f4-4683-aaaaaaaaaaaa -TenantId 1da8c747-60dd-4404-8418-aaaaaaaaaaaa -ClientSecret <SecureString></mark></p>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
 
</head>
<body>
    <h4>Client App - Consume the token against EXO via SMTP</h4>
    <p>In this example, we will be using the following PS module since it allows us to use our own Access Token.</p>
    <p><a href="https://github.com/richfaj/SmtpClientDiag/releases">https://github.com/richfaj/SmtpClientDiag/releases</a></p>
    <p>Also, this module generates a very useful SMTP log in case further troubleshooting is required.</p>
    <ol>
        <li>
            <p>Install the module:</p>
            <pre><code>Install-Module -Name SmtpClientDiag -MinimumVersion 1.4.0.2 -Scope CurrentUser</code></pre>
            <p><mark>Use the latest version: </mark><a href="https://www.powershellgallery.com/packages/SmtpClientDiag/1.4.0.2">https://www.powershellgallery.com/packages/SmtpClientDiag/1.4.0.2</a></p>
        </li>
        <li>
            <p>Use the following syntax to send the email:</p>
            <pre><code>Test-SmtpClientSubmission -From &lt;FromAddress&gt; -To &lt;RecipientAddress&gt; -UseSsl -SmtpServer smtp.contoso.com -Port 587 -UserName &lt;MailboxSmtp&gt; -ClientId 9954180a-16f4-4683-aaaaaaaaaaaa -TenantId 1da8c747-60dd-4404-8418-aaaaaaaaaaaa -ClientSecret &lt;SecureString&gt;</code></pre>
        </li>
        <li>
            <p>Add an app client secret:</p>
        </li>
    </ol>
</body>
</html>

![image](https://github.com/user-attachments/assets/b085eca6-b6da-40d2-a2ed-231c132b999d)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   
</head>
<body>
    <p>4. Azure AD - Set App Permissions</p>
    <ol>
        <li>Move to the "API permissions" section in the left tree menu.</li>
        <li>Click on "+ Add permission".</li>
        <li>Move to the tab "APIs my organization uses".</li>
        <li>Search for: "Office 365 Exchange Online".</li>
        <li>Select: "Application permissions".</li>
        <li>In the "Select permissions" search field, search for <code>SMTP.SendAsApp</code> and select it.</li>
    </ol>
    </body>
</html>

![image](https://github.com/user-attachments/assets/87b43ee4-b14b-4d16-ace5-9b71ae9ec0e3)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
</head>
<body>
     <p>5. EXO - Register Service Principal </p>
    <p>Azure AD app needs to be registered on EXO side as a Service Principal. Then, the Service Principal needs to have FullAccess permissions granted over the mailbox that will be used to send emails.</p>
    <ol>
        <li>Connect to EXO PS module.</li>
        <li>In the same PS console, connect to AzureAD PS module.</li>
        <li>Run the following script block:</li>
    </ol>
    <pre><code>
**This option has been discontinued on Azure Cmdlet migration to Graph, see the Repro lab section to follow actual recommendations.**
Change YourAppName with the correct value in the following cmdlet
$AADServicePrincipalDetails = Get-AzureADServicePrincipal -SearchString YourAppName

Make sure that only 1 app is returned here
To do this you can run see if there is only 1 entry in the following variable
$AADServicePrincipalDetails

The cmdlet below will create the SP in EXO based on the AAD AppId & the AAD ObjectId
New-ServicePrincipal -AppId $AADServicePrincipalDetails.AppId -ObjectId $AADServicePrincipalDetails.ObjectId -DisplayName "EXO Serviceprincipal for AzureAD App $($AADServicePrincipalDetails.Displayname)"

With the cmdlets below you will grant FullAccess permissions to the SP on the EXO sender mailbox
$EXOServicePrincipal = Get-ServicePrincipal -Identity "EXO Serviceprincipal for AzureAD App $($AADServicePrincipalDetails.Displayname)"
Change user@domain.com for the sender mailbox SMTP address in the following cmdlet
Add-MailboxPermission -Identity "user@domain.com" -User $EXOServicePrincipal.Identity -AccessRights FullAccess
    </code></pre>
    <p>A successful response would be something like:</p>
    <pre><code>
250 2.0.0 OK &lt;PAWPR10MB734444D94131CAA8E0151765F28DA@PAWPR10MB7344.EURPRD10.PROD.OUTLOOK.COM&gt; [Hostname=PAWPR10MB7344.EURPRD10.PROD.OUTLOOK.COM]
    </code></pre>
</body>
</html>

**Repro in Lab:**

```PowerShell
$AppID = "258fec5c-d17f-xxxxxx-1233-xxxxxxxxxxxx"
$TenantID = "e41f9eca-xxxxxxx-4204-1234-xxxxxxxxxxxxxxx"
$cliensecrer = (ConvertTo-SecureString -String "nVU8Q~XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" -AsPlainText -Force)

#********
#Create a SPN sociated to you app
#New-ServicePrincipal -AppId {Client Application ID in AAD} -ObjectId {Service principal object ID in AAD>>>> **Enterprise applications** | All applications} -DisplayName {name}
New-ServicePrincipal -AppId 258fec5c-d17f-xxxxxx-1233-xxxxxxxxxxxx -ObjectId 770cd3xxxxxxxx-40f6-xxxxxxxx-xxxxxxxx -DisplayName "SMTPClientSubmissionApp"

#Change YourAppName with the correct value in the following cmdlet
$EXOServicePrincipalDetails = Get-ServicePrincipal "SMTPClientSubmissionApp"

#Make sure that only 1 app is returned here
#To do this you can run see if there is only 1 entry in the following variable
$EXOServicePrincipalDetails

#Change user@domain.com for the sender mailbox SMTP address in the following cmdlet
Add-MailboxPermission -Identity "exouser1@contoso.com" -User $EXOServicePrincipalDetails.Identity -AccessRights FullAccess
get-MailboxPermission -Identity "exouser1@contoso.com" 

#Test
Test-SmtpClientSubmission -From EXOUser1@contoso.com -To EXOUser2@contoso.com -UseSsl -SmtpServer smtp.office365.com -Port 587 -UserName EXOUser1@contoso.com -ClientId $AppID -TenantId $TenantID -ClientSecret $cliensecrer
```

![image](https://github.com/user-attachments/assets/77c8c931-3fda-40a0-92b3-0399bee6a396)

**Inportant:**

This procedure is defined in this article:
https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/smtp-app-rbac-onboarding
However, in this article linked / related with this other one (https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac#supported-protocols) where clearly say that is supported for Graph and EWS protocol:

<img width="876" height="101" alt="image" src="https://github.com/user-attachments/assets/473e55d4-8f7d-4730-93a3-68a19dc9f4ea" />

But it's supported by SMTP as well.
And remember, when you assign permissions by RBAC / Service Principal,<p><mark> do not needed assign permissions from Azure App side.</mark></p>

<img width="226" height="146" alt="image" src="https://github.com/user-attachments/assets/390c6462-ba63-4912-b2ab-c8b8167c229e" />


<p>==========================================================<br>

**More Information:**

![image](https://github.com/user-attachments/assets/de0fe0f9-6d47-40f8-9d17-8e9f6f300301)

_For EXO:_

https://github.com/richfaj/SmtpClientDiag?tab=readme-ov-file  
https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth   >>>> not Clear
https://www.powershellgallery.com/packages/SmtpClientDiag/1.2.0.4

_For Azure (NO EntraID)_

https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/email/send-email-smtp/smtp-authentication
https://techcommunity.microsoft.com/t5/azure-communication-services/send-emails-via-smtp-relay-with-azure-communication-services/ba-p/4175396

