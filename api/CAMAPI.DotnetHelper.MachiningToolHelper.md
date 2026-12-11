# <a id="CAMAPI_DotnetHelper_MachiningToolHelper"></a> Class MachiningToolHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)

```csharp
public static class MachiningToolHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachiningToolHelper](CAMAPI.DotnetHelper.MachiningToolHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachiningToolHelper_AssemblyItemsJSON_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningTool__"></a> AssemblyItemsJSON\(ComWrapper<ICamApiMachiningTool\>\)

JSON description of the items inside the tool assembly

```csharp
public static string AssemblyItemsJSON(this ComWrapper<ICamApiMachiningTool> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolHelper_Notes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningTool__"></a> Notes\(ComWrapper<ICamApiMachiningTool\>\)

User notes for the tool

```csharp
public static string Notes(this ComWrapper<ICamApiMachiningTool> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolHelper_SetNotes_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningTool__System_String_"></a> SetNotes\(ComWrapper<ICamApiMachiningTool\>, string\)

Set user notes for the tool

```csharp
public static void SetNotes(this ComWrapper<ICamApiMachiningTool> toolCom, string value)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolHelper_ToolName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Tools_ICamApiMachiningTool__"></a> ToolName\(ComWrapper<ICamApiMachiningTool\>\)

Name of the tool visible to user

```csharp
public static string ToolName(this ComWrapper<ICamApiMachiningTool> toolCom)
```

#### Parameters

`toolCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

