# <a id="CAMAPI_DotnetHelper_MainFormUiInfoHelper"></a> Class MainFormUiInfoHelper

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Helper methods for [ICamApiMainFormUiInfo](CAMAPI.ApplicationMainForm.ICamApiMainFormUiInfo.md)

```csharp
public static class MainFormUiInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MainFormUiInfoHelper](CAMAPI.DotnetHelper.MainFormUiInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_DotnetHelper_MainFormUiInfoHelper_GetInstanceTagColor_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiMainFormUiInfo__"></a> GetInstanceTagColor\(ComWrapper<ICamApiMainFormUiInfo\>\)

Background color of the instance tag; undefined when the text is empty

```csharp
public static int GetInstanceTagColor(this ComWrapper<ICamApiMainFormUiInfo> uiInfoCom)
```

#### Parameters

`uiInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMainFormUiInfo](CAMAPI.ApplicationMainForm.ICamApiMainFormUiInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_DotnetHelper_MainFormUiInfoHelper_GetInstanceTagText_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_ApplicationMainForm_ICamApiMainFormUiInfo__"></a> GetInstanceTagText\(ComWrapper<ICamApiMainFormUiInfo\>\)

Text of the instance tag set through the API, shown in the header of prime; empty when none is set

```csharp
public static string GetInstanceTagText(this ComWrapper<ICamApiMainFormUiInfo> uiInfoCom)
```

#### Parameters

`uiInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper\-1.md)<[ICamApiMainFormUiInfo](CAMAPI.ApplicationMainForm.ICamApiMainFormUiInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

