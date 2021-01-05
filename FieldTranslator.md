# [FieldTranslator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/FieldTranslator.cs)
The FieldTranslator class is used to translate fields with your parameters.  
FieldTranslators should be added to your translator in the **Translate** function with the `Translator.AddField()` function.  

### Examples for FieldTranslators and use cases
Translating a field name by field offset:
```CS
Translator.AddField(field_offset: 0x0, field_name: "YourFieldName");
```
Translating a type name by field offset:
```CS
Translator.AddField(field_offset: 0x0, type_name: "YourTypeName");
```
Translating a type name by field name:
```CS
Translator.AddField(field_name: "YourFieldName", type_name: "YourTypeName");
```
Translating a type inside a genric type like **List**, **Dictionary**, **HashSet**, etc by field offset.
```CS
Translator.AddField(field_name: "YourFieldName", generic_index: 0/1, type_name: "YourTypeName");
```
Translating a type inside a genric type like **List**, **Dictionary**, **HashSet**, etc by field name.
```CS
Translator.AddField(field_offset: 0x0, generic_index: 0/1, type_name: "YourTypeName");
```
You can also add your own custom field translator
```CS
Translator.AddField(new FieldTranslator(/*arguments*/));
```

The FieldTranslator constructor is as follows
```CS
public FieldTranslator(long field_offset = -1, string type_name = "", bool? static_field = null, bool? literal = null, string field_name = "", int generic_index = -1, bool translate_type = false)
```