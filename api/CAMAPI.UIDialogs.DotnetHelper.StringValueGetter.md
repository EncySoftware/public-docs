# <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueGetter"></a> Class StringValueGetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IStringValueGetter](STCustomPropTypes.IStringValueGetter.md) to hide delegates

```csharp
public class StringValueGetter : IStringValueGetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StringValueGetter](CAMAPI.UIDialogs.DotnetHelper.StringValueGetter.md)

#### Implements

[IStringValueGetter](STCustomPropTypes.IStringValueGetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueGetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnGetStringValue_"></a> StringValueGetter\(OnGetStringValue\)

Wrapper over [IStringValueGetter](STCustomPropTypes.IStringValueGetter.md) to hide delegates

```csharp
public StringValueGetter(OnGetStringValue getter)
```

#### Parameters

`getter` [OnGetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnGetStringValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueGetter_GetValue"></a> GetValue\(\)

Execute delegate to get string value

```csharp
public string GetValue()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

