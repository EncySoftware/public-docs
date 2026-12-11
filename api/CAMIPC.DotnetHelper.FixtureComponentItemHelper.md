# <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper"></a> Class FixtureComponentItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)

```csharp
public static class FixtureComponentItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[FixtureComponentItemHelper](CAMIPC.DotnetHelper.FixtureComponentItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> Caption\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static string Caption(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_ClampID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> ClampID\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static int ClampID(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_Color_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> Color\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static int Color(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_ComponentType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> ComponentType\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static TFixtureComponentType ComponentType(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [TFixtureComponentType](CAMAPI.ModelFormerTypes.TFixtureComponentType.md)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_GetNode_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Int32_"></a> GetNode\(ComWrapper<ICamIpcFixtureComponentItem\>, int\)

```csharp
public static ComWrapper<ICamIpcFixtureNodeItem> GetNode(this ComWrapper<ICamIpcFixtureComponentItem> com, int index)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureNodeItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureNodeItem.md)\>

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_GlobalMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> GlobalMatrix\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static TST3DMatrix GlobalMatrix(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_IsTransparent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> IsTransparent\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static bool IsTransparent(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_IsUnique_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> IsUnique\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static bool IsUnique(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_MultiplyCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> MultiplyCount\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static int MultiplyCount(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_NodeCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> NodeCount\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static int NodeCount(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetCaption_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_String_"></a> SetCaption\(ComWrapper<ICamIpcFixtureComponentItem\>, string\)

```csharp
public static void SetCaption(this ComWrapper<ICamIpcFixtureComponentItem> com, string value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetClampID_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Int32_"></a> SetClampID\(ComWrapper<ICamIpcFixtureComponentItem\>, int\)

```csharp
public static void SetClampID(this ComWrapper<ICamIpcFixtureComponentItem> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Int32_"></a> SetColor\(ComWrapper<ICamIpcFixtureComponentItem\>, int\)

```csharp
public static void SetColor(this ComWrapper<ICamIpcFixtureComponentItem> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetComponentType_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__CAMAPI_ModelFormerTypes_TFixtureComponentType_"></a> SetComponentType\(ComWrapper<ICamIpcFixtureComponentItem\>, TFixtureComponentType\)

```csharp
public static void SetComponentType(this ComWrapper<ICamIpcFixtureComponentItem> com, TFixtureComponentType value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [TFixtureComponentType](CAMAPI.ModelFormerTypes.TFixtureComponentType.md)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetIsTransparent_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Boolean_"></a> SetIsTransparent\(ComWrapper<ICamIpcFixtureComponentItem\>, bool\)

```csharp
public static void SetIsTransparent(this ComWrapper<ICamIpcFixtureComponentItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetIsUnique_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Boolean_"></a> SetIsUnique\(ComWrapper<ICamIpcFixtureComponentItem\>, bool\)

```csharp
public static void SetIsUnique(this ComWrapper<ICamIpcFixtureComponentItem> com, bool value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetMultiplyCount_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__System_Int32_"></a> SetMultiplyCount\(ComWrapper<ICamIpcFixtureComponentItem\>, int\)

```csharp
public static void SetMultiplyCount(this ComWrapper<ICamIpcFixtureComponentItem> com, int value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetSetupLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__STTypes_TST3DMatrix_"></a> SetSetupLCS\(ComWrapper<ICamIpcFixtureComponentItem\>, TST3DMatrix\)

```csharp
public static void SetSetupLCS(this ComWrapper<ICamIpcFixtureComponentItem> com, TST3DMatrix value)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

`value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_SetupLCS_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> SetupLCS\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static TST3DMatrix SetupLCS(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMIPC_DotnetHelper_FixtureComponentItemHelper_TransformMatrix_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcFixtureComponentItem__"></a> TransformMatrix\(ComWrapper<ICamIpcFixtureComponentItem\>\)

```csharp
public static TST3DMatrix TransformMatrix(this ComWrapper<ICamIpcFixtureComponentItem> com)
```

#### Parameters

`com` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcFixtureComponentItem](CAMIPC.ModelFormerTypes.ICamIpcFixtureComponentItem.md)\>

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

