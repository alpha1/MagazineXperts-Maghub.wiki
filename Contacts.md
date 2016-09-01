To See known issues, limitations and problems regarding Contacts [Click here](https://github.com/alpha1/MagazineXperts-Maghub/issues?utf8=%E2%9C%93&q=label%3AContacts%20)

- Do not use app caps on any field, unless that is how the company name is normally written in all caps.

#Contacts 'Field' Guide
##Build in Fields
|Field             | Exposed to the user | Description                                                                  |
|------------------|---------------------|------------------------------------------------------------------------------|
|First Name        |YES                  |                                                                              |
|Middle Name       |YES                  |                                                                              |
|Last Name         |YES                  |                                                                              |
|Suffix            |YES                  |                                                                              |
|Email             |YES                  |The contact's email. If you don't you know the contact's email, the placeholder email is constructionexec @ magazinexpert's domain name. Avoid role based emails (support@, sales@, marketing@, etc). You can attempt to verify if an email address is valid, up to 100 times a day, for free with [Kickbox.io](https://kickbox.io/)  |
|Title             |YES                  | See [Titles and Roles](https://github.com/alpha1/MagazineXperts-Maghub/wiki/Job-Titles-and-Roles) for details                                                                           |
|Primary Phone     |YES                  |Direct line, not mobile unless that's their only number. For companies imported, without a phone number, the default we used was (555) 867-5309. [Formatting Guidelines](https://github.com/alpha1/MagazineXperts-Maghub/wiki/Phone-Number-Formats)                                                         |
|Workphone         |Unknown              |Main office, or department number??? [Formatting Guidelines](https://github.com/alpha1/MagazineXperts-Maghub/wiki/Phone-Number-Formats)                                             |
|Alternative Phone |Unknown              |Mobile Phone [Formatting Guidelines](https://github.com/alpha1/MagazineXperts-Maghub/wiki/Phone-Number-Formats)                                                                                       |
|Contact Owner     |                     |                                                                              |
|Prospect/Proxy Company Name|            |                                                                              |
|Lead Status       |                     |                                                                              |
|Lead Source       |                     |**Note:** _It is unacceptable to leave out the year for trade shows and events_                                                                    |



##Custom Fields ("Dynamic Attributes")
|Field                   | Exposed to the user | Description                                                         |
|------------------------|---------------------|---------------------------------------------------------------------|
|Name (Informal / Notes) |NO                   |A place to indicate the contact's prefered name, maiden name, pronunciation notes.                                                                                                 |
|Brief Bio               |NO                   |About the person. Employment history, hobbies, family, awards, and recognition. **Note:** _Do not put call or product interest notes here!_                                              |
|Description             |NO                   |**General** notes about their business related conversations, interests, etc. **Note:** _Only use this for timeless information, the results of a single call should be stored in **activity**_         |
|Purchasing Power        |Comp List Only       |A place to indicate how much purchasing power the user has. Useful to identify the members of the food chain                                                                               |
|Receive Marketing Emails|INDIRECTLY           |Should we send this user marketing emails? `(Yes | No )`. This is a work in process, aiming for general usage by Jan 2017                                                                        |

##FAQ
######Q: How do I delete a contact who is no longer at a company?  
A: Contacts cannot be deleted, but they can be deactivated. Deactivating contacts removes them from search and the contact list on the account, but leaves them accessible by direct link, or by checking the "INCLUDE INACTIVE CONTACTS IN RESULTS" option when searching contacts (Not available in Global Search).

######Q: Can I replace one contact's information with another's contact?  
A: You must never replace a contact. This does a lot of harm including:
1) Associating all the activity with the new person
2) The Maghub ID (Which is exported to things like Email Marketing), and Subscriptions, is now associated with the new contact. 
3) Information shown to the client in the client center is now associated with the new user. This could be tickets, responses, signed ordered, etc.
4) It's too easy to miss a field, leaving inaccurate information on the record.

######Q: What happens to activity when I deactivate a contact?  
A: Absolutely nothing. The activity is left alone on the contact (which can see be searched and accessed), and continues to show up on the company's activity tab.
