# <a id="CAMAPI_DotnetHelper_CustomPropIteratorHelper"></a> Class CustomPropIteratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper functions for [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

```csharp
public static class CustomPropIteratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CustomPropIteratorHelper](CAMAPI.DotnetHelper.CustomPropIteratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_CustomPropIteratorHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_STCustomPropTypes_IST_CustomPropIterator__"></a> AsEnumerable\(ComWrapper<IST\_CustomPropIterator\>\)

Iterator of operation properties

```csharp
public static IEnumerable<ComWrapper<IST_CustomProp>> AsEnumerable(this ComWrapper<IST_CustomPropIterator> it)
```

#### Parameters

`it` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_CustomProp](STCustomPropTypes.IST_CustomProp.md)\>\>

