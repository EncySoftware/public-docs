# <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper"></a> Class ProjectCurveModelItemHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)

```csharp
public static class ProjectCurveModelItemHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ProjectCurveModelItemHelper](CAMIPC.DotnetHelper.ProjectCurveModelItemHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_Compensated_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__"></a> Compensated\(ComWrapper<ICamIpcProjectCurveModelItem\>\)

Tool radius compensation is applied to this curve (XML field UseSide, UI caption "Compensated")

```csharp
public static bool Compensated(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_Is5DCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__"></a> Is5DCurve\(ComWrapper<ICamIpcProjectCurveModelItem\>\)

Whether the curve is treated as a 5-axis curve

```csharp
public static bool Is5DCurve(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_ProjectMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__"></a> ProjectMethod\(ComWrapper<ICamIpcProjectCurveModelItem\>\)

Method used to project the curve onto the surface

```csharp
public static TModelFormerProjectMethod ProjectMethod(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

#### Returns

 [TModelFormerProjectMethod](CAMIPC.ModelFormerTypes.TModelFormerProjectMethod.md)

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_SetCompensated_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__System_Boolean_"></a> SetCompensated\(ComWrapper<ICamIpcProjectCurveModelItem\>, bool\)

Set tool radius compensation flag

```csharp
public static void SetCompensated(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_SetIs5DCurve_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__System_Boolean_"></a> SetIs5DCurve\(ComWrapper<ICamIpcProjectCurveModelItem\>, bool\)

Set whether the curve is treated as a 5-axis curve

```csharp
public static void SetIs5DCurve(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom, bool value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_DotnetHelper_ProjectCurveModelItemHelper_SetProjectMethod_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ModelFormerTypes_ICamIpcProjectCurveModelItem__CAMIPC_ModelFormerTypes_TModelFormerProjectMethod_"></a> SetProjectMethod\(ComWrapper<ICamIpcProjectCurveModelItem\>, TModelFormerProjectMethod\)

Set method used to project the curve onto the surface

```csharp
public static void SetProjectMethod(this ComWrapper<ICamIpcProjectCurveModelItem> itemCom, TModelFormerProjectMethod value)
```

#### Parameters

`itemCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcProjectCurveModelItem](CAMIPC.ModelFormerTypes.ICamIpcProjectCurveModelItem.md)\>

`value` [TModelFormerProjectMethod](CAMIPC.ModelFormerTypes.TModelFormerProjectMethod.md)

