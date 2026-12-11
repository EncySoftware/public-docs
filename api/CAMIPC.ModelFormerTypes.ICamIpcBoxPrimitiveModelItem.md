# <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem"></a> Interface ICamIpcBoxPrimitiveModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("D2DBC6ED-23E8-4307-925F-36326D9388D2")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcBoxPrimitiveModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_XMaxStock"></a> XMaxStock

```csharp
double XMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_XMinStock"></a> XMinStock

```csharp
double XMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_YMaxStock"></a> YMaxStock

```csharp
double YMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_YMinStock"></a> YMinStock

```csharp
double YMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_ZMaxStock"></a> ZMaxStock

```csharp
double ZMaxStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_ZMinStock"></a> ZMinStock

```csharp
double ZMinStock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_GetLcsName"></a> GetLcsName\(\)

```csharp
string GetLcsName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_SetLcsCustom_STTypes_TST3DMatrix_"></a> SetLcsCustom\(TST3DMatrix\)

```csharp
void SetLcsCustom(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcBoxPrimitiveModelItem_SetLcsName_System_String_"></a> SetLcsName\(string\)

```csharp
void SetLcsName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

