# <a id="CAMAPI_DotnetHelper_XMLPropAttributesEnumeratorHelper"></a> Class XMLPropAttributesEnumeratorHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IST\_XMLPropAttributesEnumerator](STXMLPropTypes.IST_XMLPropAttributesEnumerator.md)

```csharp
public static class XMLPropAttributesEnumeratorHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[XMLPropAttributesEnumeratorHelper](CAMAPI.DotnetHelper.XMLPropAttributesEnumeratorHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_XMLPropAttributesEnumeratorHelper_GetCurrentKey_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropAttributesEnumerator__"></a> GetCurrentKey\(ComWrapper<IST\_XMLPropAttributesEnumerator\>\)

Get current key.

```csharp
public static string GetCurrentKey(this ComWrapper<IST_XMLPropAttributesEnumerator> XMLPropAttrEnumCom)
```

#### Parameters

`XMLPropAttrEnumCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesEnumerator](STXMLPropTypes.IST_XMLPropAttributesEnumerator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropAttributesEnumeratorHelper_GetCurrentValue_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropAttributesEnumerator__"></a> GetCurrentValue\(ComWrapper<IST\_XMLPropAttributesEnumerator\>\)

Get current value.

```csharp
public static string GetCurrentValue(this ComWrapper<IST_XMLPropAttributesEnumerator> XMLPropAttrEnumCom)
```

#### Parameters

`XMLPropAttrEnumCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesEnumerator](STXMLPropTypes.IST_XMLPropAttributesEnumerator.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_XMLPropAttributesEnumeratorHelper_MoveNext_CAMAPI_DotnetHelper_ComWrapper_STXMLPropTypes_IST_XMLPropAttributesEnumerator__"></a> MoveNext\(ComWrapper<IST\_XMLPropAttributesEnumerator\>\)

Move to next attribute

```csharp
public static bool MoveNext(this ComWrapper<IST_XMLPropAttributesEnumerator> XMLPropAttrEnumCom)
```

#### Parameters

`XMLPropAttrEnumCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IST\_XMLPropAttributesEnumerator](STXMLPropTypes.IST_XMLPropAttributesEnumerator.md)\>

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

