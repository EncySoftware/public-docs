# <a id="CAMAPI_DotnetHelper_MachineInfoHelper"></a> Class MachineInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)

```csharp
public static class MachineInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineInfoHelper](CAMAPI.DotnetHelper.MachineInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineInfoHelper_GUID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> GUID\(ComWrapper<ICamApiMachineInfo\>\)

Global identifier GUID of the machine schema

```csharp
public static string GUID(this ComWrapper<ICamApiMachineInfo> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineInfoHelper_MachineCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> MachineCaption\(ComWrapper<ICamApiMachineInfo\>\)

User friendly machine name

```csharp
public static string MachineCaption(this ComWrapper<ICamApiMachineInfo> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineInfoHelper_MachineTypeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> MachineTypeName\(ComWrapper<ICamApiMachineInfo\>\)

Identifier of machine in the XML

```csharp
public static string MachineTypeName(this ComWrapper<ICamApiMachineInfo> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineInfoHelper_SchemaFilePath_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> SchemaFilePath\(ComWrapper<ICamApiMachineInfo\>\)

Path to the machine schema file

```csharp
public static string SchemaFilePath(this ComWrapper<ICamApiMachineInfo> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineInfoHelper_XMLNodeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachineInfo__"></a> XMLNodeName\(ComWrapper<ICamApiMachineInfo\>\)

ID of machine's root XML node inside schema file

```csharp
public static string XMLNodeName(this ComWrapper<ICamApiMachineInfo> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineInfo](CAMAPI.Machine.ICamApiMachineInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

