# <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem"></a> Interface ICamIpcCylinderPrimitiveModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("0737C093-71AF-4296-B427-1FF9C66D56F5")]
public interface ICamIpcCylinderPrimitiveModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_Axis"></a> Axis

```csharp
TCylinderAxisType Axis { get; set; }
```

#### Property Value

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_CenterIsCenterOfBox"></a> CenterIsCenterOfBox

```csharp
bool CenterIsCenterOfBox { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_HMaxStock"></a> HMaxStock

```csharp
double HMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_HMinStock"></a> HMinStock

```csharp
double HMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_IsCircumscribedAroundBox"></a> IsCircumscribedAroundBox

```csharp
bool IsCircumscribedAroundBox { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_RadStock"></a> RadStock

```csharp
double RadStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_Radius"></a> Radius

```csharp
double Radius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcCylinderPrimitiveModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

