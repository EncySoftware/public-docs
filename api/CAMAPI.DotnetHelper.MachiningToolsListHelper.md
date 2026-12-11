# <a id="CAMAPI_DotnetHelper_MachiningToolsListHelper"></a> Class MachiningToolsListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)

```csharp
public static class MachiningToolsListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachiningToolsListHelper](CAMAPI.DotnetHelper.MachiningToolsListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachiningToolsListHelper_Count_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolsList__"></a> Count\(ComWrapper<ICamApiMachiningToolsList\>\)

Count of tools in the list

```csharp
public static int Count(this ComWrapper<ICamApiMachiningToolsList> toolsListCom)
```

#### Parameters

`toolsListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachiningToolsListHelper_GetOperationsUsingTheTool_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolsList__System_String_"></a> GetOperationsUsingTheTool\(ComWrapper<ICamApiMachiningToolsList\>, string\)

Returns the list of operations that use the tool with the specified ToolID

```csharp
public static ComWrapper<ICamApiMachiningToolOperationsIterator> GetOperationsUsingTheTool(this ComWrapper<ICamApiMachiningToolsList> toolsListCom, string toolId)
```

#### Parameters

`toolsListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)\>

`toolId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolOperationsIterator](CAMAPI.ToolsList.ICamApiMachiningToolOperationsIterator.md)\>

### <a id="CAMAPI_DotnetHelper_MachiningToolsListHelper_IndexOfToolID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolsList__System_String_"></a> IndexOfToolID\(ComWrapper<ICamApiMachiningToolsList\>, string\)

Find the tool index in the list by ToolID

```csharp
public static int IndexOfToolID(this ComWrapper<ICamApiMachiningToolsList> toolsListCom, string toolId)
```

#### Parameters

`toolsListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)\>

`toolId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachiningToolsListHelper_ToolInfo_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolsList__System_Int32_"></a> ToolInfo\(ComWrapper<ICamApiMachiningToolsList\>, int\)

Get tool info by index

```csharp
public static ComWrapper<ICamApiMachiningToolInfo> ToolInfo(this ComWrapper<ICamApiMachiningToolsList> toolsListCom, int index)
```

#### Parameters

`toolsListCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolsList](CAMAPI.ToolsList.ICamApiMachiningToolsList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

