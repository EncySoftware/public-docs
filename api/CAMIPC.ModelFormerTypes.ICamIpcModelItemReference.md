# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItemReference"></a> Interface ICamIpcModelItemReference

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("B32CDE96-A652-4B0E-99CD-7247D08B8C5F")]
public interface ICamIpcModelItemReference
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItemReference_Stock"></a> Stock

```csharp
double Stock { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItemReference_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelItemReference_RefType"></a> RefType\(\)

```csharp
TModelFormerRefToPrevType RefType()
```

#### Returns

 [TModelFormerRefToPrevType](CAMAPI.ModelFormerTypes.TModelFormerRefToPrevType.md)

