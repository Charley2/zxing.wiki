`private static final float MAX_AVG_VARIANCE = 0.42f;`
  `private static final float MAX_INDIVIDUAL_VARIANCE = 0.8f;`

  `// B S B S B S B S Bar/Space pattern`
  `// 11111111 0 1 0 1 0 1 000`
  `private static final int[] START_PATTERN = {8, 1, 1, 1, 1, 1, 1, 3};`
  `// 1111111 0 1 000 1 0 1 00 1`
  `private static final int[] STOP_PATTERN = {7, 1, 1, 3, 1, 1, 1, 2, 1};`
`/……….здесь пропущенный код………/`

`private static float patternMatchVariance(int[] counters, int[] pattern, float maxIndividualVariance) {`
    `int numCounters = counters.length;`
    `int total = 0;`
    `int patternLength = 0;`
    `for (int i = 0; i < numCounters; i++) {`
      `total += counters[i];`
      `patternLength += pattern[i];`
    `}`
    `if (total < patternLength) {`
      `// If we don't even have one pixel per unit of bar width, assume this`
      `// is too small to reliably match, so fail:`
      `return Float.POSITIVE_INFINITY;`
    `}`
    `// We're going to fake floating-point math in integers. We just need to use more bits.`
    `// Scale up patternLength so that intermediate values below like scaledCounter will have`
    `// more "significant digits".`
    `float unitBarWidth = (float) total / patternLength;`
    `maxIndividualVariance *= unitBarWidth;`

    `float totalVariance = 0.0f;`
    `for (int x = 0; x < numCounters; x++) {`
      `int counter = counters[x];`
      `float scaledPattern = pattern[x] * unitBarWidth;`
      `float variance = counter > scaledPattern ? counter - scaledPattern : scaledPattern - counter;`
      `if (variance > maxIndividualVariance) {`
        `return Float.POSITIVE_INFINITY;`
      `}`
      `totalVariance += variance;`
    `}`
    `return totalVariance / total;`
  `}`
Строка    float unitBarWidth = (float) total / patternLength; в переменной unitBarWidth сколько элементов total на один элемент patternLength.
Строка float scaledPattern = pattern[x] * unitBarWidth; в переменной scaledPattern (дописать)
Строка float variance = counter > scaledPattern ? counter - scaledPattern : scaledPattern - counter; разница между элементом отсканированным элементом counter и пропорционально увеличенным элементом из шаблона (START_PATTERN или STOP_PATTERN). Если unitBarWidth равен целому числу, то counter - scaledPattern или scaledPattern – counter равнялась бы нулю. Т.е. если на одну единицу суммы patternLength приходиться целое число единиц суммы total.
