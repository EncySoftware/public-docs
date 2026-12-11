# <a id="STCustomPropTypes_IST_CustomPropIterator"></a> Interface IST\_CustomPropIterator

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("49E07CFE-0ABF-45ED-B928-99676A20D017")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomPropIterator
```

## Properties

### <a id="STCustomPropTypes_IST_CustomPropIterator_CurProp"></a> CurProp

```csharp
IST_CustomProp CurProp { get; }
```

#### Property Value

 [IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Methods

### <a id="STCustomPropTypes_IST_CustomPropIterator_Assign_STCustomPropTypes_IST_CustomPropIterator_"></a> Assign\(IST\_CustomPropIterator\)

```csharp
void Assign(IST_CustomPropIterator it)
```

#### Parameters

`it` [IST\_CustomPropIterator](STCustomPropTypes.IST\_CustomPropIterator.md)

### <a id="STCustomPropTypes_IST_CustomPropIterator_GetCopy"></a> GetCopy\(\)

```csharp
IST_CustomPropIterator GetCopy()
```

#### Returns

 [IST\_CustomPropIterator](STCustomPropTypes.IST\_CustomPropIterator.md)

### <a id="STCustomPropTypes_IST_CustomPropIterator_IsEq_STCustomPropTypes_IST_CustomPropIterator_"></a> IsEq\(IST\_CustomPropIterator\)

```csharp
bool IsEq(IST_CustomPropIterator it)
```

#### Parameters

`it` [IST\_CustomPropIterator](STCustomPropTypes.IST\_CustomPropIterator.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomPropIterator_MoveToChild"></a> MoveToChild\(\)

```csharp
bool MoveToChild()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomPropIterator_MoveToParent"></a> MoveToParent\(\)

```csharp
bool MoveToParent()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomPropIterator_MoveToSibling"></a> MoveToSibling\(\)

```csharp
bool MoveToSibling()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

