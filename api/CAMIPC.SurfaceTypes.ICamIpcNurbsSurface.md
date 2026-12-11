# <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface"></a> Interface ICamIpcNurbsSurface

Namespace: [CAMIPC.SurfaceTypes](CAMIPC.SurfaceTypes.md)  
Assembly: CAMIPC.SurfaceTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("8E80FC5B-E5FE-4D0B-AD65-183EB323214F")]
public interface ICamIpcNurbsSurface
```

## Properties

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_CPCount_System_Int32_"></a> CPCount\[int\]

```csharp
int CPCount[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_ControlPoint_System_Int32_System_Int32_"></a> ControlPoint\[int, int\]

```csharp
TST3DPoint ControlPoint[int i, int j] { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_ControlWeight_System_Int32_System_Int32_"></a> ControlWeight\[int, int\]

```csharp
double ControlWeight[int i, int j] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_Degree_System_Int32_"></a> Degree\[int\]

```csharp
int Degree[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_IsClosed_System_Int32_"></a> IsClosed\[int\]

```csharp
bool IsClosed[int i] { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_IsRational"></a> IsRational

```csharp
bool IsRational { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_Knot_System_Int32_System_Int32_"></a> Knot\[int, int\]

```csharp
double Knot[int i, int j] { get; set; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_KnotCount_System_Int32_"></a> KnotCount\[int\]

```csharp
int KnotCount[int i] { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_SurfaceTypes_ICamIpcNurbsSurface_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

