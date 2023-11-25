We have listed the dependencies and packages used in our project to specify the essential libraries and tools needed to run the project.

## Used Dependencies

- Microsoft.AspNetCore.Identity.EntityFrame
- Microsoft.AspNetCore.Identity.UI
- Microsoft.Data.SqlClient
- Microsoft.EntityFrameworkCore.Design
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Tools
- Microsoft.EntityFrameworkCore
- Microsoft.VisualStudio.Azure.Cont
- Microsoft.VisualStudio.Web.CodeGeneration


![image-2](https://github.com/bxn0/ourWinch/assets/112567741/9f067d54-61ec-42d5-b589-06b66185b3a8)


# Installation Instructions

To start the project and install dependencies, follow the step-by-step instructions below.

## 1. Clone the Project:
bash
git clone https://github.com/username/project-name.git
cd project-name

## 2. Install Dependencies: 

dotnet restore

## 3. Install Entity Framework Tool

dotnet tool install --global dotnet-ef

## 4. Create Migrations:

dotnet ef migrations add InitialCreate
 ## 5. Update Database: 

 dotnet ef database update

## 6. Run the Project:
dotnet run
