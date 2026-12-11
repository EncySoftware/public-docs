# <a id="CAMAPI_UIDialogs_DotnetHelper_PropIteratorGetter"></a> Class PropIteratorGetter

Namespace: [CAMAPI.UIDialogs.DotnetHelper](CAMAPI.UIDialogs.DotnetHelper.md)  
Assembly: CAMAPI.UIDialogs.DotnetHelper.dll  

Wrapper over [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md) to hide delegates

```csharp
public class PropIteratorGetter : IPropIteratorGetter
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[PropIteratorGetter](CAMAPI.UIDialogs.DotnetHelper.PropIteratorGetter.md)

#### Implements

[IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Constructors

### <a id="CAMAPI_UIDialogs_DotnetHelper_PropIteratorGetter__ctor_CAMAPI_UIDialogs_DotnetHelper_OnGetPropIterator_"></a> PropIteratorGetter\(OnGetPropIterator\)

Wrapper over [IPropIteratorGetter](CAMAPI.UIDialogs.IPropIteratorGetter.md) to hide delegates

```csharp
public PropIteratorGetter(OnGetPropIterator getter)
```

#### Parameters

`getter` [OnGetPropIterator](CAMAPI.UIDialogs.DotnetHelper.OnGetPropIterator.md)

## Methods

### <a id="CAMAPI_UIDialogs_DotnetHelper_PropIteratorGetter_GetValue"></a> GetValue\(\)

Return wrapped prop iterator

```csharp
public IST_CustomPropIterator GetValue()
```

#### Returns

 [IST\_CustomPropIterator](STCustomPropTypes.IST_CustomPropIterator.md)

