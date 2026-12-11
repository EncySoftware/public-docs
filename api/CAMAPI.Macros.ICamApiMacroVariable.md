# <a id="CAMAPI_Macros_ICamApiMacroVariable"></a> Interface ICamApiMacroVariable

Namespace: [CAMAPI.Macros](CAMAPI.Macros.md)  
Assembly: CAMAPI.Macros.dll  

```csharp
[Guid("594A0F82-C27B-41A1-BE98-9FDF5E58D77F")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMacroVariable
```

## Properties

### <a id="CAMAPI_Macros_ICamApiMacroVariable_DefaultValue"></a> DefaultValue

```csharp
string DefaultValue { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroVariable_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Macros_ICamApiMacroVariable_ParamType"></a> ParamType

```csharp
TMacroCommandParamType ParamType { get; }
```

#### Property Value

 [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

### <a id="CAMAPI_Macros_ICamApiMacroVariable_Required"></a> Required

```csharp
bool Required { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

