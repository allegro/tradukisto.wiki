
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

### Use the converter

You can now easily reuse the converter in your code wherever you need it:
```java
String valueAsWords = intConverter.asWords(1_234);
```

That's all! 😃