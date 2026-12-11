# <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueSetter"></a> Class DoubleValueSetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper for delegate to fill double value, reading from UI

```csharp
public class DoubleValueSetter : IDoubleValueSetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[DoubleValueSetter](CAMAPI.UIDialogs.DotnetHelper.DoubleValueSetter.md)

#### Implements

[IDoubleValueSetter](STCustomPropTypes.IDoubleValueSetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueSetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnSetDoubleValue_"></a> DoubleValueSetter\(OnSetDoubleValue\)

Wrapper for delegate to fill double value, reading from UI

```csharp
public DoubleValueSetter(OnSetDoubleValue setter)
```

#### Parameters

`setter` [OnSetDoubleValue](CAMAPI.UIDialogs.DotnetHelper.OnSetDoubleValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_DoubleValueSetter_SetValue_System_Double_"></a> SetValue\(double\)

Execute delegate to put double value

```csharp
public void SetValue(double value)
```

#### Parameters

`value` [double](https://learn.microsoft.com/dotnet/api/system.double)

