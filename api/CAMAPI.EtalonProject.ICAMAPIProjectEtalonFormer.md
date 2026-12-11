# <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer"></a> Interface ICAMAPIProjectEtalonFormer

Namespace: [CAMAPI.EtalonProject](CAMAPI.EtalonProject.md)  
Assembly: CAMAPI.EtalonProject.dll  

```csharp
[Guid("05A513C1-8D3F-4A3E-BC43-EAB02B94D001")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICAMAPIProjectEtalonFormer
```

## Methods

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer_BeginEtalon"></a> BeginEtalon\(\)

```csharp
void BeginEtalon()
```

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer_CreateEtalonComparer"></a> CreateEtalonComparer\(\)

```csharp
ICAMAPIProjectEtalonComparer CreateEtalonComparer()
```

#### Returns

 [ICAMAPIProjectEtalonComparer](CAMAPI.EtalonProject.ICAMAPIProjectEtalonComparer.md)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer_EndEtalon"></a> EndEtalon\(\)

```csharp
ICAMAPIProjectEtalon EndEtalon()
```

#### Returns

 [ICAMAPIProjectEtalon](CAMAPI.EtalonProject.ICAMAPIProjectEtalon.md)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer_GetFlag_System_String_System_String__"></a> GetFlag\(string, out string\)

```csharp
bool GetFlag(string FlagID, out string FlagValue)
```

#### Parameters

`FlagID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FlagValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_EtalonProject_ICAMAPIProjectEtalonFormer_SetFlag_System_String_System_String_"></a> SetFlag\(string, string\)

```csharp
void SetFlag(string FlagID, string FlagValue)
```

#### Parameters

`FlagID` [string](https://learn.microsoft.com/dotnet/api/system.string)

`FlagValue` [string](https://learn.microsoft.com/dotnet/api/system.string)

