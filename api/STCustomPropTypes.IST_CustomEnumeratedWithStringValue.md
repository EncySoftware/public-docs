# <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue"></a> Interface IST\_CustomEnumeratedWithStringValue

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("7DC39A85-09FF-4ECB-BAA7-D96BAD195D1B")]
public interface IST_CustomEnumeratedWithStringValue : IST_CustomEnumerated
```

#### Implements

[IST\_CustomEnumerated](STCustomPropTypes.IST\_CustomEnumerated.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_ItemCount"></a> ItemCount

```csharp
int ItemCount { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_SelectedItem"></a> SelectedItem

```csharp
int SelectedItem { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_SelectedItemCaption"></a> SelectedItemCaption

```csharp
string SelectedItemCaption { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_SelectedItemIcon"></a> SelectedItemIcon

```csharp
string SelectedItemIcon { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_GetItemCaption_System_Int32_"></a> GetItemCaption\(int\)

```csharp
string GetItemCaption(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_GetItemIcon_System_Int32_"></a> GetItemIcon\(int\)

```csharp
string GetItemIcon(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_GetItemValueAsString_System_Int32_"></a> GetItemValueAsString\(int\)

```csharp
string GetItemValueAsString(int i)
```

#### Parameters

`i` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STCustomPropTypes_IST_CustomEnumeratedWithStringValue_SetItemValueAsString_System_String_"></a> SetItemValueAsString\(string\)

```csharp
void SetItemValueAsString(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

