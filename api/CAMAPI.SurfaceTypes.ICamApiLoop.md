# <a id="CAMAPI_SurfaceTypes_ICamApiLoop"></a> Interface ICamApiLoop

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("07149EB6-7621-488B-BA84-279905DB16A2")]
public interface ICamApiLoop
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiLoop_CoEdges"></a> CoEdges

```csharp
ICamApiCoEdgeIterator CoEdges { get; }
```

#### Property Value

 [ICamApiCoEdgeIterator](CAMAPI.SurfaceTypes.ICamApiCoEdgeIterator.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiLoop_IsOuter"></a> IsOuter

```csharp
bool IsOuter { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_SurfaceTypes_ICamApiLoop_GetNext"></a> GetNext\(\)

```csharp
ICamApiLoop GetNext()
```

#### Returns

 [ICamApiLoop](CAMAPI.SurfaceTypes.ICamApiLoop.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiLoop_GetNurbsForm_System_Boolean_"></a> GetNurbsForm\(bool\)

```csharp
ICamApiAbstractNurbsCurve GetNurbsForm(bool NeedUVCurve)
```

#### Parameters

`NeedUVCurve` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamApiAbstractNurbsCurve](CAMAPI.CurveTypes.ICamApiAbstractNurbsCurve.md)

