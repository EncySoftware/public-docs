# <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueSetter"></a> Class IntegerValueSetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper for delegate to fill integer value, reading from UI

```csharp
public class IntegerValueSetter : IIntegerValueSetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[IntegerValueSetter](CAMAPI.UIDialogs.DotnetHelper.IntegerValueSetter.md)

#### Implements

[IIntegerValueSetter](STCustomPropTypes.IIntegerValueSetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueSetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnSetIntegerValue_"></a> IntegerValueSetter\(OnSetIntegerValue\)

Wrapper for delegate to fill int value, reading from UI

```csharp
public IntegerValueSetter(OnSetIntegerValue setter)
```

#### Parameters

`setter` [OnSetIntegerValue](CAMAPI.UIDialogs.DotnetHelper.OnSetIntegerValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_IntegerValueSetter_SetValue_System_Int32_"></a> SetValue\(int\)

Execute delegate to put int value

```csharp
public void SetValue(int value)
```

#### Parameters

`value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

