
> Note: Tradukisto can handle only values with no more than two digits after the decimal point.
### Add `tradukisto` as a dependency

```java
dependencies {
    implementation("pl.allegro.finance:tradukisto:3.5.0")
}
```

### Initialize tradukisto converter in your code
Select expected language - for example `FRENCH_INTEGER`:
```java
ValueConverters intConverter = ValueConverters.FRENCH_INTEGER;
```

or resolve the converter dynamically based on the user's locale:
```
        // given
        Locale locale = Locale.forLanguageTag("es-ES");
        var converter = getByLocaleOrDefault(locale, ENGLISH_INTEGER); // will fallback to english on unknown Locale

        // when
        String result = converter.asWords(123);

        // then
        assertEquals("ciento veintitrés", result);
```

If a locale is not supported, the converter falls back to the provided default:

```
        // given
        Locale locale = Locale.forLanguageTag("xx-XX");
        var converter = ValueConverters.getByLocaleOrDefault(locale, ValueConverters.ENGLISH_INTEGER);

        // when
        String result = converter.asWords(123);
 
        // then
        assertEquals("one hundred twenty-three", result);
```


### Use the converter

You can now easily reuse the converter in your code wherever you need it:
```java
String valueAsWords = intConverter.asWords(1_234);
```

That's all! 😃