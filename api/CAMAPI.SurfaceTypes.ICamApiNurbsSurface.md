# <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface"></a> Interface ICamApiNurbsSurface

Namespace: [CAMAPI.SurfaceTypes](CAMAPI.SurfaceTypes.md)  
Assembly: CAMAPI.SurfaceTypes.dll  

```csharp
[Guid("AA339001-A6E2-44F6-8C66-63B819414268")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiNurbsSurface
```

## Properties

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_CPCount_System_Int32_"></a> CPCount\[int\]

```csharp
int CPCount[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_ControlPoint_System_Int32_System_Int32_"></a> ControlPoint\[int, int\]

```csharp
TST3DPoint ControlPoint[int i, int j] { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_ControlWeight_System_Int32_System_Int32_"></a> ControlWeight\[int, int\]

```csharp
double ControlWeight[int i, int j] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_Degree_System_Int32_"></a> Degree\[int\]

```csharp
int Degree[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_IsClosed_System_Int32_"></a> IsClosed\[int\]

```csharp
bool IsClosed[int i] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_IsRational"></a> IsRational

```csharp
bool IsRational { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_Knot_System_Int32_System_Int32_"></a> Knot\[int, int\]

```csharp
double Knot[int i, int j] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_SurfaceTypes_ICamApiNurbsSurface_KnotCount_System_Int32_"></a> KnotCount\[int\]

```csharp
int KnotCount[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

