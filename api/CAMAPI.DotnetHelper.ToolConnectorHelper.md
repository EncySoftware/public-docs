# <a id="CAMAPI_DotnetHelper_ToolConnectorHelper"></a> Class ToolConnectorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiToolConnector](CAMAPI.Machine.ICamApiToolConnector.md)

```csharp
public static class ToolConnectorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ToolConnectorHelper](CAMAPI.DotnetHelper.ToolConnectorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ToolConnectorHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiToolConnector__"></a> Id\(ComWrapper<ICamApiToolConnector\>\)

Index of the tool connector

```csharp
public static string Id(this ComWrapper<ICamApiToolConnector> toolConnectorCom)
```

#### Parameters

`toolConnectorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolConnector](CAMAPI.Machine.ICamApiToolConnector.md)\>

Tool connector

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ToolConnectorHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiToolConnector__"></a> Name\(ComWrapper<ICamApiToolConnector\>\)

Non-unique name of the tool connector

```csharp
public static string Name(this ComWrapper<ICamApiToolConnector> toolConnectorCom)
```

#### Parameters

`toolConnectorCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolConnector](CAMAPI.Machine.ICamApiToolConnector.md)\>

Tool connector

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

