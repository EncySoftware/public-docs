# <a id="CAMIPC_DotnetHelper_MainFormUiInfoHelper"></a> Class MainFormUiInfoHelper

Namespace: [CAMIPC.DotnetHelper](CAMIPC.DotnetHelper.md)  
Assembly: CAMIPC.DotnetHelper.dll  

Helper methods for [ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)

```csharp
public static class MainFormUiInfoHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MainFormUiInfoHelper](CAMIPC.DotnetHelper.MainFormUiInfoHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMIPC_DotnetHelper_MainFormUiInfoHelper_GetInstanceTagColor_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcMainFormUiInfo__"></a> GetInstanceTagColor\(ComWrapper<ICamIpcMainFormUiInfo\>\)

Background color of the instance tag; undefined when the text is empty

```csharp
public static int GetInstanceTagColor(this ComWrapper<ICamIpcMainFormUiInfo> uiInfoCom)
```

#### Parameters

`uiInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)\>

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_DotnetHelper_MainFormUiInfoHelper_GetInstanceTagText_CAMAPI_DotnetHelper_ComWrapper_CAMIPC_ApplicationMainForm_ICamIpcMainFormUiInfo__"></a> GetInstanceTagText\(ComWrapper<ICamIpcMainFormUiInfo\>\)

Text of the instance tag set through the API, shown in the header of prime; empty when none is set

```csharp
public static string GetInstanceTagText(this ComWrapper<ICamIpcMainFormUiInfo> uiInfoCom)
```

#### Parameters

`uiInfoCom` [ComWrapper](CAMAPI.DotnetHelper.ComWrapper-1.md)<[ICamIpcMainFormUiInfo](CAMIPC.ApplicationMainForm.ICamIpcMainFormUiInfo.md)\>

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

