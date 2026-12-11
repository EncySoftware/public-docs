# <a id="CAMAPI_DotnetHelper_MacroParams"></a> Class MacroParams

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Provides access to user-overridden macro step parameter values at runtime.
Call Initialize(json) once at macro startup (before any GetXxx calls).
If a step/key has no override, GetXxx returns the supplied default value.

```csharp
public static class MacroParams
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MacroParams](CAMAPI.DotnetHelper.MacroParams.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MacroParams_GetBol_System_Int32_System_String_System_Boolean_"></a> GetBol\(int, string, bool\)

Get boolean override for the given step and key, or return defaultValue.

```csharp
public static bool GetBol(int step, string key, bool defaultValue)
```

#### Parameters

`step` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`defaultValue` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_MacroParams_GetColor_System_Int32_System_String_System_Int32_"></a> GetColor\(int, string, int\)

Get color override for the given step and key, or defaultValue. A macro stores a color as
Windows COLORREF (0x00BBGGRR), the result is 0xRRGGBB — the form the API color properties take.

```csharp
public static int GetColor(int step, string key, int defaultValue)
```

#### Parameters

`step` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`defaultValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MacroParams_GetFlt_System_Int32_System_String_System_Double_"></a> GetFlt\(int, string, double\)

Get float (double) override for the given step and key, or return defaultValue.

```csharp
public static double GetFlt(int step, string key, double defaultValue)
```

#### Parameters

`step` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`defaultValue` [double](https://learn.microsoft.com/dotnet/api/system.double)

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_MacroParams_GetInt_System_Int32_System_String_System_Int32_"></a> GetInt\(int, string, int\)

Get integer override for the given step and key, or return defaultValue.

```csharp
public static int GetInt(int step, string key, int defaultValue)
```

#### Parameters

`step` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`defaultValue` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MacroParams_GetStr_System_Int32_System_String_System_String_"></a> GetStr\(int, string, string\)

Get string override for the given step and key, or return defaultValue; a reference to the current item of
a loop ("{file.name}") is replaced by its value.

```csharp
public static string GetStr(int step, string key, string defaultValue)
```

#### Parameters

`step` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`defaultValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MacroParams_Initialize_System_String_"></a> Initialize\(string?\)

Initialize overrides from JSON string produced by MacrosFrm before Execute.
Format: {"stepIndex": {"key": "value"}, ...}
Empty or null string clears all overrides (all GetXxx return defaults).

```csharp
public static void Initialize(string? paramsJson)
```

#### Parameters

`paramsJson` [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="CAMAPI_DotnetHelper_MacroParams_ResolveLoopItems_System_String_"></a> ResolveLoopItems\(string\)

The text with every "{name.field}" of a known loop item replaced by the field value; other braces stay.

```csharp
public static string ResolveLoopItems(string text)
```

#### Parameters

`text` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_MacroParams_SetLoopItem_System_String_System_Collections_Generic_IReadOnlyDictionary_System_String_System_String__"></a> SetLoopItem\(string, IReadOnlyDictionary<string, string\>\)

Make the current item of a loop known by its name: a text value of a step that holds "{name.field}" (or
"{name}" for the field "") reads the field of the current item. Called by the loop on every item.

```csharp
public static void SetLoopItem(string name, IReadOnlyDictionary<string, string> fields)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

`fields` [IReadOnlyDictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlydictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

