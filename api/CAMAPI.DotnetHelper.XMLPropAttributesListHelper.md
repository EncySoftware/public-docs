# <a id="CAMAPI_DotnetHelper_XMLPropAttributesListHelper"></a> Class XMLPropAttributesListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IST\_XMLPropAttributesList](STXMLPropTypes.IST_XMLPropAttributesList.md)

```csharp
public static class XMLPropAttributesListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[XMLPropAttributesListHelper](CAMAPI.DotnetHelper.XMLPropAttributesListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_XMLPropAttributesListHelper_GetAttributesCount_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropAttributesList__"></a> GetAttributesCount\(ComWrapper<IST\_XMLPropAttributesList\>\)

Get the count of attributes.

```csharp
public static int GetAttributesCount(this ComWrapper<IST_XMLPropAttributesList> XMLPropAttrCom)
```

#### Parameters

`XMLPropAttrCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesList](STXMLPropTypes.IST_XMLPropAttributesList.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_XMLPropAttributesListHelper_GetAttributesEnumerator_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropAttributesList__"></a> GetAttributesEnumerator\(ComWrapper<IST\_XMLPropAttributesList\>\)

Get attributes enumerator.

```csharp
public static ComWrapper<IST_XMLPropAttributesEnumerator> GetAttributesEnumerator(this ComWrapper<IST_XMLPropAttributesList> XMLPropAttrCom)
```

#### Parameters

`XMLPropAttrCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesList](STXMLPropTypes.IST_XMLPropAttributesList.md)\>

#### Returns

 [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesEnumerator](STXMLPropTypes.IST_XMLPropAttributesEnumerator.md)\>

