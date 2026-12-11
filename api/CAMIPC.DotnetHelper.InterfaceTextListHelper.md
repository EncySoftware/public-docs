# <a id="CAMIPC_DotnetHelper_InterfaceTextListHelper"></a> Class InterfaceTextListHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcInterfaceTextList](CAMIPC.ApplicationMainForm.ICamIpcInterfaceTextList.md)

```csharp
public static class InterfaceTextListHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InterfaceTextListHelper](CAMIPC.DotnetHelper.InterfaceTextListHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_InterfaceTextListHelper_EnumerateTexts_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceTextList__"></a> EnumerateTexts\(ComWrapper<ICamIpcInterfaceTextList\>\)

Iterates over all texts in the list, nearest to the cursor first.
Each item is disposed by the enumerator after the caller's loop body — do not dispose manually.

```csharp
public static IEnumerable<ComWrapper<ICamIpcInterfaceText>> EnumerateTexts(this ComWrapper<ICamIpcInterfaceTextList> listCom)
```

#### Parameters

`listCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceTextList](CAMIPC.ApplicationMainForm.ICamIpcInterfaceTextList.md)\>

#### Returns

 [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable\-1)<[ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)\>\>

