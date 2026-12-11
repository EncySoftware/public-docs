# <a id="CAMAPI_DotnetHelper_InterfaceTextHelper"></a> Class InterfaceTextHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiInterfaceText](CAMAPI.ApplicationMainForm.ICamApiInterfaceText.md)

```csharp
public static class InterfaceTextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InterfaceTextHelper](CAMAPI.DotnetHelper.InterfaceTextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_InterfaceTextHelper_GetKeys_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInterfaceText__"></a> GetKeys\(ComWrapper<ICamApiInterfaceText\>\)

Keys of the dictionary strings the text may be taken from, the most likely first

```csharp
public static IReadOnlyList<string> GetKeys(this ComWrapper<ICamApiInterfaceText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceText](CAMAPI.ApplicationMainForm.ICamApiInterfaceText.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMAPI_DotnetHelper_InterfaceTextHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInterfaceText__"></a> GetText\(ComWrapper<ICamApiInterfaceText\>\)

Text as the interface shows it

```csharp
public static string GetText(this ComWrapper<ICamApiInterfaceText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceText](CAMAPI.ApplicationMainForm.ICamApiInterfaceText.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_DotnetHelper_InterfaceTextHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiInterfaceText__System_String_System_String_"></a> SetText\(ComWrapper<ICamApiInterfaceText\>, string, string\)

Give the key a new value in the dictionary of its application until the application is closed and
re-read the interface. The text shows the new value when it is really taken from this key.
Throws when the key is not one of Keys, the value does not fit or the window did not answer in time.
Returns "", or why the window of the text shows the new value only when it is opened again

```csharp
public static string SetText(this ComWrapper<ICamApiInterfaceText> textCom, string key, string value)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiInterfaceText](CAMAPI.ApplicationMainForm.ICamApiInterfaceText.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

