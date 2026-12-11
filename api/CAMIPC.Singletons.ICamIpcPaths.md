# <a id="CAMIPC_Singletons_ICamIpcPaths"></a> Interface ICamIpcPaths

Namespace: [CAMIPC.Singletons](CAMIPC.Singletons.md)  
Assembly: CAMIPC.Singletons.dll  

```csharp
[Guid("10476C0A-0913-4FF8-AAED-B39C118EB957")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamIpcPaths
```

## Properties

### <a id="CAMIPC_Singletons_ICamIpcPaths_ConfigFolder"></a> ConfigFolder

```csharp
string ConfigFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_ExamplesFolder"></a> ExamplesFolder

```csharp
string ExamplesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_InterpretersFolder"></a> InterpretersFolder

```csharp
string InterpretersFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_LibrariesFolder"></a> LibrariesFolder

```csharp
string LibrariesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_MachinesFolder"></a> MachinesFolder

```csharp
string MachinesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_MainProgramFolder"></a> MainProgramFolder

```csharp
string MainProgramFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_ModelsFolder"></a> ModelsFolder

```csharp
string ModelsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_NCProgramsFolder"></a> NCProgramsFolder

```csharp
string NCProgramsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_OperationsFolder"></a> OperationsFolder

```csharp
string OperationsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_PostprocessorsFolder"></a> PostprocessorsFolder

```csharp
string PostprocessorsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_UserExtensionsFolder"></a> UserExtensionsFolder

```csharp
string UserExtensionsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_Singletons_ICamIpcPaths_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_TryReducePath_System_String_"></a> TryReducePath\(string\)

```csharp
string TryReducePath(string FullPath)
```

#### Parameters

`FullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Singletons_ICamIpcPaths_TryUnfoldPath_System_String_"></a> TryUnfoldPath\(string\)

```csharp
string TryUnfoldPath(string ReducedPath)
```

#### Parameters

`ReducedPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

