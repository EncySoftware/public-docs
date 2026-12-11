# <a id="CAMAPI_Pmi_ICamApiPmiCallout"></a> Interface ICamApiPmiCallout

Namespace: [CAMAPI.Pmi](CAMAPI.Pmi.md)  
Assembly: CAMAPI.Pmi.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A957F8C8-8146-4D65-AB22-D9CA8DCF9F7B")]
public interface ICamApiPmiCallout
```

## Properties

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_CalloutKind"></a> CalloutKind

```csharp
TCamApiPmiCalloutKind CalloutKind { get; }
```

#### Property Value

 [TCamApiPmiCalloutKind](CAMAPI.Pmi.TCamApiPmiCalloutKind.md)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_CenterHoleForm"></a> CenterHoleForm

```csharp
string CenterHoleForm { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_HasCounterbore"></a> HasCounterbore

```csharp
bool HasCounterbore { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_HasCountersink"></a> HasCountersink

```csharp
bool HasCountersink { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsBlind"></a> IsBlind

```csharp
bool IsBlind { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsEquallySpaced"></a> IsEquallySpaced

```csharp
bool IsEquallySpaced { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsGeneralNote"></a> IsGeneralNote

```csharp
bool IsGeneralNote { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsRequirement"></a> IsRequirement

```csharp
bool IsRequirement { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsSpotFace"></a> IsSpotFace

```csharp
bool IsSpotFace { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsThrough"></a> IsThrough

```csharp
bool IsThrough { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_IsTypical"></a> IsTypical

```csharp
bool IsTypical { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_Quantity"></a> Quantity

```csharp
int Quantity { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_ScrewThread"></a> ScrewThread

```csharp
ICamApiPmiThreadDesignation ScrewThread { get; }
```

#### Property Value

 [ICamApiPmiThreadDesignation](CAMAPI.Pmi.ICamApiPmiThreadDesignation.md)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_UnparsedWord_System_Int32_"></a> UnparsedWord\[int\]

```csharp
string UnparsedWord[int Index] { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_UnparsedWordCount"></a> UnparsedWordCount

```csharp
int UnparsedWordCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_Pmi_ICamApiPmiCallout_GetValue_CAMAPI_Pmi_TCamApiPmiCalloutValue_"></a> GetValue\(TCamApiPmiCalloutValue\)

```csharp
ICamApiPmiValue GetValue(TCamApiPmiCalloutValue Which)
```

#### Parameters

`Which` [TCamApiPmiCalloutValue](CAMAPI.Pmi.TCamApiPmiCalloutValue.md)

#### Returns

 [ICamApiPmiValue](CAMAPI.Pmi.ICamApiPmiValue.md)

