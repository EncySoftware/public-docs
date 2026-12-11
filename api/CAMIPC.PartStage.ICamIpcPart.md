# <a id="CAMIPC_PartStage_ICamIpcPart"></a> Interface ICamIpcPart

Namespace: [CAMIPC.PartStage](CAMIPC.PartStage.md)  
Assembly: CAMIPC.PartStage.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("FC95B9CC-4149-4755-B91D-12540659F572")]
public interface ICamIpcPart
```

## Properties

### <a id="CAMIPC_PartStage_ICamIpcPart_ExternalID"></a> ExternalID

```csharp
int ExternalID { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_PartStage_ICamIpcPart_PartIndex"></a> PartIndex

```csharp
int PartIndex { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_PartStage_ICamIpcPart_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

