# <a id="CamApiLicenseStamp_StampCache"></a> Class StampCache

Namespace: [CamApiLicenseStamp](CamApiLicenseStamp.md)  
Assembly: CamApiLicenseStamp.dll  

```csharp
public sealed class StampCache
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StampCache](CamApiLicenseStamp.StampCache.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CamApiLicenseStamp_StampCache__ctor_System_String_"></a> StampCache\(string?\)

```csharp
public StampCache(string? cacheDir)
```

#### Parameters

`cacheDir` [string](https://learn.microsoft.com/dotnet/api/system.string)?

## Methods

### <a id="CamApiLicenseStamp_StampCache_TryRead_System_String_System_String_System_String_CamApiLicenseStamp_StampResult__"></a> TryRead\(string, string, string, out StampResult\)

```csharp
public bool TryRead(string scope, string camPath, string sdkVersion, out StampResult result)
```

#### Parameters

`scope` [string](https://learn.microsoft.com/dotnet/api/system.string)

`camPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sdkVersion` [string](https://learn.microsoft.com/dotnet/api/system.string)

`result` [StampResult](CamApiLicenseStamp.StampResult.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CamApiLicenseStamp_StampCache_Write_System_String_System_String_System_String_System_String_CamApiLicenseStamp_StampResult_"></a> Write\(string, string, string, string, StampResult\)

```csharp
public void Write(string scope, string camPath, string sdkVersion, string licensePath, StampResult result)
```

#### Parameters

`scope` [string](https://learn.microsoft.com/dotnet/api/system.string)

`camPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`sdkVersion` [string](https://learn.microsoft.com/dotnet/api/system.string)

`licensePath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`result` [StampResult](CamApiLicenseStamp.StampResult.md)

