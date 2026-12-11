# <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame"></a> Interface ICamIpcPmiToleranceFrame

Namespace: [CAMIPC.Pmi](CAMIPC.Pmi.md)  
Assembly: CAMIPC.Pmi.dll  

```csharp
[Guid("BBD2D7E7-8D61-4300-AD05-DB07AF02DFCF")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPmiToleranceFrame
```

## Properties

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_Characteristic"></a> Characteristic

```csharp
TCamApiPmiToleranceCharacteristic Characteristic { get; }
```

#### Property Value

 [TCamApiPmiToleranceCharacteristic](CAMAPI.Pmi.TCamApiPmiToleranceCharacteristic.md)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_IsDiameterZone"></a> IsDiameterZone

```csharp
bool IsDiameterZone { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_MaterialCondition"></a> MaterialCondition

```csharp
TCamApiPmiMaterialCondition MaterialCondition { get; }
```

#### Property Value

 [TCamApiPmiMaterialCondition](CAMAPI.Pmi.TCamApiPmiMaterialCondition.md)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_PrimaryDatum"></a> PrimaryDatum

```csharp
string PrimaryDatum { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_SecondaryDatum"></a> SecondaryDatum

```csharp
string SecondaryDatum { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_TertiaryDatum"></a> TertiaryDatum

```csharp
string TertiaryDatum { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_Tolerance"></a> Tolerance

```csharp
string Tolerance { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_ToleranceValue"></a> ToleranceValue

```csharp
double ToleranceValue { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_ToleranceValueInProjectUnits"></a> ToleranceValueInProjectUnits

```csharp
double ToleranceValueInProjectUnits { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMIPC_Pmi_ICamIpcPmiToleranceFrame_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

