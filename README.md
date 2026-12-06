# Python Course Works · Учебные программы на Python

[Русский](#русский) · [English](#english)

## Русский

Коллекция из **53 небольших программ на Python**, написанных при изучении курса Python на [Stepik](https://stepik.org/). Автор — **Владимир Моденов**. В комментариях ряда файлов сохранились условия заданий и даты создания за август–октябрь 2022 года.

Это учебный архив, а не единое приложение: каждый `.py`-файл запускается отдельно. Здесь можно посмотреть, как работают ввод и вывод, арифметика, ветвления, циклы, обработка цифр, строки и срезы, списки и простые функции. Названия ниже описывают программы; исходные имена файлов сохранены.

### Запуск

Нужен **Python 3** с поддержкой f-строк (3.6 или новее; для работы лучше выбрать актуальную поддерживаемую версию). Все скрипты, кроме `main.py`, используют только стандартную библиотеку или встроенные возможности языка.

```bash
git clone https://github.com/modenov/Python-Course-Works.git
cd Python-Course-Works
python3 DigitalRoot.py
```

После запуска вводите данные в терминале. Обычно **каждое число или строка вводится с новой строки**, без дополнительных приглашений. Десятичные дроби записываются через точку. В Windows вместо `python3` можно использовать `py`.

Файлы с `&` в имени заключайте в кавычки:

```bash
python3 "Max&Min.py"
python3 "Seps&Ends.py"
```

Для `main.py` отдельно установите стороннюю библиотеку:

```bash
python3 -m pip install requests
python3 main.py
```

Этот файл — набор коротких примеров, **не общая точка входа**. Он также выполняет HTTP-запрос к `https://stepic.org/favicon.ico`, поэтому требует доступа к сети.

### Каталог программ

#### Арифметика, геометрия и формулы

| Файл | Название | Что делает / входные данные |
| --- | --- | --- |
| [451degreesFahrenheit.py](451degreesFahrenheit.py) | Из Фаренгейта в Цельсии | Принимает температуру `f` и вычисляет `5 / 9 × (f − 32)`. |
| [ReverseNumber.py](ReverseNumber.py) | Обратное число | Для вещественного `a` выводит `1 / a`; для нуля — сообщение об отсутствии обратного числа. Это не разворот цифр. |
| [FractionalPart.py](FractionalPart.py) | Дробная часть | Для положительного вещественного числа выводит разность числа и его целой части. |
| [TheFirstDigitAfterThePoint.py](TheFirstDigitAfterThePoint.py) | Первая цифра после точки | Для положительного вещественного числа извлекает первую цифру дробной части через умножение на 10 и остаток от деления. |
| [SelfWrittenCalculator.py](SelfWrittenCalculator.py) | Карманный калькулятор | Читает два целых числа и знак `+`, `-`, `*` или `/`. Обрабатывает неизвестную операцию и деление на ноль. |
| [DogAge.py](DogAge.py) | Собачий возраст | Переводит возраст собаки в человеческий: по 10,5 года за первые два года, затем по 4 за каждый следующий. |
| [AreaAndLength.py](AreaAndLength.py) | Геометрия круга | Функция `get_circle(radius)` возвращает длину окружности и площадь круга по введённому радиусу. |
| [Midpoint.py](Midpoint.py) | Середина отрезка | Читает четыре целые координаты `x1`, `y1`, `x2`, `y2`; функция возвращает координаты середины. |
| [EquationRoots.py](EquationRoots.py) | Корни квадратного уравнения | Читает целые коэффициенты `a`, `b`, `c` и выводит два корня по возрастанию. Рассчитана на `a ≠ 0` и неотрицательный дискриминант. |
| [AsymptoticApproximation.py](AsymptoticApproximation.py) | Гармоническое приближение | Для натурального `n` вычисляет `1 + 1/2 + … + 1/n − ln(n)` — приближение к постоянной Эйлера — Маскерони. |
| [Population.py](Population.py) | Рост популяции | Читает начальное количество `m`, ежедневный рост `p` в процентах и число дней `n`. Печатает день и размер популяции; в первый день выводится исходное количество. |
| [PayTheWitcher.py](PayTheWitcher.py) | Заплатите ведьмаку | Находит минимальное число монет номиналом 25, 10, 5 и 1 для введённой неотрицательной целой суммы, последовательно выбирая крупные монеты. |
| [TimurAndHisNumbers.py](TimurAndHisNumbers.py) | Угадай число делением пополам | Для диапазона от 1 до `n` считает число последовательных сокращений диапазона вдвое: `ceil(log2(n))` при `n ≥ 1`. |

#### Цифры и свойства чисел

| Файл | Название | Что делает / входные данные |
| --- | --- | --- |
| [AllTogether.py](AllTogether.py) | Паспорт числа | Для положительного целого числа по очереди выводит сумму, количество, произведение и среднее цифр, первую цифру и сумму первой и последней цифр. |
| [Max&Min.py](Max%26Min.py) | Крайние цифры: два подхода | Находит максимальную и минимальную цифры сначала через строку, затем циклом `while`. **Читает два числа**, по одному на каждую реализацию. |
| [DigitalRoot.py](DigitalRoot.py) | Цифровой корень | Повторно суммирует цифры натурального числа, пока не останется одна цифра. |
| [SameDigits.py](SameDigits.py) | Все цифры одинаковы? | Сравнивает минимальный и максимальный символы введённого числа; выводит `YES` или `NO`. |
| [OrderedDigits.py](OrderedDigits.py) | Цифры по порядку | Проверяет неубывание цифр справа налево (то есть невозрастание слева направо); выводит `YES` или `NO`. |
| [TheSecondNumber.py](TheSecondNumber.py) | Вторая цифра слева | Последовательно отбрасывает последние цифры и находит вторую цифру натурального числа `n > 9`. |
| [AmountOfNumbers.py](AmountOfNumbers.py) | Кубы с особым окончанием | Для целых `a ≤ b` считает числа на отрезке `[a, b]`, куб которых оканчивается на 4 или 9. |
| [Dividers1.py](Dividers1.py) | Чемпион по сумме делителей | Для натуральных `a < b` находит число на `[a, b]` с максимальной суммой делителей и выводит число и сумму. При равенстве выбирается большее число. |
| [Dividers2.py](Dividers2.py) | Диаграмма делимости | Для каждого числа от 1 до `n` печатает само число и по одному `+` на каждый его положительный делитель. |
| [PrimeNumbers.py](PrimeNumbers.py) | Простые числа на отрезке | Читает натуральные границы `a < b` и выводит простые числа из `[a, b]`, проверяя делимость перебором. |

#### Последовательности, суммы и списки

| Файл | Название | Что делает / входные данные |
| --- | --- | --- |
| [NumberSequence1.py](NumberSequence1.py) | Счёт вперёд | Читает `m`, `n` и выводит целые числа от `m` до `n` включительно при `m ≤ n`. |
| [NumberSequence2.py](NumberSequence2.py) | Счёт в обе стороны | Выводит числа от `m` до `n` включительно, выбирая возрастание или убывание; при равных границах выводит одно число. |
| [NumberSequence3.py](NumberSequence3.py) | Нечётные в обратном порядке | Для `m > n` выводит нечётные числа от `m` до `n` включительно по убыванию. |
| [NumberSequence4.py](NumberSequence4.py) | Числовой фильтр | На отрезке `[m, n]` выводит числа, кратные 17, оканчивающиеся на 9 или кратные одновременно 3 и 5. |
| [SumOfNumbers.py](SumOfNumbers.py) | Сумма по количеству | Читает `n`, затем `n` целых чисел и выводит их сумму. |
| [SumOfNumbers2.py](SumOfNumbers2.py) | Сумма до стоп-сигнала | Суммирует вводимые неотрицательные целые числа до первого отрицательного; стоп-число не включается. |
| [NumberOfFives.py](NumberOfFives.py) | Счётчик пятёрок | Читает оценки от 1 до 5 и считает пятёрки. Любое число вне диапазона, включая 0, завершает ввод. |
| [SumOfFactorials.py](SumOfFactorials.py) | Сумма факториалов | Для натурального `n` вычисляет `1! + 2! + … + n!` вложенными циклами. |
| [SumsOfTwo.py](SumsOfTwo.py) | Суммы соседей | Читает `n ≥ 2`, затем `n` целых чисел и печатает список из `n − 1` сумм соседних элементов. |
| [NestedLists.py](NestedLists.py) | Ловушки вложенных списков | Без ввода показывает общие ссылки при `[[1] * 3] * 3` и независимые строки списка, затем сравнивает ошибочный и правильный поиск глобальных экстремумов. |

#### Строки и срезы

| Файл | Название | Что делает / входные данные |
| --- | --- | --- |
| [CityNames.py](CityNames.py) | Самый короткий и длинный город | Из трёх введённых названий печатает сначала самое короткое, затем самое длинное; при равной длине выбирает первое по порядку ввода. |
| [Palindrome.py](Palindrome.py) | Зеркальное слово | Приводит строку к нижнему регистру и сравнивает с перевёрнутой копией; выводит `YES` или `NO`. Пробелы и знаки препинания не удаляет. |
| [MakingCuts1.py](MakingCuts1.py) | Семь операций со строкой | Для строки длиной от 3 символов печатает длину, тройное повторение, первый символ, первые и последние три символа, разворот и строку без крайних символов. |
| [MakingCuts2.py](MakingCuts2.py) | Мастерская срезов | Для строки длиной **больше 5** печатает третий и предпоследний символы, первые пять, строку без последних двух, срезы по чётным/нечётным индексам, разворот и обратный срез с шагом 2. |
| [TwoHalves.py](TwoHalves.py) | Перестановка половинок | Меняет местами две половины строки. При нечётной длине средний символ относится к первой половине. |
| [TheEndWord.py](TheEndWord.py) | Эхо до «КОНЕЦ» | Повторяет вводимые строки до точного стоп-слова `КОНЕЦ`, не выводя его. |
| [TheEndWord2.py](TheEndWord2.py) | Эхо с двумя стоп-словами | То же самое, но останавливается на `КОНЕЦ` или `конец`. Смешанный регистр не считается стоп-сигналом. |
| [RepeatAfterMe.py](RepeatAfterMe.py) | Повтори за мной | Читает строку и печатает её десять раз с номерами от 0 до 9. |

#### Узоры, ветвления и демонстрации

| Файл | Название | Что делает / входные данные |
| --- | --- | --- |
| [MultiplicationTable.py](MultiplicationTable.py) | Таблица умножения | Для натурального `n` печатает произведения `n × 1` … `n × 10`. |
| [NumberSquare.py](NumberSquare.py) | Квадраты с пояснениями | Для чисел от 0 до `n` включительно выводит фразу с числом и его квадратом. |
| [StarTriangle.py](StarTriangle.py) | Убывающий звёздный треугольник | Для `n ≥ 2` печатает строки из звёздочек длиной от `n` до 1. |
| [NumberTriangle3.py](NumberTriangle3.py) | Числовая лестница | Печатает треугольник высотой `n` из последовательных чисел: `1`, затем `2 3`, затем `4 5 6` и так далее. |
| [NumberTriangle4.py](NumberTriangle4.py) | Симметричная числовая пирамида | Строка `i` содержит числа от 1 до `i` и обратно до 1 без разделителей: `1`, `121`, `12321`… |
| [ColorMixer.py](ColorMixer.py) | Смешивание цветов | Читает два русских названия цвета. Смешивает красный, синий и жёлтый, возвращает одинаковый цвет без изменений; особенности зелёного описаны ниже. |
| [RouletteWheelColors.py](RouletteWheelColors.py) | Цвет сектора рулетки | По номеру от 0 до 36 определяет зелёный, красный или чёрный цвет; для номера вне диапазона сообщает об ошибке. |
| [Random.py](Random.py) | Два игральных кубика | Бросает два кубика со значениями 1–6 и предлагает повторить. Ответ `y` без учёта регистра продолжает игру, любой другой завершает. |
| [DataTime.py](DataTime.py) | Время с контрольной суммой | Без ввода выводит текущее локальное время в формате `YYYY-MM-DD HH:MM:SS` и сумму кодов его символов. Функция `check(reply)` проверяет такую сумму, но сама при запуске не вызывается. |
| [Watches.py](Watches.py) | Сутки во вложенных циклах | Без ввода перебирает часы, минуты и секунды и печатает все **86 400** комбинаций за сутки. Это перечисление, а не часы реального времени. |
| [Seps&Ends.py](Seps%26Ends.py) | Разделители и окончания | Без ввода демонстрирует параметры `sep` и `end` функции `print()` на строке об основателе Python. |
| [main.py](main.py) | Песочница коротких примеров | Без ввода печатает накопленные суммы от 1 до 5 слитно (`1361015`), проверяет наличие `love` в строке и выводит HTTP-заголовок `Server` ответа сайта. |

### Примеры

**Цифровой корень** — `python3 DigitalRoot.py`:

Ввод:
```text
9875
```
Вывод:
```text
2
```

**Суммы соседей** — `python3 SumsOfTwo.py`:

Ввод (количество, затем четыре элемента):
```text
4
1
3
5
7
```
Вывод:
```text
[4, 8, 12]
```

**Корни уравнения** — `python3 EquationRoots.py`:

Ввод (коэффициенты уравнения `x² − 3x + 2 = 0`):
```text
1
-3
2
```
Вывод:
```text
1.0 2.0
```

### Особенности учебного кода

- Скрипты предполагают корректные данные из условий задач. Общей проверки ввода нет: неподходящие данные могут привести к исключению или отсутствию вывода. Например, `AllTogether.py` требует положительного числа, а `EquationRoots.py` не обрабатывает линейные уравнения и отрицательный дискриминант.
- В `ColorMixer.py` допустимы точные строки `красный`, `синий`, `желтый`, `зеленый`. Два одинаковых цвета возвращают этот цвет; однако смешивание зелёного с другим допустимым цветом **ничего не выводит**. Неизвестное название даёт `ошибка цвета`.
- В `MakingCuts1.py` и `MakingCuts2.py` сообщения о слишком коротком вводе содержат грубую и ненормативную лексику.
- Работа с `float` может давать обычные погрешности двоичного представления дробей.
- Большинство файлов выполняет код сразу при запуске **и при импорте**: это упражнения, а не готовая библиотека. Единого меню, набора автоматических тестов и файла зависимостей в репозитории нет.
- `main.py` зависит от доступности внешнего сайта и наличия заголовка `Server` в его ответе. Контрольная сумма в `DataTime.py` — учебная сумма кодов символов, не криптографическая защита.

---

## English

A collection of **53 small Python programs** written while taking a Python course on [Stepik](https://stepik.org/). Author: **Vladimir Modenov**. Comments in many files preserve the original exercise statements and creation dates from August–October 2022.

This is a learning archive, not a single application: run each `.py` file independently. The examples cover input/output, arithmetic, conditionals, loops, digit processing, strings and slicing, lists, and simple functions. The descriptive titles below do not change the original filenames.

### Running the programs

Use **Python 3** with f-string support (3.6 or later; a currently supported release is recommended). Every script except `main.py` uses only Python's standard library or built-in features.

```bash
git clone https://github.com/modenov/Python-Course-Works.git
cd Python-Course-Works
python3 DigitalRoot.py
```

Enter data in the terminal after starting a script. Usually, **each number or string goes on its own line**, with no input prompt. Use a dot as the decimal separator. On Windows, you can use `py` instead of `python3`.

Quote filenames containing `&`:

```bash
python3 "Max&Min.py"
python3 "Seps&Ends.py"
```

For `main.py`, install the third-party dependency separately:

```bash
python3 -m pip install requests
python3 main.py
```

This file is a scratchpad, **not a shared entry point**. It also requests `https://stepic.org/favicon.ico`, so it requires network access. Russian input keywords and output messages remain unchanged in the source code.

### Program catalog

#### Arithmetic, geometry, and formulas

| File | Title | Behavior / input |
| --- | --- | --- |
| [451degreesFahrenheit.py](451degreesFahrenheit.py) | Fahrenheit to Celsius | Reads a temperature `f` and calculates `5 / 9 × (f − 32)`. |
| [ReverseNumber.py](ReverseNumber.py) | Reciprocal Finder | Prints `1 / a` for a real number `a`, or a message if it is zero. It does not reverse digits. |
| [FractionalPart.py](FractionalPart.py) | Fractional Part | Reads a positive real number and subtracts its integer part. |
| [TheFirstDigitAfterThePoint.py](TheFirstDigitAfterThePoint.py) | First Decimal Digit | Extracts the first fractional digit of a positive real number using multiplication by 10 and a remainder. |
| [SelfWrittenCalculator.py](SelfWrittenCalculator.py) | Pocket Calculator | Reads two integers and `+`, `-`, `*`, or `/`. Handles unsupported operators and division by zero. |
| [DogAge.py](DogAge.py) | Dog Years Converter | Converts a dog's age to human years: 10.5 per year for the first two years, then 4 per additional year. |
| [AreaAndLength.py](AreaAndLength.py) | Circle Toolkit | The `get_circle(radius)` function returns the circumference and area for the supplied radius. |
| [Midpoint.py](Midpoint.py) | Segment Midpoint | Reads four integer coordinates, `x1`, `y1`, `x2`, `y2`; a function returns the midpoint coordinates. |
| [EquationRoots.py](EquationRoots.py) | Quadratic Roots | Reads integer coefficients `a`, `b`, `c` and prints two roots in ascending order. Assumes `a ≠ 0` and a nonnegative discriminant. |
| [AsymptoticApproximation.py](AsymptoticApproximation.py) | Harmonic Approximation | For a positive integer `n`, calculates `1 + 1/2 + … + 1/n − ln(n)`, an approximation to the Euler–Mascheroni constant. |
| [Population.py](Population.py) | Population Growth | Reads initial population `m`, daily percentage increase `p`, and number of days `n`. Prints the day and population, starting with the initial population on day one. |
| [PayTheWitcher.py](PayTheWitcher.py) | Pay the Witcher | Finds the minimum number of coins of denominations 25, 10, 5, and 1 for a nonnegative integer amount, taking larger coins first. |
| [TimurAndHisNumbers.py](TimurAndHisNumbers.py) | Guess by Halving | Counts successive halvings of a search range from 1 to `n`: `ceil(log2(n))` for `n ≥ 1`. |

#### Digits and number properties

| File | Title | Behavior / input |
| --- | --- | --- |
| [AllTogether.py](AllTogether.py) | Number Profile | For a positive integer, prints the digit sum, count, product, average, first digit, and sum of the first and last digits, in that order. |
| [Max&Min.py](Max%26Min.py) | Digit Extremes, Two Ways | Finds the largest and smallest digits using a string, then a `while` loop. **Reads two numbers**, one for each implementation. |
| [DigitalRoot.py](DigitalRoot.py) | Digital Root | Repeatedly sums the digits of a positive integer until a single digit remains. |
| [SameDigits.py](SameDigits.py) | Identical Digits? | Compares the smallest and largest characters in the input number; prints `YES` or `NO`. |
| [OrderedDigits.py](OrderedDigits.py) | Ordered Digits | Checks whether digits are nondecreasing from right to left (nonincreasing from left to right); prints `YES` or `NO`. |
| [TheSecondNumber.py](TheSecondNumber.py) | Second Digit from the Left | Repeatedly removes trailing digits to find the second digit of a positive integer `n > 9`. |
| [AmountOfNumbers.py](AmountOfNumbers.py) | Special Cube Endings | For integers `a ≤ b`, counts numbers in `[a, b]` whose cubes end in 4 or 9. |
| [Dividers1.py](Dividers1.py) | Divisor Sum Champion | For positive integers `a < b`, prints the number in `[a, b]` with the greatest divisor sum, followed by that sum. Ties favor the larger number. |
| [Dividers2.py](Dividers2.py) | Divisibility Chart | For each number from 1 to `n`, prints the number followed by one `+` per positive divisor. |
| [PrimeNumbers.py](PrimeNumbers.py) | Primes in a Range | Reads positive bounds `a < b` and prints primes in `[a, b]` using trial division. |

#### Sequences, sums, and lists

| File | Title | Behavior / input |
| --- | --- | --- |
| [NumberSequence1.py](NumberSequence1.py) | Count Up | Reads `m`, `n` and prints integers from `m` through `n` when `m ≤ n`. |
| [NumberSequence2.py](NumberSequence2.py) | Count Either Way | Prints integers from `m` through `n` in ascending or descending order; equal bounds produce one number. |
| [NumberSequence3.py](NumberSequence3.py) | Odd Countdown | For `m > n`, prints odd numbers from `m` down through `n`. |
| [NumberSequence4.py](NumberSequence4.py) | Number Filter | Prints numbers in `[m, n]` divisible by 17, ending in 9, or divisible by both 3 and 5. |
| [SumOfNumbers.py](SumOfNumbers.py) | Counted Sum | Reads `n`, followed by `n` integers, and prints their sum. |
| [SumOfNumbers2.py](SumOfNumbers2.py) | Sum Until Negative | Adds nonnegative integers until the first negative input, which is excluded from the sum. |
| [NumberOfFives.py](NumberOfFives.py) | Top Grade Counter | Reads grades from 1 to 5 and counts the fives. Any number outside that range, including 0, ends input. |
| [SumOfFactorials.py](SumOfFactorials.py) | Factorial Sum | Computes `1! + 2! + … + n!` for a positive integer `n` using nested loops. |
| [SumsOfTwo.py](SumsOfTwo.py) | Neighbor Sums | Reads `n ≥ 2`, followed by `n` integers, and prints a list of the `n − 1` adjacent-pair sums. |
| [NestedLists.py](NestedLists.py) | Nested List Pitfalls | With no input, demonstrates shared references in `[[1] * 3] * 3` versus independent rows, then contrasts incorrect and correct global-extrema searches. |

#### Strings and slicing

| File | Title | Behavior / input |
| --- | --- | --- |
| [CityNames.py](CityNames.py) | Shortest and Longest City | Reads three names and prints the shortest, then the longest. Ties favor the first name entered. |
| [Palindrome.py](Palindrome.py) | Mirror Word | Lowercases a string and compares it with its reverse; prints `YES` or `NO`. Does not remove spaces or punctuation. |
| [MakingCuts1.py](MakingCuts1.py) | Seven String Operations | For a string of at least 3 characters, prints its length, triple repetition, first character, first and last three characters, reversal, and text without the outer characters. |
| [MakingCuts2.py](MakingCuts2.py) | Slicing Workshop | For a string **longer than 5** characters, prints the third and penultimate characters, first five, all but the last two, even/odd-indexed slices, reversal, and reverse step-2 slice. |
| [TwoHalves.py](TwoHalves.py) | Swap the Halves | Swaps two halves of a string. For odd lengths, the middle character belongs to the first half. |
| [TheEndWord.py](TheEndWord.py) | Echo Until the End | Echoes input lines until the exact stop word `КОНЕЦ`, which is not printed. |
| [TheEndWord2.py](TheEndWord2.py) | Echo with Two Stop Words | Stops at either `КОНЕЦ` or `конец`. Mixed-case variants do not stop the loop. |
| [RepeatAfterMe.py](RepeatAfterMe.py) | Repeat After Me | Reads a string and prints it ten times, numbered 0 through 9. |

#### Patterns, conditionals, and demonstrations

| File | Title | Behavior / input |
| --- | --- | --- |
| [MultiplicationTable.py](MultiplicationTable.py) | Multiplication Table | For a positive integer `n`, prints `n × 1` through `n × 10`. |
| [NumberSquare.py](NumberSquare.py) | Squares with Captions | Prints each number from 0 through `n` and its square in a Russian sentence. |
| [StarTriangle.py](StarTriangle.py) | Shrinking Star Triangle | For `n ≥ 2`, prints rows of stars with lengths decreasing from `n` to 1. |
| [NumberTriangle3.py](NumberTriangle3.py) | Number Staircase | Prints `n` rows of consecutive integers: `1`, then `2 3`, then `4 5 6`, and so on. |
| [NumberTriangle4.py](NumberTriangle4.py) | Symmetric Number Pyramid | Row `i` contains numbers from 1 to `i` and back to 1 without separators: `1`, `121`, `12321`… |
| [ColorMixer.py](ColorMixer.py) | Color Mixer | Reads two Russian color names. Mixes red, blue, and yellow, and returns identical colors unchanged; see the green-color caveat below. |
| [RouletteWheelColors.py](RouletteWheelColors.py) | Roulette Pocket Color | Maps a pocket number from 0 to 36 to green, red, or black; reports an error for an out-of-range number. |
| [Random.py](Random.py) | Two Dice | Rolls two dice with values from 1 to 6 and asks to roll again. A case-insensitive `y` continues; any other answer ends the loop. |
| [DataTime.py](DataTime.py) | Timestamp with Checksum | With no input, prints the current local time as `YYYY-MM-DD HH:MM:SS` and the sum of its character codes. The `check(reply)` function verifies this sum but is not called automatically. |
| [Watches.py](Watches.py) | A Day in Nested Loops | With no input, prints all **86,400** hour/minute/second combinations in a day. It enumerates times rather than running a real-time clock. |
| [Seps&Ends.py](Seps%26Ends.py) | Separators and Endings | With no input, demonstrates the `sep` and `end` arguments of `print()` using a sentence about Python's creator. |
| [main.py](main.py) | Short Example Scratchpad | With no input, prints running sums from 1 to 5 without separators (`1361015`), checks for `love` in a string, and prints the website response's `Server` HTTP header. |

### Examples

**Digital root** — `python3 DigitalRoot.py`:

Input:
```text
9875
```
Output:
```text
2
```

**Neighbor sums** — `python3 SumsOfTwo.py`:

Input (count followed by four elements):
```text
4
1
3
5
7
```
Output:
```text
[4, 8, 12]
```

**Quadratic roots** — `python3 EquationRoots.py`:

Input (coefficients of `x² − 3x + 2 = 0`):
```text
1
-3
2
```
Output:
```text
1.0 2.0
```

### Notes on the learning code

- Scripts assume valid inputs from their exercise statements. There is no shared input validation; unsuitable data may cause an exception or no output. For example, `AllTogether.py` requires a positive integer, and `EquationRoots.py` does not handle linear equations or negative discriminants.
- `ColorMixer.py` accepts the exact strings `красный` (red), `синий` (blue), `желтый` (yellow), and `зеленый` (green). Identical inputs return that color; however, mixing green with a different accepted color produces **no output**. Unknown names produce `ошибка цвета`.
- The short-input error messages in `MakingCuts1.py` and `MakingCuts2.py` contain offensive language and profanity in Russian.
- Calculations using `float` may exhibit normal binary floating-point rounding errors.
- Most files execute immediately both when run **and when imported**: these are exercises, not a reusable library. There is no shared menu, automated test suite, or dependency file in the repository.
- `main.py` depends on an external website being reachable and returning a `Server` header. The checksum in `DataTime.py` is an educational character-code sum, not a cryptographic safeguard.
