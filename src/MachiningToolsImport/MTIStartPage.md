# Machining Tools Import API

This section describes the CAMAPI methods that allow you to import machining tools into the application tool libraries. This api allows you to create turning and milling tools, custom axial tools, cutting tool libraries. 
Before using this api, you need to make sure that the following dll libraries are available:
- Bin64\MachinigToolsImport.dll;
- Bin64\MachinigToolsImportTypes.dll;
- Bin64\STMachiningToolsImportHelper.dll.

The first two names are spelled `Machinig` without the second "n". This is the published file name; load the files exactly by it.

For a complete understanding the principle of forming cutting tools, creting a new tool library or open an existing one, it is recommended to study the documentation on working with [Machining tool features](https://docs.encycam.com/ENCY/3/en/38.html).

## System requirements:
- OS Windows 10 or higher;
- .NET 10.0 SDK or higher;

## Helpful links:
- [GitHub: Machining tool import API examples](https://github.com/EncySoftware/cam-api-examples/tree/v3/main/MachiningTools);

## Continue to read:
- [Preparing the machining tools import api environment](PrepEnvPage.md)

