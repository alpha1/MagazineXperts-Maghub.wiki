To See known issues, limitations and problems regarding Companies [Click Here](https://github.com/alpha1/MagazineXperts-Maghub/issues?utf8=%E2%9C%93&q=label%3ACompanies%)

Currently there is no way to add a company without a contact. Starting with Release 4.1, a contact will be required to create a company. 
Our recommendation is that to make the first name "Marketing" and the last name "Manager".

## MagazineXperts Rules and Guidelines
- Company Names should always be the full name, should rarely be an abbreviation (Only if the company is usually known as their abbreviation - IBM, 3DR, COINS), and must never contain an abbreviation, I.E. `Company (Comp)`  Store that information in the Company Name (Informal) field.
- Company names should never be out of order, such as "Creative Group, The". Why? Because this is how the company name will show up when used in email marketing.  
- Do not use app caps on any field, unless that is how the company name is normally written in all caps. 


#Companies'Field' Guide
##Build in Fields
|Field           | Exposed to the user | Description                                                                  |
|----------------|---------------------|------------------------------------------------------------------------------|
| Company Name   | YES                 |The company name, as it should appear on any marketing materials, invoices, etc. Plain English, no out of order words, or abbreviations in addition to the name                                        |
|Publisher       |                     |                                                                              |
|Website URL     |YES                  |                                                                              |
|Company Type    |                     |Tells us what the company is and if they can place an order. Agency is special, and allows the use of agency contacts as the company contacts and on billing. Company types other than "Agency" and "Advertiser" are customer, and cannot be used as an agency.             |
|Primary Category|YES                  |

##Custom Fields ("Dynamic Attributes")
|Field               | Exposed to the user | Description                                                              |
|--------------------|---------------------|--------------------------------------------------------------------------|
|Year Founded        |NO                   |4 digit year the company was founded in                                   |
|Number of Employees |NO                   |Select the range that best describes a company's number of employees. Maps to the subscription database directly.|
|Company Phone       |NO                   |The Main phone number for a company. Useful to see if a contact's phone number is the company line, or a direct or mobile line. [Formatting Guidelines](https://github.com/alpha1/MagazineXperts-Maghub/wiki/Phone-Number-Formats)                                                                                     |


### How to Merge a Company
To merge a company, you must first deactivate the company, by clicking deactivate in the upper right half side of the company page. and then a merge button will appear in the place of the deactivate link. Click merge, and search out the company name you want to merge it with. If you need to, confirm the company by searching the company in a different tab or window, and noting the company id. When you search for the company in the megre pop up, the company id appears in parenthesis next to the company name)