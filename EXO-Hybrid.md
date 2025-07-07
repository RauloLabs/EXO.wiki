# What's means hybird?

<p>In the context of Exchange Server, a hybrid deployment refers to a configuration that combines on-premises Exchange servers with Exchange Online in Microsoft 365 or Office 365. <mark>This setup allows organizations to extend their existing on-premises Exchange environment to the cloud</mark>, providing a seamless experience for users and administrators.</p>

![image](https://github.com/user-attachments/assets/1c80a8ad-6ff4-496f-8a4d-cdb7fc410c0b)


### Key Benefits of Hybrid Deployments:

<ul>
  <li>Seamless User Experience: Users can access their mailboxes and calendars from both on-premises and cloud environments without noticing any difference.</li>
  <li>Centralized Management: Administrators can manage both on-premises and cloud mailboxes from a single interface.</li>
  <li>Flexibility: Organizations can move mailboxes to the cloud at their own pace, allowing for a gradual transition.</li>
  <li>Enhanced Security: Secure mail routing and unified policies across both environments.</li>
</ul>

Reff: https://learn.microsoft.com/en-us/exchange/exchange-hybrid

![image](https://github.com/user-attachments/assets/384fd3d8-e7de-4b74-b6f2-3b7688f2f390)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <h1>Hybrid Deployment Prerequisites</h1>
    <ul>
        <li><strong>On-premises Exchange Organization:</strong> The version of Exchange installed determines the hybrid deployment version you can install. Typically, you should configure the newest hybrid deployment version supported in your organization.</li>
        <li><strong>Exchange Server Releases:</strong> Hybrid deployments require the latest Cumulative Update (CU) or Update Rollup (RU) for your version of Exchange. The immediately previous release is also supported.</li>
        <li><strong>Exchange Server Roles:</strong> The required server roles depend on the version of Exchange installed. For Exchange 2016 and newer, at least one Mailbox server is needed. For Exchange 2013, both Mailbox and Client Access server roles are required. Exchange 2010 requires Mailbox, Hub Transport, and Client Access server roles.</li>
        <li><strong>Edge Transport Servers:</strong> Hybrid deployments support Exchange servers running the Edge Transport server role, which should be deployed in a perimeter network.</li>
    </ul>
    <p>For more details, visit the <a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment-prerequisites">official documentation</a>.</p>
</body>
</html>

 <h1>HCW, Showtime!!!</h1>

![image](https://github.com/user-attachments/assets/ae33e18e-41d8-4068-aed3-e5be750a328b)


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <h2>1.Permissions</h2>
    <p><strong>What permissions do I need to run the Exchange Hybrid Configuration Wizard?</strong></p>
    <p>To run the Exchange Hybrid Configuration Wizard (HCW), you'll need specific permissions for both your on-premises Exchange environment and Exchange Online:</p>
    <h3>On-premises Exchange:</h3>
    <p>The account must be a member of the Organization Management role group.</p>
    <h3>Exchange Online:</h3>
    <p>Global admin permissions are required if you're configuring Exchange hybrid for the first time.</p>
    <p>These permissions ensure that the HCW can access and configure both environments properly. If you need more detailed information, you can check out the Microsoft documentation.</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-configuration-wizard">Read more</a></p>
    <h2>2.Roles EXOP</h2>
    <p><strong>In which Exchange role server must I run HCW?</strong></p>
    <p>It is not defined. You should run the Hybrid Configuration Wizard (HCW) on a server with the Mailbox role. For Exchange 2016 and newer versions, this is the only required role. If you're using Exchange 2013, ensure the server has both the Mailbox and Client Access roles, but the wizard could be executed in a Windows Join domain.</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment-prerequisites">Read more</a></p>
    <h2>3.PowerShell</h2>
    <p><strong>Is it possible to see all PowerShell commands that HCW runs?</strong></p>
    <p>Yes, all documented here:</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-configuration-wizard-choose-configuration-feature">Read more</a></p>
    <h2>4.Download</h2>
    <p><strong>From where can we download the HCW?</strong></p>
    <p><a href="https://aka.ms/hybridwizard">Download here</a></p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment/deploy-hybrid#use-the-exchange-admin-center-and-hybrid-configuration-wizard-to-create-a-full-classic-hybrid-deployment">Read more</a></p>
    <h2>5.Network</h2>
    <p><strong>Which port must I open before running HCW?</strong></p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment-prerequisites#hybrid-deployment-protocols-ports-and-endpoints">Read more</a></p>
    <p>You need to configure the following protocols, ports, and connection endpoints in the firewall that protects your on-premises organization as described in the following table.</p>
<p>The related Microsoft 365 and Office 365 endpoints are vast, ever-changing, and aren't listed here. Instead, see the sections Exchange Online and Microsoft 365 Common and Office Online in <mark>[Microsoft 365 and Office 365 URLs and IP address ranges](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges)</mark> to identify the endpoints for each port listed here.</p>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   </head>
<body>
    <h2>6. HCW version????</h2>

![image](https://github.com/user-attachments/assets/b7fcd0a2-cb44-433e-b003-bd4e2e166a5a)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    <h2>7.HCW Minimal and Full Configurations</h2>
    <h3>Minimal Hybrid Configuration</h3>
    <p><strong>Purpose:</strong> Primarily for mailbox migration and basic administration.</p>
    <p><strong>Features:</strong> Excludes secure email configurations and Exchange Federation features like free/busy information.</p>
    <p><strong>Setup:</strong> Simpler and faster to set up, suitable for organizations that only need basic hybrid functionality.</p>
    <p><a href="https://techcommunity.microsoft.com/blog/exchange/hcw-improvement-the-minimal-hybrid-configuration-option/605072">Read more</a></p>
    <h3>Full Hybrid Configuration</h3>
    <p><strong>Purpose:</strong> Provides a more comprehensive integration between on-premises Exchange and Exchange Online.</p>
    <p><strong>Features:</strong> Includes secure email configurations, Exchange Federation features, cross-premises mail tips, and multi-mailbox search.</p>
    <p><strong>Setup:</strong> More complex and time-consuming, but offers a richer set of features for long-term coexistence.</p>
    <p>Choosing between the two depends on your organization's needs. If you only need to migrate mailboxes and perform basic administration, Minimal Hybrid might be sufficient. For a more integrated experience with additional features.</p>
<p>Full Hybrid is the way to go <mark>(See the comparation table >>> important)</mark>.</p>
<p>Hybrid Modern Authentication?????</p>
<p>Hybrid Modern Authentication (HMA) in Microsoft Exchange Server is a feature that allows users to access mailboxes, which are hosted on-premises, by using authorization tokens obtained from the cloud.
HMA enables Outlook to obtain Access and Refresh OAuth tokens from Microsoft Entra ID, either directly for password hash sync or Pass-Through Auth identities, or from their own Secure Token Service (STS) for federated identities.</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-configuration-wizard-options">Read more, see the comparation table!!!</a></p>
</body>
</html>

<p>Aditional steps for HMA >>> <mark>(Important)</mark>.</p>

![image](https://github.com/user-attachments/assets/e7d49660-a9b7-435e-ae39-1611f9732103)

<p>The Hybrid Configuration Wizard provides the foundational components to prepare the environment for Hybrid Modern Authentication. <b><mark>The additional steps</mark> needed to complete the process for Hybrid Modern Authentication are located here:</b></p>
 <p><a href="https://learn.microsoft.com/en-us/microsoft-365/enterprise/configure-exchange-server-for-hybrid-modern-authentication?view=o365-worldwide">Read more, How to configure Exchange Server on-premises to use Hybrid Modern Authentication!!!</a></p>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <h2>8.HCW Classic or Modern?????</h2>
    <p>Your organization is planning to migrate to Exchange Online but wants to maintain some on-premises Exchange servers for specific workloads.</p>
    <h3>Classic Hybrid Configuration:</h3>
    <p><strong>Example Use Case:</strong> You need comprehensive integration with features like cross-premises mail tips, multi-mailbox search, and secure email configurations.</p>
    <p><strong>Setup:</strong> You opt for Full Hybrid Configuration to ensure all these features are available. This requires more manual setup and management but provides a richer set of functionalities.</p>
    <h3>Modern Hybrid Configuration:</h3>
    <p><strong>Example Use Case:</strong> You want a simpler setup process with essential hybrid features, focusing on mailbox migration and basic administration.</p>
    <p><strong>Setup:</strong> You choose Minimal Hybrid Configuration using the Hybrid Agent, which streamlines the setup process and reduces complexity. This is ideal for organizations that need basic hybrid functionality without extensive manual configuration.</p>
    <p>In summary, if your organization needs a full-featured hybrid environment with extensive integration, Classic Hybrid Configuration is the way to go. If you prefer a simpler setup with essential features, Modern Hybrid Configuration is more suitable.</p>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <h2>9.Is there a log??</h2>
    <p>Yes, hosted on <mark>%UserProfile%\AppData\Roaming\Microsoft\Exchange Hybrid Configuration.</mark></p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/hybrid-configuration-wizard#hybrid-deployment-configuration-changes">Read more</a></p>
    <p>When you press F12 in the HCW, several Diagnostic Tools appear, including an option to connect to Exchange Online PowerShell. This is an old option that uses RPS, but it has not yet been removed from the HCW. We plan on removing it in a later update.</p>
</body>
</html>

![image](https://github.com/user-attachments/assets/6c5d6957-97cc-459a-91b6-8935950b87d5)

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
<body>
    <h2>9.1WOW!!! What's means Choose Exchange Hybrid Configuration???????????????????</h2>

 <p>During a rerun of the HCW, administrators don't require many first-time configurations that HCW does. HCW doesn't allow skipping of any configurations, which resets many custom configurations done after previous HCW run. This behavior sometimes leads to a bad Exchange Server hybrid configuration state. <mark>You can skip many of the steps</mark>, which are not needed for existing hybrid configurations by using the newly introduced Choose Exchange Hybrid Configuration feature. </p>

![image](https://github.com/user-attachments/assets/c7766898-91cd-4b97-93ed-7972af94bccc)

<p><a href="https://learn.microsoft.com/en-us/Exchange/hybrid-configuration-wizard-choose-configuration-feature">Choose Exchange Hybrid Configuration</a></p>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
 </head>
<body>
    <h2>10.Do I need a valid certificate?</h2>
    <p>Yes and public. You cannot use a private certificate for the Hybrid Configuration Wizard (HCW) in an Exchange hybrid deployment. The HCW requires a certificate issued by a trusted third-party Certificate Authority (CA) to ensure secure communication between your on-premises Exchange environment and Exchange Online.</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/certificate-requirements">Read more</a></p>
    <h2>11.Is it possible to set an Inbound connector in O365 during the HCW setup?</h2>
    <p>No, and this could generate tenant attribution issues:</p>
    <p>Using an inbound connector based on IP address during the Hybrid Configuration Wizard (HCW) setup can potentially cause tenant attribution issues. This happens when the IP address or certificate used by your on-premises server matches that of another tenant's inbound connector.</p>
    <h3>Tenant Attribution Issues</h3>
    <ul>
        <li>Relay Access Denied: You might encounter errors like "550 5.7.64 TenantAttribution; Relay Access Denied SMTP".</li>
        <li>Misattribution: Emails could be attributed to the wrong tenant if another tenant has an inbound connector with the same IP address or certificate.</li>
    </ul>
    <h3>Resolution Steps</h3>
    <ul>
        <li>Rerun HCW: Update the inbound connector to ensure it correctly matches your on-premises server.</li>
        <li>Verify Configuration: Ensure the IP address or certificate specified in the inbound connector is unique to your tenant.</li>
        <li>Check Logs: Enable logging on the send connector to verify the correct IP address or certificate is being used.</li>
    </ul>
    <p><a href="https://techcommunity.microsoft.com/blog/exchange/demystifying-and-troubleshooting-hybrid-mail-flow-when-is-a-message-internal/1420838">Read more</a></p>
    <h2>12.What is the supported version on HCW related with Windows?</h2>
    <p>It is related to the EXOP OS version, as we can see HCW is possible to run in a W10.</p>
    <p><a href="https://learn.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix?view=exchserver-2019">Read more</a></p>
</body>
</html>

![image](https://github.com/user-attachments/assets/6a9ed503-f355-4ad2-8ead-403085bd5208)


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   </head>
<body>
    <h2>13. Hybrid Agent??????</h2>
    <p>The Hybrid Agent removes some of the challenges you might face when you configure an Exchange Hybrid environment. The Agent, which is built on the same technology as the Microsoft Entra Application Proxy, removes some of the configuration requirements for Hybrid. For example:</p>
    <ul>
        <li>External DNS entries.</li>
        <li>Certificate updates.</li>
        <li>Inbound network connections through your firewall to enable Exchange hybrid features.</li>
    </ul>
    <p>The Hybrid Agent supports Free/Busy sharing and mailbox migrations, directory synchronization, and other hybrid features.</p>
    <a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment/hybrid-agent">Learn more</a>
</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Troubleshooting HCW</title>
</head>
<body>
    <h2>14. Troubleshooting HCW</h2>
    <p>In some scenarios, when run HCW in a Non new environment, the hybrid connector creation could be prompt this waning:</p>
</body>
</html>

![image](https://github.com/user-attachments/assets/df9327a8-4363-4663-b640-d46e1c760780)

<!DOCTYPE html>
<html>
<head>
</head>
<body>
    <p>You can set this manually or check the configuration following this document, <mark>or run again HCW, the second time the wizard will found the connector and won't failed:</mark></p>
    <p>Configure OAuth authentication between Exchange and Exchange Online organizations.</p>
    <a href="https://learn.microsoft.com/en-us/exchange/configure-oauth-authentication-between-exchange-and-exchange-online-organizations-exchange-2013-help?redirectedfrom=MSDN">https://learn.microsoft.com/en-us/exchange/configure-oauth-authentication-between-exchange-and-exchange-online-organizations-exchange-2013-help?redirectedfrom=MSDN</a>
</body>
</html>
 <h2>15.Intra Organization Connector (IOC)?????? </h2>
<p>Intra-Organizational connectors enable features and services between divisions in your Exchange organization. It allows for the expansion of organizational boundaries for features and services across different hosts and network boundaries, such as between Active Directory forests, between on-premises and cloud-based organizations, or between tenants hosted in the same or different datacenters.</p>

 <a href="https://techcommunity.microsoft.com/blog/exchange/demystifying-hybrid-freebusy-what-are-the-moving-parts/607704">demystifying-hybrid-freebusy-what-are-the-moving-parts/607704</a>

![image](https://github.com/user-attachments/assets/6bac7794-6d07-4384-a9f6-5d359d65a6f9)

 <h3> Federation >>> But do the free busy Outlook or OWA queries services do not use federation to validate the user when two mailboxes are in different locations? Like on-prem and online? </h3>

<h3>How Free/Busy Lookups Work in Hybrid</h3>
<p>When a user in Exchange Online tries to view the calendar availability (Free/Busy) of a user in Exchange on-premises, or vice versa, the request flows through <mark>Exchange Web Services (EWS) or REST APIs</mark>, depending on the version and configuration.</p>

![image](https://github.com/user-attachments/assets/b2204277-5460-43ec-bc13-375e126f7007)

![image](https://github.com/user-attachments/assets/e3147c38-464b-4d42-9269-c9441714ec7b)

![image](https://github.com/user-attachments/assets/9c36e612-54b3-49a9-a508-0f97c57c543f)

<a href="https://learn.microsoft.com/en-us/exchange/shared-free-busy">Shared free/busy in Exchange hybrid deployments</a>

<!-- Free bussy -->




<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   </head>
<body>
    <h1>Trust Relationship and Schedule Free Busy >> <mark><i><u>the spider web</u></i></mark</h1>
    <p>In a hybrid Exchange environment, "schedule free/busy" refers to the ability to share calendar availability information between users in an on-premises Exchange organization and users in Exchange Online. This feature allows users in both environments to view each other's calendars as if they were part of the same organization, making scheduling meetings and resources more efficient.</p>
    <h2>Key Components for Free/Busy Sharing in Hybrid Environments</h2>
    <h3>Federation Trust:</h3>
    <p>A federation trust is established between the on-premises Exchange organization and Microsoft Entra ID (formerly Azure AD). This trust acts as a broker to exchange free/busy information between the two environments.</p>
    <p>The <mark>Hybrid Configuration wizard</mark> automatically checks for an existing federation trust and creates one if necessary.</p>
    <h3>Organization Relationships:</h3>
    <p>Organization relationships define the level of free/busy information shared between the on-premises Exchange and Exchange Online organizations.</p>
    <p>These relationships are configured automatically by the <mark>Hybrid Configuration wizard</mark>, but can be manually adjusted to change the access level of shared information.</p>
    <h2>Benefits of Free/Busy Sharing</h2>
    <ul>
        <li><strong>Improved Scheduling:</strong> Users can view each other's availability, making it easier to schedule meetings and resources.</li>
        <li><strong>Seamless Integration:</strong> The <mark>hybrid setup</mark> ensures that users in both environments can interact as if they were in the same physical organization.</li>
    </ul>
    <h2>Troubleshooting Free/Busy Issues</h2>
    <p>If there are issues with free/busy sharing, Microsoft provides a detailed troubleshooting guide. Common issues include:</p>
    <ul>
        <li>Cloud users unable to see on-premises users' free/busy information.</li>
        <li>On-premises users unable to see cloud users' free/busy information.</li>
    </ul>
    <p>The troubleshooting process involves verifying Autodiscover resolution, checking firewall settings, and ensuring proper configuration of federation trusts and organization relationships.</p>
    <p>Personally, the best document included ice example and code error is this following one and do not make sense enter in deep details in my document, just let's read this following one:</p>
    <ul>
        <li><a href="https://techcommunity.microsoft.com/blog/exchange/demystifying-hybrid-freebusy-finding-errors-and-troubleshooting/607727">Demystifying Hybrid Free/Busy: Finding Errors and Troubleshooting</a></li>
        <li><a href="https://learn.microsoft.com/en-us/exchange/troubleshoot/calendars/troubleshoot-freebusy-issues-in-exchange-hybrid">Troubleshoot Free/Busy Issues in Exchange Hybrid</a></li>
    </ul>
    <p>We have the Troubleshooter script as well:</p>
    <ul>
        <li><a href="https://microsoft.github.io/CSS-Exchange/Diagnostics/FreeBusyChecker/FreeBusyChecker/">FreeBusyChecker</a></li>
    </ul>
</body>
</html>

![image](https://github.com/user-attachments/assets/2277d27c-6a57-4af3-a19e-b434915437fb)

<body>
    <h2>1.Troubleshooting Schedule Free busy:</h2>
    <p>In the most common scenario the problem is Network connection, keep in mind previous point (5.Network).
       Just to emulate a problem, I've close the network connection with my On-prem server.
        On a fiddler trace or HAR, we can filter for the user that we're trying the get the availability (in my case Onprem01@contoso.com):</p>
 <p>On below image, we can see calendar call and <mark>return a http200 request</mark>with a valid Bearer Toke, _however _there is a message error: </p>
<body>

![image](https://github.com/user-attachments/assets/f77fa7b4-f095-4408-94a7-c8bc3e4397c3)

![image](https://github.com/user-attachments/assets/26257035-318f-490a-9edd-7c506d2f4f48)

<h3>Now, let's open the FW ports and Ips:</h3>

![image](https://github.com/user-attachments/assets/d6667c89-3252-427e-bf2a-5d2c9f42ea70)

![image](https://github.com/user-attachments/assets/c46fc6cf-8d22-43a6-84f4-fcd010529e31)

<p>Now we cann se the availability and from fiddler trace and OWA: </p>

![image](https://github.com/user-attachments/assets/6f5f668a-48c4-403b-b3e6-e680b3a82062)


<h1>📘 Relationship Between MC676299, EWS Deprecation, and Hybrid Deployments</h1>

![image](https://github.com/user-attachments/assets/06c9c463-c376-4b40-8753-733c9749f725)


<h2>🔗 Is There a Direct Relationship?</h2>

<p>Yes. Based on the official Microsoft communication 
<a href="https://learn.microsoft.com/en-us/exchange/hybrid-deployment/deploy-dedicated-hybrid-app" target="_blank">
MC676299: (Updated) Retirement of Exchangestrong>Key Point:</strong><br>
 
</blockquote>

_Exchange Server, used in a hybrid configuration, is affected by this change as it uses the shared Service Principal from Exchange Online (first-party). To accommodate this change, <mark>Exchange Server replaces EWS API calls with REST-based Graph API calls in hybrid scenarios later this year</mark>. This design change involves multiple steps, with the first step being the use of a separate application in Microsoft Entra ID instead of the shared Service Principal._

<h3>🔄 What’s Changing?</h3>
<ul>
  <li>Exchange Server will replace EWS API calls with REST-based Graph API calls in hybrid scenarios.</li>
  <li>This transition is expected to occur later this year.</li>
  <li>The first step involves using a <strong>dedicated application in Microsoft Entra ID</strong> instead of the shared Service Principal.</li>
</ul>

<hr>

<h2>📅 When and How?</h2>

![image](https://github.com/user-attachments/assets/2b0322c1-bd53-4696-8427-1d99ecf6a1c8)

<p>For a detailed explanation of the timeline and available options, refer to this blog post:</p>
<p>
  👉 <a href="https://techcommunity.microsoft.com/blog/exchange/exchange-server-security-changes-for-hybrid-deployments/4396833" target="_blank">
  Exchange Server Security Changes for Hybridct of the EWS deprecation.</p>

<hr>

<h2>🧪 Script Execution Example</h2>

<p>The scrip Automatically will ask for Tenant user’s admin and create the application:</p>

![image](https://github.com/user-attachments/assets/f6b223b9-eefa-4ea2-b82f-20a1d45b3f2c)

<p>This process leave a <mark>log</mark> in the same script folder location:</p>


<h3>🔐 Registered App in Azure</h3>
<p>Details about the registered application in Microsoft Entra ID (formerly Azure AD) used for hybrid scenarios are provided in the Microsoft documentation.</p>

![image](https://github.com/user-attachments/assets/847fad80-5ae6-4b5d-946c-eba538c24385)


<h3>📊 Sign-In Logs</h3>
<p>You can verify the app’s usage through sign-in logs, which confirm that the application is actively being used in your environment.</p>

![image](https://github.com/user-attachments/assets/cd37ace4-47f4-4efa-bc9c-09a0f64b6b51)

