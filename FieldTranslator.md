# [FieldTranslator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/FieldTranslator.cs)
The FieldTranslator class is used to translate fields with your parameters.  
FieldTranslators should be added to your TypeTranslator in the **TranslateFields** function with the `_type.Add()` function.  

### Examples for FieldTranslators and use cases
Translating a field name by field offset:
```CS
_type.AddField(new FieldTranslator() { Offset = 0x0, Name = "YourFieldName", TranslateName = true });
```
Translating a type name by field offset:
```CS
_type.AddField(new FieldTranslator() { Offset = 0x0, TypeName = "YourTypeName", TranslateType = true });
```
Translating a type name by field name:
```CS
_type.AddField(new FieldTranslator() { Name = "YourFieldName", TypeName = "YourTypeName", TranslateType = true });
```
Translating a type inside a genric type like **List**, **Dictionary**, **HashSet**, etc by field name.
```CS
_type.AddField(new FieldTranslator() { Name = "YourFieldName", GenericIndex = 0/1, TypeName = "YourTypeName", TranslateType = true });
```
Translating a type inside a genric type like **List**, **Dictionary**, **HashSet**, etc by field offset.
```CS
_type.AddField(new FieldTranslator() { Offset = 0x0, GenericIndex = 0/1, TypeName = "YourTypeName", TranslateType = true });
```
You can also add your own custom field translator
```CS
_type.AddField(new FieldTranslator() { /*arguments*/ });
```

The FieldTranslator members are as follows
```CS
public bool TranslateName { get; set; } = false;
public bool TranslateType { get; set; } = false;
public bool? Literal { get; set; } = null;
public bool? Static { get; set; } = null;
public int GenericIndex { get; set; } = 0;
public long? Offset { get; set; } = null;
public string Name { get; set; } = "";
public string TypeName { get; set; } = "";
public string TypeNamespace { get; set; } = "";
```