# <a id="CAMAPI_ModelFormerTypes_ICamApiFacesArrayModelItem"></a> Interface ICamApiFacesArrayModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[Guid("4D9FF13B-6BBA-41FC-96C5-EC006216701B")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiFacesArrayModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiFacesArrayModelItem_SupportedFaceTypes"></a> SupportedFaceTypes

```csharp
int SupportedFaceTypes { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiFacesArrayModelItem_GetFaceList_STTypes_TST3DMatrix_"></a> GetFaceList\(TST3DMatrix\)

```csharp
ICamApiFaceList GetFaceList(TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

