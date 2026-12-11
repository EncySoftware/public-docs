# <a id="CAMAPI_DotnetHelper_CustomAttributeFloatBoundsHelper"></a> Class CustomAttributeFloatBoundsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)

```csharp
public static class CustomAttributeFloatBoundsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeFloatBoundsHelper](CAMAPI.DotnetHelper.CustomAttributeFloatBoundsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeFloatBoundsHelper_Max_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeFloatBounds__"></a> Max\(ComWrapper<ICamApiCustomAttributeFloatBounds\>\)

Upper bound for attribute values.

```csharp
public static double Max(this ComWrapper<ICamApiCustomAttributeFloatBounds> bounds)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributeFloatBoundsHelper_Min_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeFloatBounds__"></a> Min\(ComWrapper<ICamApiCustomAttributeFloatBounds\>\)

Lower bound for attribute values.

```csharp
public static double Min(this ComWrapper<ICamApiCustomAttributeFloatBounds> bounds)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)\>

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributeFloatBoundsHelper_SetMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeFloatBounds__System_Double_"></a> SetMax\(ComWrapper<ICamApiCustomAttributeFloatBounds\>, double\)

Upper bound for attribute values.

```csharp
public static void SetMax(this ComWrapper<ICamApiCustomAttributeFloatBounds> bounds, double value)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_DotnetHelper_CustomAttributeFloatBoundsHelper_SetMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeFloatBounds__System_Double_"></a> SetMin\(ComWrapper<ICamApiCustomAttributeFloatBounds\>, double\)

Lower bound for attribute values.

```csharp
public static void SetMin(this ComWrapper<ICamApiCustomAttributeFloatBounds> bounds, double value)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeFloatBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeFloatBounds.md)\>

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

