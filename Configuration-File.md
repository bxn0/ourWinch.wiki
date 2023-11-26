## Create an appsettings.json file with the following content:
```csharp
<pre>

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
</pre>
## Descriptions:

### LogLevel: Determines the logging levels.
### AllowedHosts: Specifies the allowed hosts.
### ConnectionStrings: Contains the database connection string.
### MailJet: Contains MailJet API keys.

## Descriptions:

### GetConnectionString: Gets the database connection string.
### AddDbContext: Adds the DbContext to the DI container.
### UseSqlServer: Used for database interaction with SQL Server.
### LogTo: Sets logging settings.


## Security and Authorization
## Authentication and Authorization Mechanisms
This section covers various account management and authorization processes at Nøsted & AS.

## User Registration (Register)
The registration page allows users to sign up for the system. Users with the admin role can access this page.

<!-- Show registration page if the user has the admin role -->
<pre>
@if(isAdmin) {

}
</pre>
## Login
The login page allows users to log into the system. It includes mechanisms for username and password authentication.
<pre>
<!-- Login form -->
<form asp-action="Login" asp-controller="Account" method="post">

</form>
</pre>
## Role-Based Control (Roles Controller)
Controller containing role management pages. Accessible only by users with specific user roles.
<pre>
// Example of a method within the controller class
[Authorize(Policy = "OnlySuperAdminChecker")]
public IActionResult Index()
</pre>
## CSRF Protection

The application includes measures to protect against Cross-Site Request Forgery (CSRF) attacks. These measures involve adding unique tokens (CSRF tokens) to user sessions and requests to enhance security and prevent unauthorized requests.

For example, CSRF tokens are placed inside forms such as registration forms or login forms to ensure the security of requests.

<pre>
<form asp-controller="Account" asp-action="Register" method="post" role="form">
    <input type="hidden" asp-for="__RequestVerificationToken" />
    <button type="submit" class="btn btn-success" id="registerButton">Register</button>
</form>
</pre>
