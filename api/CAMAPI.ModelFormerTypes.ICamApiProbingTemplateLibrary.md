# <a id="CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary"></a> Interface ICamApiProbingTemplateLibrary

Namespace: [CAMAPI.ModelFormerTypes](CAMAPI.ModelFormerTypes.md)  
Assembly: CAMAPI.ModelFormerTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("D4E5F6A7-B8C9-0123-D4E5-F6A7B8C90123")]
public interface ICamApiProbingTemplateLibrary
```

## Properties

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary_Caption"></a> Caption

```csharp
string Caption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary_TemplateCount"></a> TemplateCount

```csharp
int TemplateCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="CAMAPI_ModelFormerTypes_ICamApiProbingTemplateLibrary_GetTemplate_System_Int32_"></a> GetTemplate\(int\)

```csharp
ICamApiProbingTemplate GetTemplate(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [ICamApiProbingTemplate](CAMAPI.ModelFormerTypes.ICamApiProbingTemplate.md)

