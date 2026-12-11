# <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleProfile"></a> Interface ICamIpcLatheCycleProfile

Namespace: [CAMIPC.ModelFormerLatheTypes](CAMIPC.ModelFormerLatheTypes.md)  
Assembly: CAMIPC.ModelFormerLatheTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("3122BF83-10B4-42C8-A486-8FD424D3E4F6")]
public interface ICamIpcLatheCycleProfile
```

## Properties

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleProfile_ArcRollMode"></a> ArcRollMode

```csharp
bool ArcRollMode { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleProfile_LengthCorrector"></a> LengthCorrector

```csharp
TLatheLengthCorrector LengthCorrector { get; set; }
```

#### Property Value

 [TLatheLengthCorrector](CAMAPI.ModelFormerLatheTypes.TLatheLengthCorrector.md)

## Methods

### <a id="CAMIPC_ModelFormerLatheTypes_ICamIpcLatheCycleProfile_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

