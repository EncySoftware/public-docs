# <a id="CAMAPI_ModelFormerTypes_ICamApiLcsModelItem"></a> Interface ICamApiLcsModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3BDDA7F6-17D3-4982-AE7E-897534960F8E")]
public interface ICamApiLcsModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiLcsModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiLcsModelItem_GetLcsName"></a> GetLcsName\(\)

```csharp
string GetLcsName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiLcsModelItem_SetLcsCustom_STTypes_TST3DMatrix_"></a> SetLcsCustom\(TST3DMatrix\)

```csharp
void SetLcsCustom(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiLcsModelItem_SetLcsName_System_String_"></a> SetLcsName\(string\)

```csharp
void SetLcsName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

