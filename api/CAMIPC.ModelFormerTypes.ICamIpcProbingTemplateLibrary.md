# <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary"></a> Interface ICamIpcProbingTemplateLibrary

Namespace: [CAMIPC.ModelFormerTypes](CAMIPC.ModelFormerTypes.md)  
Assembly: CAMIPC.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("C023CDD9-1BEF-42B9-A984-9529E5A11756")]
public interface ICamIpcProbingTemplateLibrary
```

## Properties

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary_TemplateCount"></a> TemplateCount

```csharp
int TemplateCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_ModelFormerTypes_ICamIpcProbingTemplateLibrary_GetTemplate_System_Int32_"></a> GetTemplate\(int\)

```csharp
ICamIpcProbingTemplate GetTemplate(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamIpcProbingTemplate](CAMIPC.ModelFormerTypes.ICamIpcProbingTemplate.md)

