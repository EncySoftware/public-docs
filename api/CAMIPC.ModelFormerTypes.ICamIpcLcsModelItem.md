# <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem"></a> Interface ICamIpcLcsModelItem

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("8B7D2C01-9285-4AE2-AF18-BC3162649BBB")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcLcsModelItem
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem_GetLcsName"></a> GetLcsName\(\)

```csharp
string GetLcsName()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem_SetLcsCustom_STTypes_TST3DMatrix_"></a> SetLcsCustom\(TST3DMatrix\)

```csharp
void SetLcsCustom(TST3DMatrix Matrix)
```

#### Parameters

`Matrix` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcLcsModelItem_SetLcsName_System_String_"></a> SetLcsName\(string\)

```csharp
void SetLcsName(string Name)
```

#### Parameters

`Name` [string](https://learn.microsoft.com/dotnet/api/system.string)

