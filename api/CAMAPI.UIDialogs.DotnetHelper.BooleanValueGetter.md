# <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueGetter"></a> Class BooleanValueGetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md) to hide delegates

```csharp
public class BooleanValueGetter : IBooleanValueGetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BooleanValueGetter](CAMAPI.UIDialogs.DotnetHelper.BooleanValueGetter.md)

#### Implements

[IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueGetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnGetBooleanValue_"></a> BooleanValueGetter\(OnGetBooleanValue\)

Wrapper over [IBooleanValueGetter](STCustomPropTypes.IBooleanValueGetter.md) to hide delegates

```csharp
public BooleanValueGetter(OnGetBooleanValue getter)
```

#### Parameters

`getter` [OnGetBooleanValue](CAMAPI.UIDialogs.DotnetHelper.OnGetBooleanValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueGetter_GetValue"></a> GetValue\(\)

Execute delegate to get Boolean value

```csharp
public bool GetValue()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

