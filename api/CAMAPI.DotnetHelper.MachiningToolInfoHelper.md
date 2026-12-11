# <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper"></a> Class MachiningToolInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)

```csharp
public static class MachiningToolInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachiningToolInfoHelper](CAMAPI.DotnetHelper.MachiningToolInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ConnectorID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ConnectorID\(ComWrapper<ICamApiMachiningToolInfo\>\)

Text identifier of the machine connector that contains the tool

```csharp
public static string ConnectorID(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_FirstCorrectorNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> FirstCorrectorNumber\(ComWrapper<ICamApiMachiningToolInfo\>\)

The number of first tooling point inside correctors table of CNC controller

```csharp
public static int FirstCorrectorNumber(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_MagazineNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> MagazineNumber\(ComWrapper<ICamApiMachiningToolInfo\>\)

Number of magazine that contains the tool

```csharp
public static int MagazineNumber(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_SetConnectorID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__System_String_"></a> SetConnectorID\(ComWrapper<ICamApiMachiningToolInfo\>, string\)

Set connector ID for the tool

```csharp
public static void SetConnectorID(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom, string connectorId)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

`connectorId` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolCaption\(ComWrapper<ICamApiMachiningToolInfo\>\)

User friendly tool caption

```csharp
public static string ToolCaption(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolEntity_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolEntity\(ComWrapper<ICamApiMachiningToolInfo\>\)

Machining tool itself. You can cast different interfaces to it depending on exact tool type.

```csharp
public static ComWrapper<ICamApiMachiningTool> ToolEntity(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)\>

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolGUID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolGUID\(ComWrapper<ICamApiMachiningToolInfo\>\)

Global unique identifier of the tool

```csharp
public static string ToolGUID(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolID\(ComWrapper<ICamApiMachiningToolInfo\>\)

Identifier of the tool unique in the list of tools

```csharp
public static string ToolID(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolNumber_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolNumber\(ComWrapper<ICamApiMachiningToolInfo\>\)

Tool number that identifies the tool inside the CNC controller

```csharp
public static int ToolNumber(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolProperties_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolProperties\(ComWrapper<ICamApiMachiningToolInfo\>\)

Properties of the tool. Set of properties depends on tool type.

```csharp
public static ComWrapper<IST_XMLPropPointer> ToolProperties(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

### <a id="CAMAPI_DotnetHelper_MachiningToolInfoHelper_ToolType_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ToolsList_ICamApiMachiningToolInfo__"></a> ToolType\(ComWrapper<ICamApiMachiningToolInfo\>\)

The type of the tool in terms of CAM system

```csharp
public static string ToolType(this ComWrapper<ICamApiMachiningToolInfo> toolInfoCom)
```

#### Parameters

`toolInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachiningToolInfo](CAMAPI.ToolsList.ICamApiMachiningToolInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

