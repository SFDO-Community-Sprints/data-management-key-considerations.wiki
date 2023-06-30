This is an article outlining some of the key areas important for non-profit organisations to consider for data quality and management. Each are should be considered within the context of your organisation, data strategy, culture and aims.

# 1. Standardisation and Alignment of Data Sources
### Ensure data sources are credible and reliable
### Multiple data sources may require mapping and transformation steps to ensure a clean input into system. This includes both legacy and live data sets. 
### Consider creating a data mapping template,  for example using Lookup tables, to create a more efficient data migration process of legacy data
### Data Loader / Work Bench are useful tools for migrating legacy data

# 2. Data Input Cleanliness
### You may want to create data validation rules to reduce data input errors (i.e. "Email address must contain @")
### Consider using mandatory fields and reduce free text fields to reduce 'noise'
### Consider using duplication rules to avoid duplications in the system - Cloudingo is a useful tool to manage duplicates

# 3. GDPR 
### Consult your organisations Data Protection Officer to ensure appropriate GDPR processes are in place
### Ensure data consent has been considered, this may look different in different areas of data capture or in different departments within your organisation dependant on the needs and uses of data
### Many organisations prefer UK based cloud service providers, explore your organisations preferences

# 4. Testing In Sandbox
### For any new steps, new data processes, testing of anything, it is beneficial to test in Salesforce Sandbox prior to moving into Production

# 5. Data Ownership
### It is important to consider the ownership of data (it may be your philosophy that the data inputter is the owner and takes responsibility)
### Within the system, the wrong contact owner can create issues form an editing point of view. Consider sharing rules within this.

# 6. Licences and Users
### You may want to consider establishing a process with HR to keep up to date with staffing changes and how this reflects licenses within Salesforce to reduce wasted licences and cost

# 7. Access / Permissions
### A useful method to keep a clean data system is to create appropriate access and permission sets, giving users access to only the levels they require

# 8. Auditing and Quality Assurance of Data
### It is really important to establish effective quality assurance processes to maintain data accuracy and robustness. This should be a key consideration within your data strategy
### There are various methods and tools you could adopt to quality assure your data:
a) Regular Reporting 
b) Use of ISV Apps
c) Appropriate staff training
d) Use of data loader to export data, correct mistakes, and re-import back into the system
e) Regular auditing of unused fields 

# 9. Data Back Up
### Establish a system/processes to ensure your data is backed up to reduce the impact of data loss

# 10. An Effective Data Strategy
### Crucial to maintaining an effective data system and to generate impactful and reliable data is your overarching data strategy. Included within this are the key roles and responsibilities of those inputting, organising and managing, and using and benefiting from your data.

# Some Useful Tools for Data Quality and Management:**

Data Management Best Practice Guide - https://help.salesforce.com/s/articleView?id=000393223&type=1 
Manage Duplicate Records - https://help.salesforce.com/s/articleView?id=sf.managing_duplicates_overview.htm&type=5
Duplicate Rules - https://help.salesforce.com/s/articleView?id=sf.duplicate_rules_overview.htm&type=5
https://www.youtube.com/watch?v=GKq1i9YpqPQ
Generating a Screen Flow - https://docs.google.com/document/d/1ovRHO8z7PTcLOD9MmVm-dJixSKE9l40on_QiksMZyQk/edit?usp=sharing
https://www.salesforce.org/nonprofit/solutions/nonprofit-operations/
Data quality trailhead module - https://trailhead.salesforce.com/content/learn/modules/data_quality
Data quality blog - https://www.salesforce.org/blog/data-quality-process/
How Admins can improve data quality - https://www.youtube.com/watch?v=wAXQogwg0eA
Managing Duplicates - https://www.youtube.com/watch?v=aBi0uMvc__I
Best practice for data governance & stewardship - https://www.salesforce.com/video/1779731/


