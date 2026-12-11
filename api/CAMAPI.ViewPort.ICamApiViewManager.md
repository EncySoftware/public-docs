# <a id="CAMAPI_ViewPort_ICamApiViewManager"></a> Interface ICamApiViewManager

Namespace: [CAMAPI.ViewPort](CAMAPI.ViewPort.md)  
Assembly: CAMAPI.ViewPort.dll  

```csharp
[Guid("38421ACD-54EA-4306-97B4-A6BD0436AE43")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiViewManager
```

## Properties

### <a id="CAMAPI_ViewPort_ICamApiViewManager_BackgroundColor"></a> BackgroundColor

```csharp
int BackgroundColor { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ViewPort_ICamApiViewManager_HighlightedObject"></a> HighlightedObject

```csharp
ICamApiVisualObject HighlightedObject { get; }
```

#### Property Value

 [ICamApiVisualObject](CAMAPI.ViewPort.ICamApiVisualObject.md)

### <a id="CAMAPI_ViewPort_ICamApiViewManager_ViewPortCount"></a> ViewPortCount

```csharp
int ViewPortCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ViewPort_ICamApiViewManager_GetViewPort_System_Int32_"></a> GetViewPort\(int\)

```csharp
ICamApiViewPort GetViewPort(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiViewPort](CAMAPI.ViewPort.ICamApiViewPort.md)

