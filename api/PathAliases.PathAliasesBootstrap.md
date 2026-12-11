# <a id="PathAliases_PathAliasesBootstrap"></a> Class PathAliasesBootstrap

Namespace: [PathAliases](PathAliases.md)  
Assembly: PathAliasesResolver.dll  

```csharp
public static class PathAliasesBootstrap
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PathAliasesBootstrap](PathAliases.PathAliasesBootstrap.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="PathAliases_PathAliasesBootstrap_CreatePathAliases_System_String_"></a> CreatePathAliases\(string\)

```csharp
public static PathAliasStore CreatePathAliases(string section)
```

#### Parameters

`section` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [PathAliasStore](PathAliases.PathAliasStore.md)

### <a id="PathAliases_PathAliasesBootstrap_LinuxTodoRootDir"></a> LinuxTodoRootDir\(\)

```csharp
public static string LinuxTodoRootDir()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesBootstrap_MainProgramFolderFromExe"></a> MainProgramFolderFromExe\(\)

```csharp
public static string MainProgramFolderFromExe()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasesBootstrap_SeedRuntimeLayer_PathAliases_PathAliasStore_"></a> SeedRuntimeLayer\(PathAliasStore\)

```csharp
public static void SeedRuntimeLayer(PathAliasStore store)
```

#### Parameters

`store` [PathAliasStore](PathAliases.PathAliasStore.md)

