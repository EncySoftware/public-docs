# <a id="CAMAPI_Application_ICamApiApplicationSingleton"></a> Interface ICamApiApplicationSingleton

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8F552E54-6D24-4DEF-84B9-F553D693E8D2")]
public interface ICamApiApplicationSingleton
```

## Methods

### <a id="CAMAPI_Application_ICamApiApplicationSingleton_GetApplication_CAMAPI_ResultStatus_TResultStatus__"></a> GetApplication\(out TResultStatus\)

```csharp
ICamApiApplication GetApplication(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiApplication](CAMAPI.Application.ICamApiApplication.md)

### <a id="CAMAPI_Application_ICamApiApplicationSingleton_GetCurrentOperation_CAMAPI_ResultStatus_TResultStatus__"></a> GetCurrentOperation\(out TResultStatus\)

```csharp
ICamApiTechOperation GetCurrentOperation(out TResultStatus ResultStatus)
```

#### Parameters

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [ICamApiTechOperation](CAMAPI.TechOperation.ICamApiTechOperation.md)

