# <a id="CAMAPI_ViewPort_ICamApiRenderableVO"></a> Interface ICamApiRenderableVO

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("A1E7C4B2-9D38-4F6A-8C15-2B7E0D9A4F31")]
public interface ICamApiRenderableVO
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_LineWidth"></a> LineWidth

```csharp
double LineWidth { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_AddMesh_CAMAPI_ViewPort_ICamApiMeshBuilder_"></a> AddMesh\(ICamApiMeshBuilder\)

```csharp
void AddMesh(ICamApiMeshBuilder Builder)
```

#### Parameters

`Builder` [ICamApiMeshBuilder](CAMAPI.ViewPort.ICamApiMeshBuilder.md)

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_AddPolyline_System_IntPtr_System_Int32_System_Boolean_"></a> AddPolyline\(nint, int, bool\)

```csharp
void AddPolyline(nint Coords, int CoordCount, bool Closed)
```

#### Parameters

`Coords` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

`CoordCount` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_AddPolylinePoint_STTypes_TST3DPoint_"></a> AddPolylinePoint\(TST3DPoint\)

```csharp
void AddPolylinePoint(TST3DPoint P)
```

#### Parameters

`P` [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_BeginPolyline_System_Boolean_"></a> BeginPolyline\(bool\)

```csharp
void BeginPolyline(bool Closed)
```

#### Parameters

`Closed` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_Clear"></a> Clear\(\)

```csharp
void Clear()
```

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_EndPolyline"></a> EndPolyline\(\)

```csharp
void EndPolyline()
```

### <a id="CAMAPI_ViewPort_ICamApiRenderableVO_SetColor_System_Int32_System_Int32_System_Int32_System_Int32_"></a> SetColor\(int, int, int, int\)

```csharp
void SetColor(int R, int G, int B, int A)
```

#### Parameters

`R` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`G` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`B` [int](https://learn.microsoft.com/dotnet/api/system.int32)

`A` [int](https://learn.microsoft.com/dotnet/api/system.int32)

