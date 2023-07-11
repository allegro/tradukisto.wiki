
## Examples:

✨ **Converting `Integer`:**
<details>
<summary>Click to see the example code...</summary>

```
ValueConverters intConverter = ValueConverters.ENGLISH_INTEGER;
String valueAsWords = intConverter.asWords(1_234);

assertEquals("one thousand two hundred thirty-four", valueAsWords);
```
</details>


***


✨  **Converting `Long`:**
<details>
<summary>Click to see the example code...</summary>

```
LongValueConverters longConverter = LongValueConverters.ENGLISH_LONG;
String valueAsWords = converter.asWords(1_000_000_000_000_000_000);

assertEquals("one quintillion", valueAsWords);
```
</details>


***


✨  **Converting `BigDecimal` with default currency:**
<details>
<summary>Click to see the example code...</summary>

```
MoneyConverters converter = MoneyConverters.ENGLISH_BANKING_MONEY_VALUE;

String moneyAsWords = converter.asWords(new BigDecimal("1234.56"));
assertEquals("one thousand two hundred thirty-four £ 56/100", moneyAsWords);
```
</details>


***


✨  **Providing customized `Currency`:**
<details>
<summary>Click to see the example code...</summary>

```
MoneyConverters converter = MoneyConverters.ENGLISH_BANKING_MONEY_VALUE;

String moneyAsWordsWithCurrency = converter.asWords(new BigDecimal("1234.56", "EUR"));
assertEquals("one thousand two hundred thirty-four EUR 56/100", moneyAsWordsWithCurrency);
```

</details>

