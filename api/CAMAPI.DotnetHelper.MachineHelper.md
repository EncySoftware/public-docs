# <a id="CAMAPI_DotnetHelper_MachineHelper"></a> Class MachineHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)

```csharp
public static class MachineHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MachineHelper](CAMAPI.DotnetHelper.MachineHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MachineHelper_CreateEvaluator_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> CreateEvaluator\(ComWrapper<ICamApiMachine\>\)

Create instance of machine evaluator

```csharp
public static ComWrapper<ICamApiMachineEvaluator> CreateEvaluator(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)\>

### <a id="CAMAPI_DotnetHelper_MachineHelper_GUID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> GUID\(ComWrapper<ICamApiMachine\>\)

Global identifier GUID of the machine schema

```csharp
public static string GUID(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineHelper_LoadFromOperationXml_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropPointer__"></a> LoadFromOperationXml\(ComWrapper<ICamApiMachine\>, ComWrapper<IST\_XMLPropPointer\>\)

Update properties from operation XML

```csharp
public static void LoadFromOperationXml(this ComWrapper<ICamApiMachine> machineCom, ComWrapper<IST_XMLPropPointer> xmlProp)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

`xmlProp` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

Operation XML properties

### <a id="CAMAPI_DotnetHelper_MachineHelper_MachineCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> MachineCaption\(ComWrapper<ICamApiMachine\>\)

User friendly machine name

```csharp
public static string MachineCaption(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineHelper_ToolPieceConnector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__System_Int32_"></a> ToolPieceConnector\(ComWrapper<ICamApiMachine\>, int\)

Get tool connector by index (0..ToolPieceConnectorsCount-1)

```csharp
public static ComWrapper<ICamApiToolConnector> ToolPieceConnector(this ComWrapper<ICamApiMachine> machineCom, int index)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Connector index

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiToolConnector](CAMAPI.Machine.ICamApiToolConnector.md)\>

### <a id="CAMAPI_DotnetHelper_MachineHelper_ToolPieceConnectorsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> ToolPieceConnectorsCount\(ComWrapper<ICamApiMachine\>\)

Count of tool connectors

```csharp
public static int ToolPieceConnectorsCount(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineHelper_WorkpieceConnector_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__System_Int32_"></a> WorkpieceConnector\(ComWrapper<ICamApiMachine\>, int\)

Get workpiece connector by index (0..WorkpieceConnectorsCount-1)

```csharp
public static ComWrapper<ICamApiWorkpieceConnector> WorkpieceConnector(this ComWrapper<ICamApiMachine> machineCom, int index)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

Connector index

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiWorkpieceConnector](CAMAPI.Machine.ICamApiWorkpieceConnector.md)\>

### <a id="CAMAPI_DotnetHelper_MachineHelper_WorkpieceConnectorsCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> WorkpieceConnectorsCount\(ComWrapper<ICamApiMachine\>\)

Count of workpiece connectors

```csharp
public static int WorkpieceConnectorsCount(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MachineHelper_XMLNodeName_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> XMLNodeName\(ComWrapper<ICamApiMachine\>\)

ID of machine's root XML node inside schema file

```csharp
public static string XMLNodeName(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MachineHelper_XMLProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Machine_ICamApiMachine__"></a> XMLProp\(ComWrapper<ICamApiMachine\>\)

Value in XML-file, describing operation

```csharp
public static ComWrapper<IST_XMLPropPointer> XMLProp(this ComWrapper<ICamApiMachine> machineCom)
```

#### Parameters

`machineCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMachine](CAMAPI.Machine.ICamApiMachine.md)\>

[Machine](CAMAPI.Machine.md)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)\>

