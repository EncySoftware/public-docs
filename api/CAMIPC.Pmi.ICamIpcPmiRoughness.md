# <a id="CAMIPC_Pmi_ICamIpcPmiRoughness"></a> Interface ICamIpcPmiRoughness

Namespace: [CAMIPC.Pmi](CAMIPC.Pmi.md)  
Assembly: CAMIPC.Pmi.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9E6ABD60-DA98-4EC1-9D0C-3FF94F1A24CB")]
public interface ICamIpcPmiRoughness
```

## Properties

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_IsAllAround"></a> IsAllAround

```csharp
bool IsAllAround { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_IsRest"></a> IsRest

```csharp
bool IsRest { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_Lay"></a> Lay

```csharp
TCamApiPmiSurfaceLay Lay { get; }
```

#### Property Value

 [TCamApiPmiSurfaceLay](CAMAPI.Pmi.TCamApiPmiSurfaceLay.md)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_MachiningAllowance"></a> MachiningAllowance

```csharp
string MachiningAllowance { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_MaterialRemoval"></a> MaterialRemoval

```csharp
TCamApiPmiMaterialRemoval MaterialRemoval { get; }
```

#### Property Value

 [TCamApiPmiMaterialRemoval](CAMAPI.Pmi.TCamApiPmiMaterialRemoval.md)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_Parameter"></a> Parameter

```csharp
string Parameter { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_ParameterValue"></a> ParameterValue

```csharp
double ParameterValue { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_PrimaryRequirement"></a> PrimaryRequirement

```csharp
string PrimaryRequirement { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_ProductionMethod"></a> ProductionMethod

```csharp
string ProductionMethod { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_SecondaryRequirement"></a> SecondaryRequirement

```csharp
string SecondaryRequirement { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Pmi_ICamIpcPmiRoughness_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

