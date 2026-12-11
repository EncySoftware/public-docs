# <a id="CamApiLicenseStamp_InstalledCopies"></a> Class InstalledCopies

Namespace: [CamApiLicenseStamp](CamApiLicenseStamp.md)  
Assembly: CamApiLicenseStamp.dll  

```csharp
public sealed class InstalledCopies
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InstalledCopies](CamApiLicenseStamp.InstalledCopies.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CamApiLicenseStamp_InstalledCopies__ctor_System_Collections_Generic_IReadOnlyList_System_String__"></a> InstalledCopies\(IReadOnlyList<string\>\)

```csharp
public InstalledCopies(IReadOnlyList<string> indexFolders)
```

#### Parameters

`indexFolders` [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

## Methods

### <a id="CamApiLicenseStamp_InstalledCopies_OfMachine"></a> OfMachine\(\)

```csharp
public static InstalledCopies OfMachine()
```

#### Returns

 [InstalledCopies](CamApiLicenseStamp.InstalledCopies.md)

### <a id="CamApiLicenseStamp_InstalledCopies_Roots_System_String_"></a> Roots\(string?\)

```csharp
public IReadOnlyList<string> Roots(string? sdkVersion)
```

#### Parameters

`sdkVersion` [string](https://learn.microsoft.com/dotnet/api/system.string)?

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

