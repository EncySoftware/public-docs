# <a id="CAMAPI_ModelFormerTypes_ICamApiMeshesArrayModelItem"></a> Interface ICamApiMeshesArrayModelItem

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C169A3C7-2374-4D70-B493-ABC62D7A8B01")]
public interface ICamApiMeshesArrayModelItem
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiMeshesArrayModelItem_SupportedFaceTypes"></a> SupportedFaceTypes

```csharp
int SupportedFaceTypes { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiMeshesArrayModelItem_GetFaceList_STTypes_TST3DMatrix_"></a> GetFaceList\(TST3DMatrix\)

```csharp
ICamApiFaceList GetFaceList(TST3DMatrix LCS)
```

#### Parameters

`LCS` [TST3DMatrix](STTypes.TST3DMatrix.md)

#### Returns

 [ICamApiFaceList](CAMAPI.SurfaceTypes.ICamApiFaceList.md)

