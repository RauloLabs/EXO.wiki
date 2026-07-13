# Get started :)

## What is Viva Glint?

Microsoft Viva Glint is a people analytics and employee engagement solution that uses surveys and reporting to help organizations understand workforce sentiment and drive improvements in employee experience.

https://learn.microsoft.com/en-us/viva/glint/introduction-viva-glint

## If you're asking whether Microsoft Entra ID is the source of employee data in Viva Glint, the answer is:

Yes, in many deployments Entra ID is the authoritative source for employee identity and organizational attributes used by Viva Glint.

Viva Glint can import employee data such as:

* * Name
* * Email address
* * Manager hierarchy
* * Department
* * Location
* * Job title
* * Employee ID
* * Custom attributes

These attributes are commonly synchronized from Microsoft Entra ID (formerly Azure AD), either directly through Microsoft 365 integrations or through HR data feeds that are mapped into Viva Glint.

## Microsoft Entra ID is only one of the possible sources for employee attributes in Viva Glint.

Other common sources include:

****HR Information Systems (HRIS) such as:****

* * Workday
* * SAP SuccessFactors
* * Oracle HCM
* * ADP
* * UKG

****CSV file imports****
Organizations can manually upload employee data files containing attributes such as manager, department, location, and job title.

****Custom integrations****
Some organizations build automated integrations from internal HR or employee management systems into Viva Glint.


## If using Import CSV, must the user exist in Entra ID with the same values?

Not necessarily.

For Viva Glint CSV imports, the key requirement is usually that the employee records contain the attributes needed by Glint (for example, email address, manager hierarchy, department, location, etc.).

There are a few possible scenarios:

****1.Entra ID is used for authentication (most common)****

* * The user typically exists in Entra ID.
* * The email or unique identifier in the CSV should correspond to the user's account so that survey invitations can be delivered correctly.
* * Other attributes (department, job title, location, etc.) do not necessarily need to match Entra ID exactly because Viva Glint can use the values provided in the CSV.

****2. CSV is the authoritative source for employee attributes****

****Organizations may maintain department, manager, location, and custom fields directly in the CSV feed.****
****These values can differ from Entra ID if the organization chooses the CSV as the source of truth for reporting.****

****3.Hybrid scenario****

* * Users authenticate through Entra ID.
* * Organizational attributes come from an HR system (Workday, SAP, etc.) and are imported into Viva Glint via CSV or integration.

# Firts Inport:

<img width="800" height="381" alt="image" src="https://github.com/user-attachments/assets/12759e61-69ce-43c0-a370-4fc8107d57a4" />



