# <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper"></a> Class ExtensionTypeInfoModelFormerItemsHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)

```csharp
public static class ExtensionTypeInfoModelFormerItemsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ExtensionTypeInfoModelFormerItemsHelper](CAMIPC.DotnetHelper.ExtensionTypeInfoModelFormerItemsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_GetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__"></a> GetFilterType\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>\)

Type of the filter of operations: all or exact

```csharp
public static string GetFilterType(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_GetModelFormerTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__"></a> GetModelFormerTypes\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>\)

Copy of the list of tabs of the model panel the extension adds its buttons to

```csharp
public static ComWrapper<IListString> GetModelFormerTypes(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_GetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__"></a> GetOperationTypes\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>\)

Copy of the list of operation types the extension adds its buttons for when the filter type is exact

```csharp
public static ComWrapper<IListString> GetOperationTypes(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_SetFilterType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__System_String_"></a> SetFilterType\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>, string\)

Set the type of the filter of operations: all or exact

```csharp
public static void SetFilterType(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom, string value)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_SetModelFormerTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__System_Collections_Generic_IEnumerable_System_String__"></a> SetModelFormerTypes\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>, IEnumerable<string\>\)

Set the list of tabs of the model panel the extension adds its buttons to

```csharp
public static void SetModelFormerTypes(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom, IEnumerable<string> modelFormerTypes)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

`modelFormerTypes` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_ExtensionTypeInfoModelFormerItemsHelper_SetOperationTypes_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ExtensionManager_ICamIpcExtensionTypeInfoModelFormerItems__System_Collections_Generic_IEnumerable_System_String__"></a> SetOperationTypes\(ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems\>, IEnumerable<string\>\)

Set the list of operation types the extension adds its buttons for

```csharp
public static void SetOperationTypes(this ComWrapper<ICamIpcExtensionTypeInfoModelFormerItems> infoCom, IEnumerable<string> operationTypes)
```

#### Parameters

`infoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcExtensionTypeInfoModelFormerItems](CAMIPC.ExtensionManager.ICamIpcExtensionTypeInfoModelFormerItems.md)\>

`operationTypes` [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

