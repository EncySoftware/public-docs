# <a id="CAMAPI_MachiningToolsImportHelper_MTIMachiningToolsImportHelper"></a> Class MTIMachiningToolsImportHelper

Namespace: [CAMAPI.MachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.md)  
Assembly: STMachiningToolsImportHelper.dll  

```csharp
public static class MTIMachiningToolsImportHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MTIMachiningToolsImportHelper](CAMAPI.MachiningToolsImportHelper.MTIMachiningToolsImportHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Fields

### <a id="CAMAPI_MachiningToolsImportHelper_MTIMachiningToolsImportHelper_DllName"></a> DllName

```csharp
public static string DllName
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_MachiningToolsImportHelper_MTIMachiningToolsImportHelper_CreateImporter_System_String_"></a> CreateImporter\(string\)

```csharp
public static IMTI_MachiningToolsImportLibrary CreateImporter(string pathToMachinigToolsImportDll)
```

#### Parameters

`pathToMachinigToolsImportDll` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IMTI\_MachiningToolsImportLibrary](MachinigToolsImportTypes.IMTI_MachiningToolsImportLibrary.md)

### <a id="CAMAPI_MachiningToolsImportHelper_MTIMachiningToolsImportHelper_FinalizeImporter"></a> FinalizeImporter\(\)

```csharp
public static void FinalizeImporter()
```

