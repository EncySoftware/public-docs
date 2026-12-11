# <a id="CAMIPC_DotnetHelper_InterfaceTextHelper"></a> Class InterfaceTextHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)

```csharp
public static class InterfaceTextHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[InterfaceTextHelper](CAMIPC.DotnetHelper.InterfaceTextHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_InterfaceTextHelper_GetKeys_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceText__"></a> GetKeys\(ComWrapper<ICamIpcInterfaceText\>\)

Keys of the dictionary strings the text may be taken from, the most likely first

```csharp
public static IReadOnlyList<string> GetKeys(this ComWrapper<ICamIpcInterfaceText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)\>

#### Returns

 [IReadOnlyList](https://learn.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist\-1)<[string](https://learn.microsoft.com/dotnet/api/system.string)\>

### <a id="CAMIPC_DotnetHelper_InterfaceTextHelper_GetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceText__"></a> GetText\(ComWrapper<ICamIpcInterfaceText\>\)

Text as the interface shows it

```csharp
public static string GetText(this ComWrapper<ICamIpcInterfaceText> textCom)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_InterfaceTextHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceText__System_String_System_String_"></a> SetText\(ComWrapper<ICamIpcInterfaceText\>, string, string\)

Give the key a new value in the dictionary of its application until the application is closed and
re-read the interface. The text shows the new value when it is really taken from this key.
Throws when the key is not one of Keys, the value does not fit or the window did not answer in time.
Returns "", or why the window of the text shows the new value only when it is opened again

```csharp
public static string SetText(this ComWrapper<ICamIpcInterfaceText> textCom, string key, string value)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_DotnetHelper_InterfaceTextHelper_TrySetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceText__System_String_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> TrySetText\(ComWrapper<ICamIpcInterfaceText\>, string, string, out TResultStatus\)

Give the key a new value as [SetText(ComWrapper\<ICamIpcInterfaceText\>, string, string)](CAMIPC.DotnetHelper.InterfaceTextHelper.md#CAMIPC_DotnetHelper_InterfaceTextHelper_SetText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcInterfaceText__System_String_System_String_) does; false with the reason in
<code class="paramref">status</code> when the value is refused, and then nothing changes

```csharp
public static bool TrySetText(this ComWrapper<ICamIpcInterfaceText> textCom, string key, string value, out TResultStatus status)
```

#### Parameters

`textCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcInterfaceText](CAMIPC.ApplicationMainForm.ICamIpcInterfaceText.md)\>

`key` [string](https://learn.microsoft.com/dotnet/api/system.string)

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

