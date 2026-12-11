# <a id="CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem"></a> Interface ICamIpcTurnWorkpieceModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("4A1BB0CE-6B2F-4E3A-9D55-8F0C1E7A4D21")]
public interface ICamIpcTurnWorkpieceModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem_Axis"></a> Axis

```csharp
TCylinderAxisType Axis { get; set; }
```

#### Property Value

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem_CenterIsCenterOfBox"></a> CenterIsCenterOfBox

```csharp
bool CenterIsCenterOfBox { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcTurnWorkpieceModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

