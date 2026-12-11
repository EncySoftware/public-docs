# <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueSetter"></a> Class StringValueSetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper for delegate to fill string value, reading from UI

```csharp
public class StringValueSetter : IStringValueSetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[StringValueSetter](CAMAPI.UIDialogs.DotnetHelper.StringValueSetter.md)

#### Implements

[IStringValueSetter](STCustomPropTypes.IStringValueSetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueSetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnSetStringValue_"></a> StringValueSetter\(OnSetStringValue\)

Wrapper for delegate to fill string value, reading from UI

```csharp
public StringValueSetter(OnSetStringValue setter)
```

#### Parameters

`setter` [OnSetStringValue](CAMAPI.UIDialogs.DotnetHelper.OnSetStringValue.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_StringValueSetter_SetValue_System_String_"></a> SetValue\(string\)

Execute delegate to put string value

```csharp
public void SetValue(string value)
```

#### Parameters

`value` [string](https://learn.microsoft.com/dotnet/api/system.string)

