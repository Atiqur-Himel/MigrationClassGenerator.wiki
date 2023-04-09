Before using this package you need to [Settings](/Atiqur-Himel/MigrationClassGenerator/wiki/How-to-Use-this-App#settings) part ,this wiki is given Above

### Add Package into Nuget Package Manager 

 - Now add your Package settings-->**Tools**>**Manager Nuget Manage for solution**>**Settings**> **Add button** >**Name** and **source** > **Update**
 
 - `Name : Migrate`
 - `Source: https://nuget.pkg.github.com/Atiqur-Himel/index.json`
 
 ***Adding then  pop  up dialogue will come***
  - `userName - Atiqur-Himel`
  - `Password - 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`

   **or this shortcut help you **

   - ` dotnet nuget add source https://nuget.pkg.github.com/Atiqur-Himel/index.json --name Migrate --username Atiqur-Himel --password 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`
  
**This the format given below.**

   - `dotnet nuget add source https://nuget.pkg.github.com/<USERNAME>/index.json --name <NAME> --username <USERNAME> --password <PAT>`
 
 **Note:** 

 - `<USERNAME> is : Atiqur-Himel`
 - `<TOKEN> is : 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`
 - `<NAME> is AnyName`

### Add this code into csproj

    <ItemGroup>
        <DotNetCliToolReference Include="MigrationClassGenerator" Version="0.0.1" />
      </ItemGroup>


### Install Package

 - `dotnet restore`
 - `dotnet tool install --global MigrationClassGenerator`

  or 

 - `dotnet tool install -g MigrationClassGenerator --version 1.0.0`

 ### To get Final output

 - `migrate-mongo --create <classname>`

 ### Uninstall Pckage
 - `dotnet tool uninstall --global MigrationClassGenerator`
 



