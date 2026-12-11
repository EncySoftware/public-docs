# <a id="CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem"></a> Interface ICamApiTwoPointsModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("5B51E552-13FA-4829-BD28-051D80A5B8E4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTwoPointsModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem_FirstPoint"></a> FirstPoint

```csharp
TST3DPoint FirstPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem_LCS"></a> LCS

```csharp
TST3DMatrix LCS { get; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ModelFormerTypes_ICamApiTwoPointsModelItem_SecondPoint"></a> SecondPoint

```csharp
TST3DPoint SecondPoint { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

