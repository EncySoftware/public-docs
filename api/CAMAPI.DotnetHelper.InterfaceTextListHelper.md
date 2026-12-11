# <a id="CAMAPI_DotnetHelper_InterfaceTextListHelper"></a> Class InterfaceTextListHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiInterfaceTextList](CAMAPI.ApplicationMainForm.ICamApiInterfaceTextList.md)

```csharp
public static class InterfaceTextListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InterfaceTextListHelper](CAMAPI.DotnetHelper.InterfaceTextListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_InterfaceTextListHelper_EnumerateTexts_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInterfaceTextList__"></a> EnumerateTexts\(ComWrapper<ICamApiInterfaceTextList\>\)

Iterates over all texts in the list, nearest to the cursor first.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamApiInterfaceText>> EnumerateTexts(this ComWrapper<ICamApiInterfaceTextList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceTextList](CAMAPI.ApplicationMainForm.ICamApiInterfaceTextList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceText](CAMAPI.ApplicationMainForm.ICamApiInterfaceText.md)\>\>

