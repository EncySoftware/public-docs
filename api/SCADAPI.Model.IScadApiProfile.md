# <a id="SCADAPI_Model_IScadApiProfile"></a> Interface IScadApiProfile

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("FEC86FB3-7F8F-4B91-BB68-9C9E4A63C70F")]
public interface IScadApiProfile
```

## Methods

### <a id="SCADAPI_Model_IScadApiProfile_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiProfileInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiProfileInfo](SCADAPI.Model.TScadApiProfileInfo.md)

### <a id="SCADAPI_Model_IScadApiProfile_GetSegment_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSegment\(int, out TResultStatus\)

```csharp
IScadApiObject GetSegment(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

### <a id="SCADAPI_Model_IScadApiProfile_SetGeometry_SCADAPI_Model_IScadApiProfileGeometry_CAMAPI_ResultStatus_TResultStatus__"></a> SetGeometry\(IScadApiProfileGeometry, out TResultStatus\)

```csharp
void SetGeometry(IScadApiProfileGeometry Geometry, out TResultStatus Status)
```

#### Parameters

`Geometry` [IScadApiProfileGeometry](SCADAPI.Model.IScadApiProfileGeometry.md)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

