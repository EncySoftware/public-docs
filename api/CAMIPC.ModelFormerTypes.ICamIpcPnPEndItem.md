# <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem"></a> Interface ICamIpcPnPEndItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("CBD7C2A8-A432-46D5-BCB5-A000556A68B1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPnPEndItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem_PointEnabled"></a> PointEnabled

```csharp
bool PointEnabled { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcPnPEndItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

