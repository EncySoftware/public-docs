# <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor"></a> Interface ICMAPITurnGeneratrixExtractor

Namespace: [CAMAPI.GeomModel](CAMAPI.GeomModel.md)  
Assembly: CAMAPI.GeomModel.dll  

```csharp
[Guid("81732D23-7FF7-4411-8017-EB4E62D1CE79")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICMAPITurnGeneratrixExtractor
```

## Properties

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_NeedCloseToAxis"></a> NeedCloseToAxis

```csharp
bool NeedCloseToAxis { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_NeedJoinCurves"></a> NeedJoinCurves

```csharp
bool NeedJoinCurves { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_Receiver"></a> Receiver

```csharp
ICamApiAbstractCurveReceiver Receiver { get; set; }
```

#### Property Value

 [ICamApiAbstractCurveReceiver](CAMAPI.CurveTypes.ICamApiAbstractCurveReceiver.md)

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_SewTolerance"></a> SewTolerance

```csharp
double SewTolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_Tolerance"></a> Tolerance

```csharp
double Tolerance { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_TurnAxis"></a> TurnAxis

```csharp
TST5DPoint TurnAxis { get; set; }
```

#### Property Value

 [TST5DPoint](STTypes.TST5DPoint.md)

## Methods

### <a id="CAMAPI_GeomModel_ICMAPITurnGeneratrixExtractor_MakeGeneratrixForNode_CAMAPI_GeomModel_ICAMAPIGeometryTreeNode_CAMAPI_ResultStatus_TResultStatus__"></a> MakeGeneratrixForNode\(ICAMAPIGeometryTreeNode, out TResultStatus\)

```csharp
void MakeGeneratrixForNode(ICAMAPIGeometryTreeNode Node, out TResultStatus ret)
```

#### Parameters

`Node` [ICAMAPIGeometryTreeNode](CAMAPI.GeomModel.ICAMAPIGeometryTreeNode.md)

`ret` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

