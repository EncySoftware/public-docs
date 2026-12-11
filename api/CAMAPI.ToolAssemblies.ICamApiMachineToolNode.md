# <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode"></a> Interface ICamApiMachineToolNode

Namespace: [CAMAPI.ToolAssemblies](CAMAPI.ToolAssemblies.md)  
Assembly: CAMAPI.ToolAssemblies.dll  

```csharp
[Guid("2B6B989D-CDD4-4AA3-80AA-564CB41A541B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachineToolNode
```

## Properties

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_NodeID"></a> NodeID

```csharp
int NodeID { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_GetAdapters_CAMAPI_ResultStatus_TResultStatus__"></a> GetAdapters\(out TResultStatus\)

```csharp
IListString GetAdapters(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IListString](CAMAPI.Generic.List.IListString.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_GetCaption_CAMAPI_ResultStatus_TResultStatus__"></a> GetCaption\(out TResultStatus\)

```csharp
string GetCaption(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_GetComponent_CAMAPI_ResultStatus_TResultStatus__"></a> GetComponent\(out TResultStatus\)

```csharp
ICamApiToolComponent GetComponent(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiToolComponent](CAMAPI.ToolAssemblies.ICamApiToolComponent.md)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_GetMagazineName_CAMAPI_ResultStatus_TResultStatus__"></a> GetMagazineName\(out TResultStatus\)

```csharp
string GetMagazineName(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolAssemblies_ICamApiMachineToolNode_GetPosition_CAMAPI_ResultStatus_TResultStatus__"></a> GetPosition\(out TResultStatus\)

```csharp
int GetPosition(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

