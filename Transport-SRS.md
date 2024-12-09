<p>==========================================================<br><strong>Disclaimer:</strong><br>The content presented in this wiki is derived from Microsoft's public documentation and is intended solely for the purpose of assisting others in understanding complex scenarios. While we strive to ensure the accuracy and relevance of the information, there are no guarantees or warranties regarding its completeness or applicability to specific situations. The information is provided "as is" and is meant to serve as a helpful resource, not as a definitive guide. Users are encouraged to consult official Microsoft documentation and other authoritative sources for comprehensive guidance.<br>==========================================================</p>



# What's mean Sender Rewriting Scheme (SRS)???
The Sender Rewriting Scheme (SRS) is a feature in Microsoft Exchange Online designed to address issues with email forwarding and the Sender Policy Framework (SPF). Here's a brief overview of how it works:

**Purpose:**<p>SRS rewrites the <mark> P1 From address (Envelope From address)</mark> of emails that are forwarded externally. This helps ensure that forwarded emails pass SPF checks at their final destination1.</p>

**Scenarios:** SRS is applied in various forwarding scenarios, such as:

SMTP forwarding
Mailbox rule redirection
Mail flow rule redirection
Forwarding to external members of groups or distribution lists1.
Changes: Starting from August 2023, all forwarding methods in Exchange Online use SRS to rewrite messages instead of the forwarding mailbox address2.

Benefits: By rewriting the P1 From address, SRS helps prevent issues where forwarded messages might be rejected due to failing SPF checks1.

## What's mean SPF???
![image](https://github.com/user-attachments/assets/2cf490dd-19a9-46b1-9b3b-705f7c198d52)

SPF stands for S**ender Policy Framework**. It's an email authentication method used to prevent spammers from sending messages on behalf of your domain. In the context of Microsoft Exchange, SPF helps validate the source of incoming emails to ensure they are from authorized servers.

Here's how it works:

SPF Record: You create an SPF record in your domain's DNS settings. This record lists the IP addresses or hostnames of servers that are allowed to send email on behalf of your domain.
Email Verification: When an email is received, the receiving server checks the SPF record to verify that the email comes from an authorized server. If the email fails this check, it can be marked as spam or rejected.
This helps protect against email spoofing and phishing attacks by ensuring that only legitimate servers can send emails from your domain123.

### How we can check this?
![image](https://github.com/user-attachments/assets/1b365ce4-fafb-4eae-9a54-0595d9ca0d55)

<p>Here all dethe details:<br>https://learn.microsoft.com/en-us/defender-office-365/email-authentication-spf-configure </p>

Also you have some generator exampled here:
https://mxtoolbox.com/SPFRecordGenerator.aspx





