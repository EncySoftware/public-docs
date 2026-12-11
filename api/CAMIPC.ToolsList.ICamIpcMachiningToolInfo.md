# <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo"></a> Interface ICamIpcMachiningToolInfo

Namespace: [CAMIPC.ToolsList](CAMIPC.ToolsList.md)  
Assembly: CAMIPC.ToolsList.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("2A27B612-A9A8-4E83-A124-438B42CE8D3E")]
public interface ICamIpcMachiningToolInfo
```

## Properties

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ConnectorID"></a> ConnectorID

```csharp
string ConnectorID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_FirstCorrectorNumber"></a> FirstCorrectorNumber

```csharp
int FirstCorrectorNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_MagazineNumber"></a> MagazineNumber

```csharp
int MagazineNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolCaption"></a> ToolCaption

```csharp
string ToolCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolGUID"></a> ToolGUID

```csharp
string ToolGUID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolID"></a> ToolID

```csharp
string ToolID { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolNumber"></a> ToolNumber

```csharp
int ToolNumber { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolProperties"></a> ToolProperties

```csharp
ICamIpcXmlPropPointer ToolProperties { get; }
```

#### Property Value

 [ICamIpcXmlPropPointer](CAMIPC.XmlProp.ICamIpcXmlPropPointer.md)

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_ToolType"></a> ToolType

```csharp
string ToolType { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMIPC_ToolsList_ICamIpcMachiningToolInfo_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

