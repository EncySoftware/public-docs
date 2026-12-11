# <a id="SCADAPI_Model_IScadApiBlockDefinition"></a> Interface IScadApiBlockDefinition

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("E11D041E-1850-4017-A1DC-EF49C75E7910")]
public interface IScadApiBlockDefinition
```

## Methods

### <a id="SCADAPI_Model_IScadApiBlockDefinition_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiBlockDefinitionInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockDefinitionInfo](SCADAPI.Model.TScadApiBlockDefinitionInfo.md)

### <a id="SCADAPI_Model_IScadApiBlockDefinition_Insert_System_Int64_System_Double_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> Insert\(long, double, double, double, out TResultStatus\)

```csharp
IScadApiObject Insert(long PlaneId, double X, double Y, double Rotation, out TResultStatus Status)
```

#### Parameters

`PlaneId` [long](https://learn.microsoft.com/dotnet/api/system.int64)

`X` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Y` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiObject](SCADAPI.Model.IScadApiObject.md)

