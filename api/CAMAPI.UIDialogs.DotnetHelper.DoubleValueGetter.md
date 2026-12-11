# <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueGetter"></a> Class DoubleValueGetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IDoubleValueGetter](STCustomPropTypes.IDoubleValueGetter.md) to hide delegates

```csharp
public class DoubleValueGetter : IDoubleValueGetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DoubleValueGetter](CAMAPI.UIDialogs.DotnetHelper.DoubleValueGetter.md)

#### Implements

[IDoubleValueGetter](STCustomPropTypes.IDoubleValueGetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueGetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnGetDoubleValue_"></a> DoubleValueGetter\(OnGetDoubleValue\)

Wrapper over [IDoubleValueGetter](STCustomPropTypes.IDoubleValueGetter.md) to hide delegates

```csharp
public DoubleValueGetter(OnGetDoubleValue getter)
```

#### Parameters

`getter` [OnGetDoubleValue](CAMAPI.UIDialogs.DotnetHelper.OnGetDoubleValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueGetter_GetValue"></a> GetValue\(\)

Execute delegate to get double value

```csharp
public double GetValue()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

