# <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueGetter"></a> Class IntegerValueGetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IIntegerValueGetter](STCustomPropTypes.IIntegerValueGetter.md) to hide delegates

```csharp
public class IntegerValueGetter : IIntegerValueGetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IntegerValueGetter](CAMAPI.UIDialogs.DotnetHelper.IntegerValueGetter.md)

#### Implements

[IIntegerValueGetter](STCustomPropTypes.IIntegerValueGetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueGetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnGetIntegerValue_"></a> IntegerValueGetter\(OnGetIntegerValue\)

Wrapper over [IIntegerValueGetter](STCustomPropTypes.IIntegerValueGetter.md) to hide delegates

```csharp
public IntegerValueGetter(OnGetIntegerValue getter)
```

#### Parameters

`getter` [OnGetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnGetIntegerValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueGetter_GetValue"></a> GetValue\(\)

Execute delegate to get Integer value

```csharp
public int GetValue()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

