# <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem"></a> Interface ICamApiBoxPrimitiveModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("74E7AC2E-6CFC-40A3-92A6-CF50F6EF3B96")]
public interface ICamApiBoxPrimitiveModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_XMaxStock"></a> XMaxStock

```csharp
double XMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_XMinStock"></a> XMinStock

```csharp
double XMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_YMaxStock"></a> YMaxStock

```csharp
double YMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_YMinStock"></a> YMinStock

```csharp
double YMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_ZMaxStock"></a> ZMaxStock

```csharp
double ZMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_ZMinStock"></a> ZMinStock

```csharp
double ZMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_GetLcsName"></a> GetLcsName\(\)

```csharp
string GetLcsName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_SetLcsCustom_STTypes_TST3DMatrix_"></a> SetLcsCustom\(TST3DMatrix\)

```csharp
void SetLcsCustom(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiBoxPrimitiveModelItem_SetLcsName_System_String_"></a> SetLcsName\(string\)

```csharp
void SetLcsName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

