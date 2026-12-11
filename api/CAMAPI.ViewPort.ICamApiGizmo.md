# <a id="CAMAPI_ViewPort_ICamApiGizmo"></a> Interface ICamApiGizmo

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("9F1B4C27-6D3E-4A85-B2F7-8C0E1D549A3B")]
public interface ICamApiGizmo
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiGizmo_Matrix"></a> Matrix

```csharp
TST3DMatrix Matrix { get; set; }
```

#### Property Value

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_MoveX"></a> MoveX

```csharp
bool MoveX { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_MoveY"></a> MoveY

```csharp
bool MoveY { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_MoveZ"></a> MoveZ

```csharp
bool MoveZ { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_RotateX"></a> RotateX

```csharp
bool RotateX { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_RotateY"></a> RotateY

```csharp
bool RotateY { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_RotateZ"></a> RotateZ

```csharp
bool RotateZ { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_ViewPort_ICamApiGizmo_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiGizmo_SetHandler_CAMAPI_ViewPort_ICamApiGizmoHandler_"></a> SetHandler\(ICamApiGizmoHandler\)

```csharp
void SetHandler(ICamApiGizmoHandler Handler)
```

#### Parameters

`Handler` [ICamApiGizmoHandler](CAMAPI.ViewPort.ICamApiGizmoHandler.md)

