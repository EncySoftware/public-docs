# <a id="CAMIPC_Machine_ICamIpcMachine"></a> Interface ICamIpcMachine

Namespace: [CAMIPC.Machine](CAMIPC.Machine.md)  
Assembly: CAMIPC.Machine.dll  

```csharp
[Guid("13B47DB3-8362-4292-8310-09CCFE1BD991")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcMachine
```

## Properties

### <a id="CAMIPC_Machine_ICamIpcMachine_GUID"></a> GUID

```csharp
string GUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachine_MachineCaption"></a> MachineCaption

```csharp
string MachineCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachine_WorkpieceConnector_System_Int32_"></a> WorkpieceConnector\[int\]

```csharp
ICamIpcWorkpieceConnector WorkpieceConnector[int Index] { get; }
```

#### Property Value

 [ICamIpcWorkpieceConnector](CAMIPC.Workpiece.ICamIpcWorkpieceConnector.md)

### <a id="CAMIPC_Machine_ICamIpcMachine_WorkpieceConnectorsCount"></a> WorkpieceConnectorsCount

```csharp
int WorkpieceConnectorsCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_Machine_ICamIpcMachine_XMLNodeName"></a> XMLNodeName

```csharp
string XMLNodeName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachine_XMLProp"></a> XMLProp

```csharp
ICamIpcXmlPropPointer XMLProp { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

## Methods

### <a id="CAMIPC_Machine_ICamIpcMachine_CreateEvaluator"></a> CreateEvaluator\(\)

```csharp
ICamIpcMachineEvaluator CreateEvaluator()
```

#### Returns

 [ICamIpcMachineEvaluator](CAMIPC.Machine.ICamIpcMachineEvaluator.md)

### <a id="CAMIPC_Machine_ICamIpcMachine_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Machine_ICamIpcMachine_LoadFromOperationXml_CAMIPC_XmlProp_ICamIpcXmlPropPointer_CAMIPC_ExecuteContext_TExecuteContext__"></a> LoadFromOperationXml\(ICamIpcXmlPropPointer, ref TExecuteContext\)

```csharp
void LoadFromOperationXml(ICamIpcXmlPropPointer XMLProp, ref TExecuteContext ExecuteContext)
```

#### Parameters

`XMLProp` [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

