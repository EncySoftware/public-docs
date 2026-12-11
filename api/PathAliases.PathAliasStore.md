# <a id="PathAliases_PathAliasStore"></a> Class PathAliasStore

Namespace: [PathAliases](PathAliases.md)  
Assembly: PathAliasesResolver.dll  

```csharp
public class PathAliasStore
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PathAliasStore](PathAliases.PathAliasStore.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="PathAliases_PathAliasStore__ctor"></a> PathAliasStore\(\)

```csharp
public PathAliasStore()
```

## Properties

### <a id="PathAliases_PathAliasStore_EntryCount"></a> EntryCount

```csharp
public int EntryCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="PathAliases_PathAliasStore_UpdateStamp"></a> UpdateStamp

```csharp
public long UpdateStamp { get; }
```

#### Property Value

 [long](https://learn.microsoft.com/dotnet/api/system.int64)

## Methods

### <a id="PathAliases_PathAliasStore_Add_PathAliases_PathAliasEntry_"></a> Add\(PathAliasEntry\)

```csharp
public void Add(PathAliasEntry entry)
```

#### Parameters

`entry` [PathAliasEntry](PathAliases.PathAliasEntry.md)

### <a id="PathAliases_PathAliasStore_FindByName_System_String_"></a> FindByName\(string\)

```csharp
public int FindByName(string name)
```

#### Parameters

`name` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="PathAliases_PathAliasStore_GetEntry_System_Int32_"></a> GetEntry\(int\)

```csharp
public PathAliasEntry GetEntry(int index)
```

#### Parameters

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [PathAliasEntry](PathAliases.PathAliasEntry.md)

### <a id="PathAliases_PathAliasStore_MakeFullPath_System_String_System_Int32_"></a> MakeFullPath\(string, int\)

```csharp
public string MakeFullPath(string shortPath, int endNumber = -1)
```

#### Parameters

`shortPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`endNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasStore_MakeShortPath_System_String_System_Int32_"></a> MakeShortPath\(string, int\)

```csharp
public string MakeShortPath(string fullPath, int endNumber = -1)
```

#### Parameters

`fullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

`endNumber` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="PathAliases_PathAliasStore_ResolvePass"></a> ResolvePass\(\)

```csharp
public void ResolvePass()
```

### <a id="PathAliases_PathAliasStore_Upsert_PathAliases_PathAliasEntry_"></a> Upsert\(PathAliasEntry\)

```csharp
public void Upsert(PathAliasEntry entry)
```

#### Parameters

`entry` [PathAliasEntry](PathAliases.PathAliasEntry.md)

