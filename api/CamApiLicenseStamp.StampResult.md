# <a id="CamApiLicenseStamp_StampResult"></a> Class StampResult

Namespace: [CamApiLicenseStamp](CamApiLicenseStamp.md)  
Assembly: CamApiLicenseStamp.dll  

```csharp
public sealed record StampResult : IEquatable<StampResult>
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StampResult](CamApiLicenseStamp.StampResult.md)

#### Implements

[IEquatable<StampResult\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CamApiLicenseStamp_StampResult__ctor_System_String_System_Collections_Generic_IReadOnlyList_System_String__"></a> StampResult\(string?, IReadOnlyList<string\>\)

```csharp
public StampResult(string? Value, IReadOnlyList<string> Warnings)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)?

`Warnings` [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

## Properties

### <a id="CamApiLicenseStamp_StampResult_Value"></a> Value

```csharp
public string? Value { get; init; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="CamApiLicenseStamp_StampResult_Warnings"></a> Warnings

```csharp
public IReadOnlyList<string> Warnings { get; init; }
```

#### Property Value

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

## Methods

### <a id="CamApiLicenseStamp_StampResult__Clone__"></a> <Clone\>$\(\)

```csharp
public StampResult <Clone>$()
```

#### Returns

 [StampResult](CamApiLicenseStamp.StampResult.md)

### <a id="CamApiLicenseStamp_StampResult_Deconstruct_System_String__System_Collections_Generic_IReadOnlyList_System_String___"></a> Deconstruct\(out string?, out IReadOnlyList<string\>\)

```csharp
public void Deconstruct(out string? Value, out IReadOnlyList<string> Warnings)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)?

`Warnings` [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CamApiLicenseStamp_StampResult_Equals_System_Object_"></a> Equals\(object?\)

```csharp
public override bool Equals(object? obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampResult_Equals_CamApiLicenseStamp_StampResult_"></a> Equals\(StampResult?\)

```csharp
public bool Equals(StampResult? other)
```

#### Parameters

`other` [StampResult](CamApiLicenseStamp.StampResult.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampResult_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CamApiLicenseStamp_StampResult_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Operators

### <a id="CamApiLicenseStamp_StampResult_op_Equality_CamApiLicenseStamp_StampResult_CamApiLicenseStamp_StampResult_"></a> operator ==\(StampResult?, StampResult?\)

```csharp
public static bool operator ==(StampResult? left, StampResult? right)
```

#### Parameters

`left` [StampResult](CamApiLicenseStamp.StampResult.md)?

`right` [StampResult](CamApiLicenseStamp.StampResult.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampResult_op_Inequality_CamApiLicenseStamp_StampResult_CamApiLicenseStamp_StampResult_"></a> operator \!=\(StampResult?, StampResult?\)

```csharp
public static bool operator !=(StampResult? left, StampResult? right)
```

#### Parameters

`left` [StampResult](CamApiLicenseStamp.StampResult.md)?

`right` [StampResult](CamApiLicenseStamp.StampResult.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

