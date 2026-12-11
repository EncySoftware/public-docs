# <a id="CAMAPI_DotnetHelper_CustomAttributeClassListHelper"></a> Class CustomAttributeClassListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)

```csharp
public static class CustomAttributeClassListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomAttributeClassListHelper](CAMAPI.DotnetHelper.CustomAttributeClassListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomAttributeClassListHelper_Caption_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeClassList__System_Int32_"></a> Caption\(ComWrapper<ICamApiCustomAttributeClassList\>, int\)

User friendly caption of attribute class.

```csharp
public static string Caption(this ComWrapper<ICamApiCustomAttributeClassList> classList, int index)
```

#### Parameters

`classList` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_CustomAttributeClassListHelper_ClassCount_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeClassList__"></a> ClassCount\(ComWrapper<ICamApiCustomAttributeClassList\>\)

Count of classes in the list.

```csharp
public static int ClassCount(this ComWrapper<ICamApiCustomAttributeClassList> classList)
```

#### Parameters

`classList` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_CustomAttributeClassListHelper_Name_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_CustomAttributes_ICamApiCustomAttributeClassList__System_Int32_"></a> Name\(ComWrapper<ICamApiCustomAttributeClassList\>, int\)

Name of attribute class.

```csharp
public static string Name(this ComWrapper<ICamApiCustomAttributeClassList> classList, int index)
```

#### Parameters

`classList` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiCustomAttributeClassList](CAMAPI.CustomAttributes.ICamApiCustomAttributeClassList.md)\>

`index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

