# <a id="CAMAPI_DotnetHelper_CustomAttributeIntegerBoundsHelper"></a> Class CustomAttributeIntegerBoundsHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)

```csharp
public static class CustomAttributeIntegerBoundsHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeIntegerBoundsHelper](CAMAPI.DotnetHelper.CustomAttributeIntegerBoundsHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeIntegerBoundsHelper_Max_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeIntegerBounds__"></a> Max\(ComWrapper<ICamApiCustomAttributeIntegerBounds\>\)

Upper bound for attribute values.

```csharp
public static int Max(this ComWrapper<ICamApiCustomAttributeIntegerBounds> bounds)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributeIntegerBoundsHelper_Min_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeIntegerBounds__"></a> Min\(ComWrapper<ICamApiCustomAttributeIntegerBounds\>\)

Lower bound for attribute values.

```csharp
public static int Min(this ComWrapper<ICamApiCustomAttributeIntegerBounds> bounds)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributeIntegerBoundsHelper_SetMax_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeIntegerBounds__System_Int32_"></a> SetMax\(ComWrapper<ICamApiCustomAttributeIntegerBounds\>, int\)

Upper bound for attribute values.

```csharp
public static void SetMax(this ComWrapper<ICamApiCustomAttributeIntegerBounds> bounds, int value)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributeIntegerBoundsHelper_SetMin_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeIntegerBounds__System_Int32_"></a> SetMin\(ComWrapper<ICamApiCustomAttributeIntegerBounds\>, int\)

Lower bound for attribute values.

```csharp
public static void SetMin(this ComWrapper<ICamApiCustomAttributeIntegerBounds> bounds, int value)
```

#### Parameters

`bounds` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeIntegerBounds](CAMAPI.CustomAttributes.ICamApiCustomAttributeIntegerBounds.md)\>

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

