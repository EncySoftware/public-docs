# <a id="CAMAPI_UIDialogs_DotnetHelper_MessageBoxHelper"></a> Class MessageBoxHelper

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Static methods to make it easier to show message boxes

```csharp
public static class MessageBoxHelper
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[MessageBoxHelper](CAMAPI.UIDialogs.DotnetHelper.MessageBoxHelper.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_MessageBoxHelper_BuildButtons_CAMAPI_UIDialogs_TUIButtonType___"></a> BuildButtons\(params TUIButtonType\[\]\)

Build value provided as parameter in [MessageBox(string, TMessageDialogType, ushort, TUIButtonType, string)](CAMAPI.UIDialogs.ICAMAPI_UIDialogsHelper.md#CAMAPI_UIDialogs_ICAMAPI_UIDialogsHelper_MessageBox_System_String_CAMAPI_UIDialogs_TMessageDialogType_System_UInt16_CAMAPI_UIDialogs_TUIButtonType_System_String_) as enum of buttons,
because we can't use set of [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md) (exceeds 255)

```csharp
public static ushort BuildButtons(params TUIButtonType[] buttons)
```

#### Parameters

`buttons` [TUIButtonType](CAMAPI.UIDialogs.TUIButtonType.md)\[\]

#### Returns

 [ushort](https://learn.microsoft.com/dotnet/api/system.uint16)

