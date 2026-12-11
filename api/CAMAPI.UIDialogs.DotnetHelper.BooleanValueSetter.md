# <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueSetter"></a> Class BooleanValueSetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper for delegate to fill boolean value, reading from UI

```csharp
public class BooleanValueSetter : IBooleanValueSetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[BooleanValueSetter](CAMAPI.UIDialogs.DotnetHelper.BooleanValueSetter.md)

#### Implements

[IBooleanValueSetter](STCustomPropTypes.IBooleanValueSetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueSetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnSetBooleanValue_"></a> BooleanValueSetter\(OnSetBooleanValue\)

Wrapper for delegate to fill boolean value, reading from UI

```csharp
public BooleanValueSetter(OnSetBooleanValue setter)
```

#### Parameters

`setter` [OnSetBooleanValue](CAMAPI.UIDialogs.DotnetHelper.OnSetBooleanValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_BooleanValueSetter_SetValue_System_Boolean_"></a> SetValue\(bool\)

Execute delegate to put boolean value

```csharp
public void SetValue(bool value)
```

#### Parameters

`value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

