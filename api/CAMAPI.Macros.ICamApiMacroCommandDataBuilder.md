# <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder"></a> Interface ICamApiMacroCommandDataBuilder

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[Guid("22E0F96F-E032-4626-ACAB-15DEAABADE41")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMacroCommandDataBuilder : ICamApiMacroCommandData
```

#### Implements

[ICamApiMacroCommandData](CAMAPI.Macros.ICamApiMacroCommandData.md)

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_CommandType"></a> CommandType

```csharp
TMacroCommandType CommandType { get; }
```

#### Property Value

 [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_GetBool_System_String_"></a> GetBool\(string\)

```csharp
bool GetBool(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_GetFloat_System_String_"></a> GetFloat\(string\)

```csharp
double GetFloat(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_GetInt_System_String_"></a> GetInt\(string\)

```csharp
int GetInt(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_GetStr_System_String_"></a> GetStr\(string\)

```csharp
string GetStr(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_SetBool_System_String_System_Boolean_"></a> SetBool\(string, bool\)

```csharp
void SetBool(string key, bool Value)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_SetFloat_System_String_System_Double_"></a> SetFloat\(string, double\)

```csharp
void SetFloat(string key, double Value)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_SetInt_System_String_System_Int32_"></a> SetInt\(string, int\)

```csharp
void SetInt(string key, int Value)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroCommandDataBuilder_SetStr_System_String_System_String_"></a> SetStr\(string, string\)

```csharp
void SetStr(string key, string Value)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

