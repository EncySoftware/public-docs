# <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem"></a> Interface ICamIpcPnPPickItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CF487947-F5EA-49FD-8C98-B745D7CF76E4")]
public interface ICamIpcPnPPickItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem_ClearanceItem"></a> ClearanceItem

```csharp
ICamIpcPnPClearanceItem ClearanceItem { get; }
```

#### Property Value

 [ICamIpcPnPClearanceItem](CAMIPC.ModelFormerTypes.ICamIpcPnPClearanceItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem_PickOnly"></a> PickOnly

```csharp
bool PickOnly { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPPickItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

