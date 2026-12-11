# <a id="CAMIPC_Pmi_ICamIpcPmi"></a> Interface ICamIpcPmi

Namespace: [CAMIPC.Pmi](CAMIPC.Pmi.md)  
Assembly: CAMIPC.Pmi.dll  

```csharp
[Guid("FF9202D4-007F-4577-9713-475C0C3E0BE7")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPmi
```

## Properties

### <a id="CAMIPC_Pmi_ICamIpcPmi_Kind"></a> Kind

```csharp
TCamApiPmiKind Kind { get; }
```

#### Property Value

 [TCamApiPmiKind](CAMAPI.Pmi.TCamApiPmiKind.md)

### <a id="CAMIPC_Pmi_ICamIpcPmi_Text"></a> Text

```csharp
string Text { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Pmi_ICamIpcPmi_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

