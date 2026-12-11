# <a id="CamApiLicenseStamp_StampDecision"></a> Class StampDecision

Namespace: [CamApiLicenseStamp](CamApiLicenseStamp.md)  
Assembly: CamApiLicenseStamp.dll  

```csharp
public sealed record StampDecision : IEquatable<StampDecision>
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StampDecision](CamApiLicenseStamp.StampDecision.md)

#### Implements

[IEquatable<StampDecision\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CamApiLicenseStamp_StampDecision__ctor_System_String_System_String_"></a> StampDecision\(string, string?\)

```csharp
public StampDecision(string Value, string? Warning)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Warning` [string](https://learn.microsoft.com/dotnet/api/system.string)?

## Properties

### <a id="CamApiLicenseStamp_StampDecision_Value"></a> Value

```csharp
public string Value { get; init; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CamApiLicenseStamp_StampDecision_Warning"></a> Warning

```csharp
public string? Warning { get; init; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)?

## Methods

### <a id="CamApiLicenseStamp_StampDecision__Clone__"></a> <Clone\>$\(\)

```csharp
public StampDecision <Clone>$()
```

#### Returns

 [StampDecision](CamApiLicenseStamp.StampDecision.md)

### <a id="CamApiLicenseStamp_StampDecision_Deconstruct_System_String__System_String__"></a> Deconstruct\(out string, out string?\)

```csharp
public void Deconstruct(out string Value, out string? Warning)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Warning` [string](https://learn.microsoft.com/dotnet/api/system.string)?

### <a id="CamApiLicenseStamp_StampDecision_Equals_System_Object_"></a> Equals\(object?\)

```csharp
public override bool Equals(object? obj)
```

#### Parameters

`obj` [object](https://learn.microsoft.com/dotnet/api/system.object)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampDecision_Equals_CamApiLicenseStamp_StampDecision_"></a> Equals\(StampDecision?\)

```csharp
public bool Equals(StampDecision? other)
```

#### Parameters

`other` [StampDecision](CamApiLicenseStamp.StampDecision.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampDecision_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CamApiLicenseStamp_StampDecision_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Operators

### <a id="CamApiLicenseStamp_StampDecision_op_Equality_CamApiLicenseStamp_StampDecision_CamApiLicenseStamp_StampDecision_"></a> operator ==\(StampDecision?, StampDecision?\)

```csharp
public static bool operator ==(StampDecision? left, StampDecision? right)
```

#### Parameters

`left` [StampDecision](CamApiLicenseStamp.StampDecision.md)?

`right` [StampDecision](CamApiLicenseStamp.StampDecision.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampDecision_op_Inequality_CamApiLicenseStamp_StampDecision_CamApiLicenseStamp_StampDecision_"></a> operator \!=\(StampDecision?, StampDecision?\)

```csharp
public static bool operator !=(StampDecision? left, StampDecision? right)
```

#### Parameters

`left` [StampDecision](CamApiLicenseStamp.StampDecision.md)?

`right` [StampDecision](CamApiLicenseStamp.StampDecision.md)?

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

