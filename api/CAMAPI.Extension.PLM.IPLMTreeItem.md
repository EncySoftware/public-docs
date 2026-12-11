# <a id="CAMAPI_Extension_PLM_IPLMTreeItem"></a> Interface IPLMTreeItem

Namespace: [CAMAPI.Extension.PLM](CAMAPI.Extension.PLM.md)  
Assembly: CAMAPI.Extension.PLM.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("CCC0412C-239D-48BB-BC72-B3E7AC7EFEB2")]
public interface IPLMTreeItem
```

## Properties

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_Childs"></a> Childs

```csharp
IPLMTree Childs { get; }
```

#### Property Value

 [IPLMTree](CAMAPI.Extension.PLM.IPLMTree.md)

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_ChildsLoaded"></a> ChildsLoaded

```csharp
bool ChildsLoaded { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_Comment"></a> Comment

```csharp
string Comment { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_Id"></a> Id

```csharp
string Id { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extension_PLM_IPLMTreeItem_Type"></a> Type

```csharp
TPLMItemType Type { get; }
```

#### Property Value

 [TPLMItemType](CAMAPI.Extension.PLM.TPLMItemType.md)

