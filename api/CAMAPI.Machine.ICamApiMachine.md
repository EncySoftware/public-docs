# <a id="CAMAPI_Machine_ICamApiMachine"></a> Interface ICamApiMachine

Namespace: [CAMAPI.Machine](CAMAPI.Machine.md)  
Assembly: CAMAPI.Machine.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("F953CD89-F706-4E6A-94A7-B2AAB3B17AFF")]
public interface ICamApiMachine
```

## Properties

### <a id="CAMAPI_Machine_ICamApiMachine_GUID"></a> GUID

```csharp
string GUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Machine_ICamApiMachine_MachineCaption"></a> MachineCaption

```csharp
string MachineCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Machine_ICamApiMachine_ToolPieceConnector_System_Int32_"></a> ToolPieceConnector\[int\]

```csharp
ICamApiToolConnector ToolPieceConnector[int Index] { get; }
```

#### Property Value

 [ICamApiToolConnector](CAMAPI.Machine.ICamApiToolConnector.md)

### <a id="CAMAPI_Machine_ICamApiMachine_ToolPieceConnectorsCount"></a> ToolPieceConnectorsCount

```csharp
int ToolPieceConnectorsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachine_WorkpieceConnector_System_Int32_"></a> WorkpieceConnector\[int\]

```csharp
ICamApiWorkpieceConnector WorkpieceConnector[int Index] { get; }
```

#### Property Value

 [ICamApiWorkpieceConnector](CAMAPI.Machine.ICamApiWorkpieceConnector.md)

### <a id="CAMAPI_Machine_ICamApiMachine_WorkpieceConnectorsCount"></a> WorkpieceConnectorsCount

```csharp
int WorkpieceConnectorsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Machine_ICamApiMachine_XMLNodeName"></a> XMLNodeName

```csharp
string XMLNodeName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Machine_ICamApiMachine_XMLProp"></a> XMLProp

```csharp
IST_XMLPropPointer XMLProp { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

## Methods

### <a id="CAMAPI_Machine_ICamApiMachine_CreateEvaluator"></a> CreateEvaluator\(\)

```csharp
ICamApiMachineEvaluator CreateEvaluator()
```

#### Returns

 [ICamApiMachineEvaluator](CAMAPI.Machine.ICamApiMachineEvaluator.md)

### <a id="CAMAPI_Machine_ICamApiMachine_LoadFromOperationXml_STXMLPropTypes_IST_XMLPropPointer_CAMAPI_ResultStatus_TResultStatus__"></a> LoadFromOperationXml\(IST\_XMLPropPointer, out TResultStatus\)

```csharp
void LoadFromOperationXml(IST_XMLPropPointer XMLProp, out TResultStatus ResultStatus)
```

#### Parameters

`XMLProp` [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

