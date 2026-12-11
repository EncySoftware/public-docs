# <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithSolid"></a> Interface ICamIpcModelFormerWithSolid

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[Guid("7A4D8B1E-3F2C-4A05-9D68-1B5C2E9F0A44")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcModelFormerWithSolid
```

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithSolid_AddSolidSelected_System_Double_System_Double_System_Double_System_Boolean_"></a> AddSolidSelected\(double, double, double, bool\)

```csharp
ICamIpcListModelItem AddSolidSelected(double SewTolerance, double Stock, double BottomLevel, bool UseBottomLevel)
```

#### Parameters

`SewTolerance` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Stock` [double](https://learn.microsoft.com/dotnet/api/system.double)

`BottomLevel` [double](https://learn.microsoft.com/dotnet/api/system.double)

`UseBottomLevel` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamIpcListModelItem](CAMIPC.ModelFormerTypes.ICamIpcListModelItem.md)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcModelFormerWithSolid_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

