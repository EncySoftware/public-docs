# <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper"></a> Class CustomPropGroupProbingActionHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)

```csharp
public static class CustomPropGroupProbingActionHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomPropGroupProbingActionHelper](CAMAPI.DotnetHelper.CustomPropGroupProbingActionHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_AddProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__"></a> AddProp\(ComWrapper<ICamApiCustomPropGroupProbingAction\>\)

Adds a new custom property to this group and returns it.

```csharp
public static ComWrapper<ICamApiCustomProbingAction> AddProp(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_EnumerateCustomProbingActions_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__"></a> EnumerateCustomProbingActions\(ComWrapper<ICamApiCustomPropGroupProbingAction\>\)

Enumerates all custom probing actions in this group (index 0..PropCount-1).
Each wrapper is disposed automatically after the loop body — do NOT call Dispose() yourself.

```csharp
public static IEnumerable<ComWrapper<ICamApiCustomProbingAction>> EnumerateCustomProbingActions(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>\>

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_GetGroupCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__"></a> GetGroupCaption\(ComWrapper<ICamApiCustomPropGroupProbingAction\>\)

Gets the group caption.

```csharp
public static string GetGroupCaption(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_GetProp_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__System_Int32_"></a> GetProp\(ComWrapper<ICamApiCustomPropGroupProbingAction\>, int\)

Returns the custom property at the given zero-based index.

```csharp
public static ComWrapper<ICamApiCustomProbingAction>? GetProp(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom, int index)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomProbingAction.md)\>?

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_GetPropCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__"></a> GetPropCount\(ComWrapper<ICamApiCustomPropGroupProbingAction\>\)

Returns the number of custom properties in this group.

```csharp
public static int GetPropCount(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomPropGroupProbingActionHelper_SetGroupCaption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ModelFormerTypes_ICamApiCustomPropGroupProbingAction__System_String_"></a> SetGroupCaption\(ComWrapper<ICamApiCustomPropGroupProbingAction\>, string\)

Sets the group caption.

```csharp
public static void SetGroupCaption(this ComWrapper<ICamApiCustomPropGroupProbingAction> actionCom, string value)
```

#### Parameters

`actionCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomPropGroupProbingAction](CAMAPI.ModelFormerTypes.ICamApiCustomPropGroupProbingAction.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

