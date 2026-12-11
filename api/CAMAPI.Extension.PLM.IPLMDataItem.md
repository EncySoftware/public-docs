# <a id="CAMAPI_Extension_PLM_IPLMDataItem"></a> Interface IPLMDataItem

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[Guid("DCD3FB64-F5BD-47B0-9A9C-FFB5BD9B9CB5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IPLMDataItem
```

## Properties

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_Attributes"></a> Attributes

```csharp
IPLMItemAttributes Attributes { get; }
```

#### Property Value

 [IPLMItemAttributes](CAMAPI.Extension.PLM.IPLMItemAttributes.md)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_ConnectionId"></a> ConnectionId

```csharp
string ConnectionId { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_Files"></a> Files

```csharp
IPLMFiles Files { get; }
```

#### Property Value

 [IPLMFiles](CAMAPI.Extension.PLM.IPLMFiles.md)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_TimeStamp"></a> TimeStamp

```csharp
double TimeStamp { get; }
```

#### Property Value

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="CAMAPI_Extension_PLM_IPLMDataItem_Type"></a> Type

```csharp
TPLMItemType Type { get; }
```

#### Property Value

 [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

