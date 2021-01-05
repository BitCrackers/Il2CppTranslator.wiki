# [Translator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/Translator.cs), [ITranslator](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/ITranslator.cs), [TranslatorAttribute](https://github.com/OsOmE1/Il2CppTranslator/blob/master/Translator/TranslatorAttribute.cs)
Every class you want to translate should have the Translator attribute and implement the ITranslator interface.
```CS
[Translator("YourClassname")]
class YourClassname : ITranslator {
```
This class is used in your main plugin file in the **PostProcessTypeModel** function.
To start the translation process call the **StartTranslating** function.
```CS
Translator.StartTranslating(this)
```
This will locate all the classes with the Translator attribute.
Your class should implement the following functions.
```CS
public void Translate() {
public TypeTranslator Locate() {
```
It should also contain the field Translator.
```CS
public TypeTranslator Translator => Locate();
```
The **Locate** function should attempt to find the class that you are looking for or return null.  
The **Translate** function should include all your code that attempts to translate the class like FieldTranslators.