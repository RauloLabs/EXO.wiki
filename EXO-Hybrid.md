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

<h2>Prerequisites for Hybrid Deployment</h2>

![image](https://github.com/user-attachments/assets/384fd3d8-e7de-4b74-b6f2-3b7688f2f390)

<h3>On-Premises Exchange Organization</h3>
<ul>
  <li><strong>Exchange Server Version</strong>: The version of Exchange you have installed determines the hybrid deployment version you can install. Typically, you should configure the newest hybrid deployment version supported in your organization.</li>
  <li><strong>Latest Updates</strong>: Ensure your Exchange servers have the latest Cumulative Update (CU) or Update Rollup (RU) installed.</li>
  <li><strong>Server Roles</strong>: Depending on your Exchange version, you need specific server roles installed:
    <ul>
      <li><strong>Exchange 2016 and newer</strong>: At least one Mailbox server.</li>
      <li><strong>Exchange 2013</strong>: At least one instance of Mailbox and Client Access server roles.</li>
      <li><strong>Exchange 2010</strong>: At least one instance of Mailbox, Hub Transport, and Client Access server roles.</li>
    </ul>
  </li>
</ul>

<h3>Certificates</h3>
<ul>
  <li><strong>SSL Certificates</strong>: You need a valid SSL certificate from a trusted Certificate Authority (CA) installed on your on-premises Exchange servers.</li>
</ul>

<h3>Network Configuration</h3>
<ul>
  <li><strong>Firewall Rules</strong>: Configure your firewall to allow traffic between your on-premises Exchange servers and Exchange Online.</li>
  <li><strong>DNS Records</strong>: Update DNS records to support mail flow and Autodiscover services.</li>
</ul>

<h3>Microsoft 365 or Office 365 Requirements</h3>
<ul>
  <li><strong>Subscription</strong>: Ensure you have the appropriate Microsoft 365 or Office 365 subscription that includes Exchange Online.</li>
</ul>

<h3>Additional Considerations</h3>
<ul>
  <li><strong>Hybrid Configuration Wizard</strong>: Use the Hybrid Configuration wizard to configure the hybrid deployment.</li>
  <li><strong>Active Directory</strong>: Ensure your Active Directory environment is properly configured and synchronized with Azure AD.</li>
</ul>

Reff: https://learn.microsoft.com/en-us/exchange/hybrid-deployment-prerequisites

what is the supported version on HCW relatred with wondows:
https://learn.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix?view=exchserver-2019 



