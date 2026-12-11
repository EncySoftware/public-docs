# <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItem"></a> Interface ICamApiGeomModelNodePopupItem

Namespace: [CAMAPI.GeometryModelForm](CAMAPI.GeometryModelForm.md)  
Assembly: CAMAPI.GeometryModelForm.dll  

```csharp
[Guid("7CF915E0-1721-49DF-A2EA-69A36B4F7BE1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiGeomModelNodePopupItem
```

## Properties

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItem_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItem_Enabled"></a> Enabled

```csharp
bool Enabled { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_GeometryModelForm_ICamApiGeomModelNodePopupItem_OnClicked"></a> OnClicked

```csharp
ICamApiGeomModelNodePopupItemOnClicked OnClicked { get; set; }
```

#### Property Value

 [ICamApiGeomModelNodePopupItemOnClicked](CAMAPI.GeometryModelForm.ICamApiGeomModelNodePopupItemOnClicked.md)

