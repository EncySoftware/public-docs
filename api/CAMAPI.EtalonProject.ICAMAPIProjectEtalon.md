# <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalon"></a> Interface ICAMAPIProjectEtalon

Namespace: [CAMAPI.EtalonProject](CAMAPI.EtalonProject.md)  
Assembly: CAMAPI.EtalonProject.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E5493D50-5FBD-4931-B46E-8310A3B4AEA1")]
public interface ICAMAPIProjectEtalon
```

## Properties

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalon_FileName"></a> FileName

```csharp
string FileName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalon_Version"></a> Version

```csharp
int Version { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalon_LoadFromFile_System_String_"></a> LoadFromFile\(string\)

```csharp
bool LoadFromFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalon_SaveToFile_System_String_"></a> SaveToFile\(string\)

```csharp
bool SaveToFile(string FileName)
```

#### Parameters

`FileName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

