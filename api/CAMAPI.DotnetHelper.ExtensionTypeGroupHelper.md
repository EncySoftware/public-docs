# <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper"></a> Class ExtensionTypeGroupHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)

```csharp
public static class ExtensionTypeGroupHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeGroupHelper](CAMAPI.DotnetHelper.ExtensionTypeGroupHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> Caption\(ComWrapper<IExtensionTypeGroup\>\)

Display name of extension group

```csharp
public static string Caption(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_Description_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> Description\(ComWrapper<IExtensionTypeGroup\>\)

What extensions of the group do, in one sentence

```csharp
public static string Description(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_ExtensionIID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> ExtensionIID\(ComWrapper<IExtensionTypeGroup\>\)

IID of the interface, which the extension class of the group implements; empty when CAM calls nothing on it

```csharp
public static Guid ExtensionIID(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_Id_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> Id\(ComWrapper<IExtensionTypeGroup\>\)

Unique identifier of extension group

```csharp
public static string Id(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_IsSystem_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> IsSystem\(ComWrapper<IExtensionTypeGroup\>\)

Indicates if the group is a system group

```csharp
public static bool IsSystem(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_DotnetHelper_ExtensionTypeGroupHelper_TypeInfoIID_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Extensions_IExtensionTypeGroup__"></a> TypeInfoIID\(ComWrapper<IExtensionTypeGroup\>\)

IID of the description interface of the group; empty when the description has no interface of its own

```csharp
public static Guid TypeInfoIID(this ComWrapper<IExtensionTypeGroup> groupCom)
```

#### Parameters

`groupCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IExtensionTypeGroup](CAMAPI.Extensions.IExtensionTypeGroup.md)\>

#### Returns

 [Guid](https://learn.microsoft.com/dotnet/api/system.guid)

