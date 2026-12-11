# <a id="CAMAPI_Singletons_ICamApiPaths"></a> Interface ICamApiPaths

Namespace: [CAMAPI.Singletons](CAMAPI.Singletons.md)  
Assembly: CAMAPI.Singletons.dll  

```csharp
[Guid("89101F8A-17DD-418A-BAF9-EFBD77982A92")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiPaths
```

## Properties

### <a id="CAMAPI_Singletons_ICamApiPaths_ConfigFolder"></a> ConfigFolder

```csharp
string ConfigFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_ExamplesFolder"></a> ExamplesFolder

```csharp
string ExamplesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_InterpretersFolder"></a> InterpretersFolder

```csharp
string InterpretersFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_LibrariesFolder"></a> LibrariesFolder

```csharp
string LibrariesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_MachinesFolder"></a> MachinesFolder

```csharp
string MachinesFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_MainProgramFolder"></a> MainProgramFolder

```csharp
string MainProgramFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_ModelsFolder"></a> ModelsFolder

```csharp
string ModelsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_NCProgramsFolder"></a> NCProgramsFolder

```csharp
string NCProgramsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_OperationsFolder"></a> OperationsFolder

```csharp
string OperationsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_PostprocessorsFolder"></a> PostprocessorsFolder

```csharp
string PostprocessorsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_UserExtensionsFolder"></a> UserExtensionsFolder

```csharp
string UserExtensionsFolder { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Singletons_ICamApiPaths_TryReducePath_System_String_"></a> TryReducePath\(string\)

```csharp
string TryReducePath(string FullPath)
```

#### Parameters

`FullPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Singletons_ICamApiPaths_TryUnfoldPath_System_String_"></a> TryUnfoldPath\(string\)

```csharp
string TryUnfoldPath(string ReducedPath)
```

#### Parameters

`ReducedPath` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

