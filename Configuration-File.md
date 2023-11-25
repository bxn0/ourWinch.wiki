Create an appsettings.json file with the following content:

{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Your-Database-Connection-String"
  },
  "MailJet": {
    "ApiKey": "Your-MailJet-ApiKey",
    "SecretKey": "Your-MailJet-SecretKey"
  }
}

## Descriptions:

### LogLevel: Determines the logging levels.
### AllowedHosts: Specifies the allowed hosts.
### ConnectionStrings: Contains the database connection string.
### MailJet: Contains MailJet API keys.
