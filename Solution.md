The purpose of this API is to provide a report of energy consumption by villages.    
 
**Application** 


Stack   | Details
--------- | ------
Java  | Version 8
Spring boot | Version2.1.0
Maven | Vertion 3
Rest Template | 
H2  | Embedded database
REST Assured  | Library to help test API
Swagger  | Library to documentation and test API

**B​usiness and implementation**

Process   | Details
--------- | ------
User  |  The API is public, to have access are necessary register with a valid email. The user should send the email and name, the application will send an email with the password to generate the token. 
External API  | The application access a external API to get counter detail this details contais the villages names. You can find The API counter details in : git@github.com:wanessarodnasc/coding-counter-detail.git
  