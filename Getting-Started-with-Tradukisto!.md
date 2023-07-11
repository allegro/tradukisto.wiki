
## Usage
> Note: Tradukisto can handle only values with no more than two digits after the decimal point.
### Step 1: Add `tradukisto` as a dependency:

```
dependencies {
    implementation("pl.allegro.finance:tradukisto:2.2.0")
}
```

### Step 2: Use tradukisto in your code:
Select expected language - for example `FRENCH_INTEGER`:
```
ValueConverters intConverter = ValueConverters.FRENCH_INTEGER;
```

Then you can reuse the converter in your code:
```java
String valueAsWords = intConverter.asWords(1_234);
```

### More examples:

Converting `Integer` to words:
<details><summary>Click to see the example code...</summary>
<code>
```java
ValueConverters intConverter = ValueConverters.ENGLISH_INTEGER;
String valueAsWords = intConverter.asWords(1_234);

assertEquals("one thousand two hundred thirty-four", valueAsWords);
```
</code>
</details>



Converting `Long` to words:
<details><summary>Click to see the example code...</summary>
<code>
```java
LongValueConverters longConverter = LongValueConverters.ENGLISH_LONG;
String valueAsWords = converter.asWords(1_000_000_000_000_000_000);

assertEquals("one quintillion", valueAsWords);
```
</code>
</details>



Converting `BigDecimal` with default currency to words:
<details><summary>Click to see the example code...</summary>
<code>
```java
MoneyConverters converter = MoneyConverters.ENGLISH_BANKING_MONEY_VALUE;

String moneyAsWords = converter.asWords(new BigDecimal("1234.56"));
assertEquals("one thousand two hundred thirty-four £ 56/100", moneyAsWords);
```
</code>
</details>

Selecting currency to convert to words:
<details><summary>Click to see the example code...</summary>
<code>
```java
MoneyConverters converter = MoneyConverters.ENGLISH_BANKING_MONEY_VALUE;

String moneyAsWordsWithCurrency = converter.asWords(new BigDecimal("1234.56", "EUR"));
assertEquals("one thousand two hundred thirty-four EUR 56/100", moneyAsWordsWithCurrency);
```
</code>
</details>

