# QLNS — Personnel Management (PRN211)

A Vietnamese-language coursework Windows Forms application for maintaining personnel records. It includes employee list and detail forms, search/filter controls and spreadsheet-related operations.

## Stack and structure
- C# and Windows Forms, .NET Framework 4.7.2.
- SQL Server data access; ExcelDataReader / ExcelDataReader.DataSet NuGet references.
- `QLNS/QLNS.sln`: application solution.
- `Database/QLNS_V2.sql`: included database script.

## Local setup

Use Windows with Visual Studio/MSBuild and install the .NET Framework 4.7.2 Developer Pack. Restore NuGet dependencies. Review the supplied database script and configure a dedicated local SQL Server development database using synthetic data only.

From a Visual Studio Developer Command Prompt at the repository root:

```bat
msbuild QLNS/QLNS.sln /t:Restore /p:RestorePackagesConfig=true
msbuild QLNS/QLNS.sln /t:Build
```

## Validation (2027-01-01)

Inspected form classes, project references and database-script location. The first MSBuild attempt returned `MSB3644`. After supplying the signed Microsoft .NET Framework 4.7.2 reference assemblies, NuGet restore succeeded; the build then stopped at `MSB3091` because the Windows SDK's `AxImp.exe` for ActiveX/COM interop was unavailable. No desktop, database or spreadsheet runtime tests were performed.
