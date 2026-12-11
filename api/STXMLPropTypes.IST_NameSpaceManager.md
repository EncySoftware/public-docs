# <a id="STXMLPropTypes_IST_NameSpaceManager"></a> Interface IST\_NameSpaceManager

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[Guid("0A1398C1-8C18-4195-8309-173A96992EF4")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_NameSpaceManager
```

## Properties

### <a id="STXMLPropTypes_IST_NameSpaceManager_NameSpace_System_String_"></a> NameSpace\[string\]

```csharp
IST_NameSpace NameSpace[string ID] { get; }
```

#### Property Value

 [IST\_NameSpace](STXMLPropTypes.IST\_NameSpace.md)

## Methods

### <a id="STXMLPropTypes_IST_NameSpaceManager_PopCurrentFolder"></a> PopCurrentFolder\(\)

```csharp
void PopCurrentFolder()
```

### <a id="STXMLPropTypes_IST_NameSpaceManager_PushCurrentFolder_System_String_"></a> PushCurrentFolder\(string\)

```csharp
void PushCurrentFolder(string Path)
```

#### Parameters

`Path` [string](https://learn.microsoft.com/dotnet/api/system.string)

