# <a id="CAMAPI_DotnetHelper_ListStringHelper"></a> Class ListStringHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [IListString](CAMAPI.Generic.List.IListString.md)

```csharp
public static class ListStringHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ListStringHelper](CAMAPI.DotnetHelper.ListStringHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_ListStringHelper_AsEnumerable_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_Generic_List_IListString__"></a> AsEnumerable\(ComWrapper<IListString\>\)

[List](CAMAPI.Generic.List.md) all string items in the list, releasing the COM object when done

```csharp
public static IEnumerable<string> AsEnumerable(this ComWrapper<IListString> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[IListString](CAMAPI.Generic.List.IListString.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

