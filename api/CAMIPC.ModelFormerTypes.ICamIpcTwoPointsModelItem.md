# <a id="CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem"></a> Interface ICamIpcTwoPointsModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("3D1E5628-4E0D-41D5-B193-4A34690D64B7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcTwoPointsModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem_FirstPoint"></a> FirstPoint

```csharp
TST3DPoint FirstPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem_SecondPoint"></a> SecondPoint

```csharp
TST3DPoint SecondPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTwoPointsModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

