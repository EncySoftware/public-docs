# <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo"></a> Interface ICamApiMachiningToolInfo

Namespace: [CAMAPI.ToolsList](CAMAPI.ToolsList.md)  
Assembly: CAMAPI.ToolsList.dll  

```csharp
[Guid("F3DEE0E0-89D3-4870-9869-9B31D13A20B1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachiningToolInfo
```

## Properties

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ConnectorID"></a> ConnectorID

```csharp
string ConnectorID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_FirstCorrectorNumber"></a> FirstCorrectorNumber

```csharp
int FirstCorrectorNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_MagazineNumber"></a> MagazineNumber

```csharp
int MagazineNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolCaption"></a> ToolCaption

```csharp
string ToolCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolEntity"></a> ToolEntity

```csharp
ICamApiMachiningTool ToolEntity { get; }
```

#### Property Value

 [ICamApiMachiningTool](CAMAPI.Tools.ICamApiMachiningTool.md)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolGUID"></a> ToolGUID

```csharp
string ToolGUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolID"></a> ToolID

```csharp
string ToolID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolNumber"></a> ToolNumber

```csharp
int ToolNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolProperties"></a> ToolProperties

```csharp
IST_XMLPropPointer ToolProperties { get; }
```

#### Property Value

 [IST\_XMLPropPointer](STXMLPropTypes.IST_XMLPropPointer.md)

### <a id="CAMAPI_ToolsList_ICamApiMachiningToolInfo_ToolType"></a> ToolType

```csharp
string ToolType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

