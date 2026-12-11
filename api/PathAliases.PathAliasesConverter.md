# <a id="PathAliases_PathAliasesConverter"></a> Class PathAliasesConverter

Namespace: [PathAliases](PathAliases.md)  
Assembly: PathAliasesResolver.dll  

```csharp
public sealed class PathAliasesConverter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PathAliasesConverter](PathAliases.PathAliasesConverter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="PathAliases_PathAliasesConverter_CompanyName"></a> CompanyName

```csharp
public string CompanyName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesConverter_ProductName"></a> ProductName

```csharp
public string ProductName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesConverter_VersionName"></a> VersionName

```csharp
public string VersionName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="PathAliases_PathAliasesConverter_Get_FullPathByName_System_String_"></a> Get\_FullPathByName\(string\)

```csharp
public string Get_FullPathByName(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesConverter_MakeFullPath_System_String_"></a> MakeFullPath\(string\)

```csharp
public string MakeFullPath(string template)
```

#### Parameters

`template` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesConverter_MakeShortPath_System_String_"></a> MakeShortPath\(string\)

```csharp
public string MakeShortPath(string fullPath)
```

#### Parameters

`fullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

