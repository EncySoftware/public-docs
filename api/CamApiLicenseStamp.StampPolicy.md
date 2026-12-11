# <a id="CamApiLicenseStamp_StampPolicy"></a> Class StampPolicy

Namespace: [CamApiLicenseStamp](CamApiLicenseStamp.md)  
Assembly: CamApiLicenseStamp.dll  

```csharp
public sealed class StampPolicy
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StampPolicy](CamApiLicenseStamp.StampPolicy.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CamApiLicenseStamp_StampPolicy__ctor"></a> StampPolicy\(\)

```csharp
public StampPolicy()
```

## Fields

### <a id="CamApiLicenseStamp_StampPolicy_ScopeCompany"></a> ScopeCompany

```csharp
public const string ScopeCompany = "Company"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CamApiLicenseStamp_StampPolicy_ScopeLicense"></a> ScopeLicense

```csharp
public const string ScopeLicense = "License"
```

#### Field Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CamApiLicenseStamp_StampPolicy_Choose_System_String_System_Int32_System_Int32_"></a> Choose\(string, int, int\)

```csharp
public StampDecision Choose(string scope, int licenseId, int companyId)
```

#### Parameters

`scope` [string](https://learn.microsoft.com/dotnet/api/system.string)

`licenseId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`companyId` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [StampDecision](CamApiLicenseStamp.StampDecision.md)

