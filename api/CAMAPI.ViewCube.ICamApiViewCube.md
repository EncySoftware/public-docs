# <a id="CAMAPI_ViewCube_ICamApiViewCube"></a> Interface ICamApiViewCube

Namespace: [CAMAPI.ViewCube](CAMAPI.ViewCube.md)  
Assembly: CAMAPI.ViewCube.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C49A924D-2C9B-45C6-9DEA-CAF5A1294D16")]
public interface ICamApiViewCube
```

## Properties

### <a id="CAMAPI_ViewCube_ICamApiViewCube_Visible"></a> Visible

```csharp
bool Visible { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="CAMAPI_ViewCube_ICamApiViewCube_Rotate_CAMAPI_ViewCube_TViewCubeRotateMode_CAMAPI_ResultStatus_TResultStatus__"></a> Rotate\(TViewCubeRotateMode, out TResultStatus\)

```csharp
void Rotate(TViewCubeRotateMode Mode, out TResultStatus ResultStatus)
```

#### Parameters

`Mode` [TViewCubeRotateMode](CAMAPI.ViewCube.TViewCubeRotateMode.md)

`ResultStatus` [TResultStatus](CAMAPI.ResultStatus.TResultStatus.md)

