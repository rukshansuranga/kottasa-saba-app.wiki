run migration

dotnet ef migrations add InitialCreate
dotnet ef database update

seed data

otnet run /seed --project 'src/IdentityService/IdentityService.csproj'

