# Use e-mail Functions

This article describes how to use the e-mail client of abeckev-common library. 

## Overview 

To use the e-mail client you need an instance of EmailService to represent the client which sends the e-mail and an instance of EmailMessage which represents an e-mail message to send. 

## Prerequisites

### Inject EmailService to Service chain

To instantiate your instance of the EmailService class you need to provide the basic e-mail settings in form of an EmailConfiguration object. This need the following values to initiate:
* SmtpServer
* SmtpPort
* SmtpUsername
* SmtpPassword
* SecureOptions

You can serialize the EmailConfiguration from a Json config file like this:

```json
"EmailConfiguration": {
  "SmtpServer": "smtpserver",
  "SmtpPort": 465,
  "SmtpUsername": "smtpusername",
  "SmtpPassword": "smtppassword",
  "SecureOptions": "SSL/TLS/TLSlight/Auto/None"
},
```

If you put this configuration to your appsettings.json you can inject the Configuration and the EmailService like the following lines:

```csharp
// Configure Service section
// Inject e-mail config from json file
services.AddSingleton<IEmailConfiguration>(Configuration.GetSection("EmailConfiguration").Get<EmailConfiguration>());
//Inject EmailService 
services.AddTransient<IEmailService, EmailService>();
```

Now you can use the EmailService in your Service Chain

## Using Mail Service

To use the EmailService in one of your controllers you first have to create an instance of it in the creator of your class. You can do that with the following line. 





