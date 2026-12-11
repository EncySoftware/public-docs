# <a id="CAMAPI_Macros_ICamApiMacroCommandData"></a> Interface ICamApiMacroCommandData

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E7D3A2B1-F4C5-4896-A012-3456789BCDEF")]
public interface ICamApiMacroCommandData
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroCommandData_CommandType"></a> CommandType

```csharp
TMacroCommandType CommandType { get; }
```

#### Property Value

 [TMacroCommandType](CAMAPI.Macros.TMacroCommandType.md)

## Methods

### <a id="CAMAPI_Macros_ICamApiMacroCommandData_GetBool_System_String_"></a> GetBool\(string\)

```csharp
bool GetBool(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Macros_ICamApiMacroCommandData_GetFloat_System_String_"></a> GetFloat\(string\)

```csharp
double GetFloat(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Macros_ICamApiMacroCommandData_GetInt_System_String_"></a> GetInt\(string\)

```csharp
int GetInt(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Macros_ICamApiMacroCommandData_GetStr_System_String_"></a> GetStr\(string\)

```csharp
string GetStr(string key)
```

#### Parameters

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

