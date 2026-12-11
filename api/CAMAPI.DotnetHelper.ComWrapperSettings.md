# <a id="CAMAPI_DotnetHelper_ComWrapperSettings"></a> Class ComWrapperSettings

Namespace: [CAMAPI.DotnetHelper](CAMAPI.DotnetHelper.md)  
Assembly: CAMAPI.DotnetHelper.dll  

Global settings for COM wrapper

```csharp
public static class ComWrapperSettings
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ComWrapperSettings](CAMAPI.DotnetHelper.ComWrapperSettings.md)

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

## Properties

### <a id="CAMAPI_DotnetHelper_ComWrapperSettings_ApplicationApartmentState"></a> ApplicationApartmentState

Value of apartment state for COM objects. Default is MTA, because providing STA adds some specific logic.
However, in WPF using STA is required, so it should be set to STA

```csharp
public static ApartmentState ApplicationApartmentState { get; set; }
```

#### Property Value

 [ApartmentState](https://learn.microsoft.com/dotnet/api/system.threading.apartmentstate)

