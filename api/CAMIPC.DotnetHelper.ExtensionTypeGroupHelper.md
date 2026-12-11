# <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper"></a> Class ExtensionTypeGroupHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper functions for [IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)

```csharp
public static class ExtensionTypeGroupHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeGroupHelper](CAMIPC.DotnetHelper.ExtensionTypeGroupHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_GetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> GetCaption\(ComWrapper<IIpcExtensionTypeGroup\>\)

Returns the caption of an extension type group

```csharp
public static string GetCaption(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_GetDescription_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> GetDescription\(ComWrapper<IIpcExtensionTypeGroup\>\)

What extensions of the group do, in one sentence

```csharp
public static string GetDescription(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_GetExtensionIID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> GetExtensionIID\(ComWrapper<IIpcExtensionTypeGroup\>\)

IID of the CAMAPI interface, which the extension class of the group implements; empty when CAM calls nothing on it

```csharp
public static Guid GetExtensionIID(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_GetId_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> GetId\(ComWrapper<IIpcExtensionTypeGroup\>\)

Returns the ID of an extension type group

```csharp
public static string GetId(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_GetTypeInfoIID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> GetTypeInfoIID\(ComWrapper<IIpcExtensionTypeGroup\>\)

IID of the IPC mirror of the description of the group; empty when the description has no fields of its own

```csharp
public static Guid GetTypeInfoIID(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeGroupHelper_IsSystem_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_IIpcExtensionTypeGroup__"></a> IsSystem\(ComWrapper<IIpcExtensionTypeGroup\>\)

Returns true if the group is a system group

```csharp
public static bool IsSystem(this ComWrapper<IIpcExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IIpcExtensionTypeGroup](CAMIPC.ExtensionManager.IIpcExtensionTypeGroup.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

