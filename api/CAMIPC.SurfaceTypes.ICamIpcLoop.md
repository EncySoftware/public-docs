# <a id="CAMIPC_SurfaceTypes_ICamIpcLoop"></a> Interface ICamIpcLoop

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("EC1BF69A-4B83-4C1F-91BB-16CD366648D9")]
public interface ICamIpcLoop
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcLoop_CoEdges"></a> CoEdges

```csharp
ICamIpcCoEdgeIterator CoEdges { get; }
```

#### Property Value

 [ICamIpcCoEdgeIterator](CAMIPC.SurfaceTypes.ICamIpcCoEdgeIterator.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcLoop_IsOuter"></a> IsOuter

```csharp
bool IsOuter { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcLoop_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_SurfaceTypes_ICamIpcLoop_GetNext"></a> GetNext\(\)

```csharp
ICamIpcLoop GetNext()
```

#### Returns

 [ICamIpcLoop](CAMIPC.SurfaceTypes.ICamIpcLoop.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcLoop_GetNurbsForm_System_Boolean_"></a> GetNurbsForm\(bool\)

```csharp
ICamIpcAbstractNurbsCurve GetNurbsForm(bool NeedUVCurve)
```

#### Parameters

`NeedUVCurve` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

#### Returns

 [ICamIpcAbstractNurbsCurve](CAMIPC.CurveTypes.ICamIpcAbstractNurbsCurve.md)

