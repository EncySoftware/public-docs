# <a id="STXMLPropTypes_IST_NameSpace"></a> Interface IST\_NameSpace

Namespace: [STXMLPropTypes](STXMLPropTypes.md)  
Assembly: STXMLPropTypes.dll  

```csharp
[Guid("18FB22DF-5A5B-498F-AC35-8634582A09FD")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_NameSpace
```

## Properties

### <a id="STXMLPropTypes_IST_NameSpace_NSManager"></a> NSManager

```csharp
IST_NameSpaceManager NSManager { get; }
```

#### Property Value

 [IST\_NameSpaceManager](STXMLPropTypes.IST\_NameSpaceManager.md)

### <a id="STXMLPropTypes_IST_NameSpace_RootType"></a> RootType

```csharp
IST_XMLPropDescriptor RootType { get; }
```

#### Property Value

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

## Methods

### <a id="STXMLPropTypes_IST_NameSpace_CreatePropPointer_System_String_"></a> CreatePropPointer\(string\)

```csharp
IST_XMLPropPointer CreatePropPointer(string TypeName)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IST\_XMLPropPointer](STXMLPropTypes.IST\_XMLPropPointer.md)

### <a id="STXMLPropTypes_IST_NameSpace_GetPropDescriptor_System_String_"></a> GetPropDescriptor\(string\)

```csharp
IST_XMLPropDescriptor GetPropDescriptor(string TypeName)
```

#### Parameters

`TypeName` [string](https://learn.microsoft.com/dotnet/api/system.string)

#### Returns

 [IST\_XMLPropDescriptor](STXMLPropTypes.IST\_XMLPropDescriptor.md)

