# <a id="SCADAPI_Model_IScadApiSpaceCurve"></a> Interface IScadApiSpaceCurve

Namespace: [SCADAPI.Model](SCADAPI.Model.md)  
Assembly: SCADAPI.Model.dll  

```csharp
[Guid("7B3358B3-0D2B-4295-B31A-EE409CF6BBD9")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IScadApiSpaceCurve
```

## Methods

### <a id="SCADAPI_Model_IScadApiSpaceCurve_GetInfo_CAMAPI_ResultStatus_TResultStatus__"></a> GetInfo\(out TResultStatus\)

```csharp
TScadApiSpaceCurveInfo GetInfo(out TResultStatus Status)
```

#### Parameters

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveInfo](SCADAPI.Model.TScadApiSpaceCurveInfo.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurve_GetNode_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetNode\(int, out TResultStatus\)

```csharp
TScadApiSpaceCurveNode GetNode(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveNode](SCADAPI.Model.TScadApiSpaceCurveNode.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurve_GetPoint_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetPoint\(int, out TResultStatus\)

```csharp
TST3DPoint GetPoint(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="SCADAPI_Model_IScadApiSpaceCurve_GetSource_System_Int32_CAMAPI_ResultStatus_TResultStatus__"></a> GetSource\(int, out TResultStatus\)

```csharp
TScadApiSpaceCurveSource GetSource(int Index, out TResultStatus Status)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Status` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

#### Returns

 [TScadApiSpaceCurveSource](SCADAPI.Model.TScadApiSpaceCurveSource.md)

