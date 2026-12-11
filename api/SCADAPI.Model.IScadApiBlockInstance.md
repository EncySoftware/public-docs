# <a id="SCADAPI_Model_IScadApiBlockInstance"></a> Interface IScadApiBlockInstance

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("220AC0C4-FDB0-4AB1-AB75-3BB608D2B331")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiBlockInstance
```

## Methods

### <a id="SCADAPI_Model_IScadApiBlockInstance_GetDefinition_CAMAPI_ResultStatus_TResultStatus__"></a> GetDefinition\(out TResultStatus\)

```csharp
IScadApiBlockDefinition GetDefinition(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [IScadApiBlockDefinition](SCADAPI.Model.IScadApiBlockDefinition.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiBlockInstanceInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockInstanceInfo](SCADAPI.Model.TScadApiBlockInstanceInfo.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_GetParameter_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetParameter\(int, out TResultStatus\)

```csharp
TScadApiBlockParameterInfo GetParameter(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockParameterInfo](SCADAPI.Model.TScadApiBlockParameterInfo.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_GetScale_CAMAPI_ResultStatus_TResultStatus__"></a> GetScale\(out TResultStatus\)

```csharp
TScadApiBlockScale GetScale(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiBlockScale](SCADAPI.Model.TScadApiBlockScale.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_IsParameterComputed_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> IsParameterComputed\(int, out TResultStatus\)

```csharp
bool IsParameterComputed(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="SCADAPI_Model_IScadApiBlockInstance_SetInsertPoint_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetInsertPoint\(double, double, out TResultStatus\)

```csharp
void SetInsertPoint(double InsertX, double InsertY, out TResultStatus Status)
```

#### Parameters

`InsertX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`InsertY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_SetParameter_System_Int32_System_String_CAMAPI_ResultStatus_TResultStatus__"></a> SetParameter\(int, string, out TResultStatus\)

```csharp
void SetParameter(int Index, string Expression, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Expression` [string](https://learn.microsoft.com/dotnet/api/system.string)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_SetRotation_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetRotation\(double, out TResultStatus\)

```csharp
void SetRotation(double Rotation, out TResultStatus Status)
```

#### Parameters

`Rotation` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

### <a id="SCADAPI_Model_IScadApiBlockInstance_SetScale_System_Double_System_Double_CAMAPI_ResultStatus_TResultStatus__"></a> SetScale\(double, double, out TResultStatus\)

```csharp
void SetScale(double ScaleX, double ScaleY, out TResultStatus Status)
```

#### Parameters

`ScaleX` [double](https://learn.microsoft.com/dotnet/api/system.double)

`ScaleY` [double](https://learn.microsoft.com/dotnet/api/system.double)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

