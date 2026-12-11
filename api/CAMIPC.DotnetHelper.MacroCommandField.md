# <a id="CAMIPC_DotnetHelper_MacroCommandField"></a> Struct MacroCommandField

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

One field descriptor of a macro command schema.

```csharp
public readonly struct MacroCommandField : IEquatable<MacroCommandField>
```

#### Implements

[IEquatable<MacroCommandField\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMIPC_DotnetHelper_MacroCommandField__ctor_System_String_CAMAPI_Macros_TMacroCommandParamType_System_Boolean_"></a> MacroCommandField\(string, TMacroCommandParamType, bool\)

One field descriptor of a macro command schema.

```csharp
public MacroCommandField(string Key, TMacroCommandParamType FieldType, bool Required)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FieldType` [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

`Required` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Properties

### <a id="CAMIPC_DotnetHelper_MacroCommandField_FieldType"></a> FieldType

```csharp
public TMacroCommandParamType FieldType { get; init; }
```

#### Property Value

 [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_Key"></a> Key

```csharp
public string Key { get; init; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_Required"></a> Required

```csharp
public bool Required { get; init; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_DotnetHelper_MacroCommandField_Deconstruct_System_String__CAMAPI_Macros_TMacroCommandParamType__System_Boolean__"></a> Deconstruct\(out string, out TMacroCommandParamType, out bool\)

```csharp
public void Deconstruct(out string Key, out TMacroCommandParamType FieldType, out bool Required)
```

#### Parameters

`Key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FieldType` [TMacroCommandParamType](CAMAPI.Macros.TMacroCommandParamType.md)

`Required` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_Equals_CAMIPC_DotnetHelper_MacroCommandField_"></a> Equals\(MacroCommandField\)

```csharp
public bool Equals(MacroCommandField other)
```

#### Parameters

`other` [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Operators

### <a id="CAMIPC_DotnetHelper_MacroCommandField_op_Equality_CAMIPC_DotnetHelper_MacroCommandField_CAMIPC_DotnetHelper_MacroCommandField_"></a> operator ==\(MacroCommandField, MacroCommandField\)

```csharp
public static bool operator ==(MacroCommandField left, MacroCommandField right)
```

#### Parameters

`left` [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

`right` [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_MacroCommandField_op_Inequality_CAMIPC_DotnetHelper_MacroCommandField_CAMIPC_DotnetHelper_MacroCommandField_"></a> operator \!=\(MacroCommandField, MacroCommandField\)

```csharp
public static bool operator !=(MacroCommandField left, MacroCommandField right)
```

#### Parameters

`left` [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

`right` [MacroCommandField](CAMIPC.DotnetHelper.MacroCommandField.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

