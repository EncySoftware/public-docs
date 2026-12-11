# <a id="CAMAPI_Tools_ICamApiMachiningTool"></a> Interface ICamApiMachiningTool

Namespace: [CAMAPI.Tools](CAMAPI.Tools.md)  
Assembly: CAMAPI.Tools.dll  

```csharp
[Guid("33B1098F-FA44-4D57-B08F-506E6CA2C5C5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiMachiningTool
```

## Properties

### <a id="CAMAPI_Tools_ICamApiMachiningTool_Notes"></a> Notes

```csharp
string Notes { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Tools_ICamApiMachiningTool_ToolName"></a> ToolName

```csharp
string ToolName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Tools_ICamApiMachiningTool_GetAssemblyItemsJSON"></a> GetAssemblyItemsJSON\(\)

```csharp
string GetAssemblyItemsJSON()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

