# <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem"></a> Interface ICamApiCylinderPrimitiveModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("1F3C2900-1DF7-11F1-B4AC-0800200C9A66")]
public interface ICamApiCylinderPrimitiveModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_Axis"></a> Axis

```csharp
TCylinderAxisType Axis { get; set; }
```

#### Property Value

 [TCylinderAxisType](CAMAPI.ModelFormerTypes.TCylinderAxisType.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_CenterIsCenterOfBox"></a> CenterIsCenterOfBox

```csharp
bool CenterIsCenterOfBox { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_HMaxStock"></a> HMaxStock

```csharp
double HMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_HMinStock"></a> HMinStock

```csharp
double HMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_IsCircumscribedAroundBox"></a> IsCircumscribedAroundBox

```csharp
bool IsCircumscribedAroundBox { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_RadStock"></a> RadStock

```csharp
double RadStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_Radius"></a> Radius

```csharp
double Radius { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_GetLcsName"></a> GetLcsName\(\)

```csharp
string GetLcsName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_SetLcsCustom_STTypes_TST3DMatrix_"></a> SetLcsCustom\(TST3DMatrix\)

```csharp
void SetLcsCustom(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiCylinderPrimitiveModelItem_SetLcsName_System_String_"></a> SetLcsName\(string\)

```csharp
void SetLcsName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

