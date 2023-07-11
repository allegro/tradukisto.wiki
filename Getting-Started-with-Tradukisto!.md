
## Usage
> Note: Tradukisto can handle only values with no more than two digits after the decimal point.
### Add `tradukisto` as a dependency:

```java
dependencies {
    implementation("pl.allegro.finance:tradukisto:2.2.0")
}
```

### Use tradukisto in your code:
Select expected language - for example `FRENCH_INTEGER`:
```java
ValueConverters intConverter = ValueConverters.FRENCH_INTEGER;
```

Then you can reuse the converter in your code:
```java
String valueAsWords = intConverter.asWords(1_234);
```
