# <a id="CAMAPI_Extension_PLM_IPLMManager"></a> Interface IPLMManager

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[Guid("B27DC40F-D74D-4284-8949-6BE5B6DB33BC")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IPLMManager
```

## Methods

### <a id="CAMAPI_Extension_PLM_IPLMManager_CreatePLMFiles"></a> CreatePLMFiles\(\)

```csharp
IPLMFiles CreatePLMFiles()
```

#### Returns

 [IPLMFiles](CAMAPI.Extension.PLM.IPLMFiles.md)

### <a id="CAMAPI_Extension_PLM_IPLMManager_CreatePLMItemAttributes"></a> CreatePLMItemAttributes\(\)

```csharp
IPLMItemAttributes CreatePLMItemAttributes()
```

#### Returns

 [IPLMItemAttributes](CAMAPI.Extension.PLM.IPLMItemAttributes.md)

### <a id="CAMAPI_Extension_PLM_IPLMManager_FindFirstConnectionByExtensionType_System_String_"></a> FindFirstConnectionByExtensionType\(string\)

```csharp
string FindFirstConnectionByExtensionType(string ExtensionTypeId)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMManager_GetConnectionsByExtensionType_System_String_"></a> GetConnectionsByExtensionType\(string\)

```csharp
IPLMConnectionsList GetConnectionsByExtensionType(string ExtensionTypeId)
```

#### Parameters

`ExtensionTypeId` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IPLMConnectionsList](CAMAPI.Extension.PLM.IPLMConnectionsList.md)

### <a id="CAMAPI_Extension_PLM_IPLMManager_SetConnectionLost_System_Guid_"></a> SetConnectionLost\(Guid\)

```csharp
void SetConnectionLost(Guid AConnectionId)
```

#### Parameters

`AConnectionId` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_Extension_PLM_IPLMManager_ShowAuthDialogAndConnect_System_Guid_"></a> ShowAuthDialogAndConnect\(Guid\)

```csharp
bool ShowAuthDialogAndConnect(Guid ConnectionId)
```

#### Parameters

`ConnectionId` [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

