Welcome to the DO-Shop-ASP.NET-MVC wiki! Here I will be posting some issues that I came across and if you ever come across them, maybe this page can help you


## How to edit .csproj file if needed

1. Right-click on your project in solution explorer and select Unload Project
2. Right-click on the project (tagged as unavailable in solution explorer) and click "Edit yourproj.csproj". This will open up your CSPROJ file for editing.
3. After making any changes you want, save and close the file. Right-click again on the node and choose Reload Project when done.


## If you will need to add an assembly reference:

### Add to .csproj file, the missing line:

`<Reference Include="System.Core" />`

Then, according to a forums.asp.net answer, add the System.Core assembly reference in main web.config (not the one under Views):

``  <system.web>
    <compilation debug="true" targetFramework="4.7.1">``
      ``<assemblies>``
        ``<add assembly="System.Core, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" />``
        ``<add assembly="System.Data.Linq, Version=4.0.0.0, Culture=neutral, PublicKeyToken=B77A5C561934E089" />``
        ``<add assembly="System.Web.Mvc, Version=5.2.3.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />``
      ``</assemblies>``
    ``</compilation>``
    ``<httpRuntime targetFramework="4.7.1" />``
    ``<!-- ... ... -->``
  ``</system.web>``