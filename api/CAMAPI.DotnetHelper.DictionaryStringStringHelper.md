# <a id="CAMAPI_DotnetHelper_DictionaryStringStringHelper"></a> Class DictionaryStringStringHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IDictionaryStringString](CAMAPI.Generic.Dictionary.IDictionaryStringString.md)

```csharp
public static class DictionaryStringStringHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DictionaryStringStringHelper](CAMAPI.DotnetHelper.DictionaryStringStringHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_DictionaryStringStringHelper_ToDictionary_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_Dictionary_IDictionaryStringString__"></a> ToDictionary\(ComWrapper<IDictionaryStringString\>\)

Convert COM dictionary to a plain C# dictionary, releasing all COM objects when done

```csharp
public static Dictionary<string, string> ToDictionary(this ComWrapper<IDictionaryStringString> dictCom)
```

#### Parameters

`dictCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IDictionaryStringString](CAMAPI.Generic.Dictionary.IDictionaryStringString.md)\>

#### Returns

 [Dictionary](https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary\-2)<[string](https://learn.microsoft.com/dotnet/api/system.string), [string](https://learn.microsoft.com/dotnet/api/system.string)\>

