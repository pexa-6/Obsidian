Связано с [[🔎 Java Navigation.canvas|🔎 Java Navigation]]
  
# Java
**----------------------------------------------------------**

## Начальный код
---

```java

package com.itproger;

  

public class Main {

    public static void main(String[] args) {

        System.out.print("Hello");

    }

}

```


Объяснение:

· package com.itproger — указывает, в какой папке находится код

· public class Main {} — объявление класса

· public static void main(String[] args) {} — главный метод, точка входа в программу

· System.out.print("Hello"); — вывод текста

---

## Print vs Println
---

Print — выводит текст без перехода на новую строку:

```java

System.out.print("Hello ");

System.out.print("World!");

```

Результат: Hello World!


Println — выводит текст с переходом на новую строку:

  
```java

System.out.println("Hello");

System.out.println("World!");

```

Результат:

```

Hello

World!

```

==================================

Спецсимволы для текста

```java

System.out.print("Hello \n\t \\World!");

```

Результат:

```

Hello

  \World!

```


Объяснение:

· \n — новая строка

· \t — табуляция

· \\ — обратный слеш

---

## Комментарии
---

Однострочный:

```java

// Это комментарий

```


Многострочный:

```java

/*

Это

многострочный

комментарий

*/

```

---

## Примитивные типы данных
---

Целочисленные:

· byte (-128 до 127) — 1 байт

· short (-32768 до 32767) — 2 байта

· int (-2³¹ до 2³¹-1) — 4 байта

· long (-2⁶³ до 2⁶³-1) — 8 байт

Пример:

```java

byte num = 120;

short num1 = 50, num2 = 10; // Можно объявлять несколько переменных

```

Важно: Нельзя использовать одно имя для переменных разных типов!

==================================

Типы данных с плавающей точкой

· float — 4 байта

· double — 8 байт

```java

float num1 = 5.505f; // Обязательно 'f' в конце

double num2 = 5.550055d; // 'd' в конце (можно без него)

```

==================================

Символьные типы данных

char — один символ:

```java

char symbol = 'H';

char numberAsSymbol = '5';

```


String — строка (не примитивный тип):

```java

String text = "Hello World";

String numbers = "52";

```

==================================

Логический тип boolean

```java

boolean isHappy = true;

boolean isEnabled = false;

```

Используется в условиях и циклах.

---

## Импорт библиотек
---

```java

import java.util.Scanner; // Импорт класса Scanner

```

java.util — пакет, откуда берем библиотеку.

---

## Работа с пользовательским вводом (Scanner)
---

```java

import java.util.Scanner;

  

public class Main {

    public static void main(String[] args) {

        Scanner scan = new Scanner(System.in);

        System.out.print("Введіть своє ім'я: ");

        String username = scan.nextLine();

        System.out.print("Привіт " + username);

    }

}

```

Объяснение:

· Scanner scan = new Scanner(System.in) — создаем объект Scanner

· scan.nextLine() — чтение строки

· scan.nextInt() — чтение числа

· scan.nextByte() — чтение byte и т.д.

---

## Математические операции
---

```java

int a = 10, b = 3;

  

// Базовые операции

int sum = a + b; // 13

int diff = a - b; // 7  

int mult = a * b; // 30

int div = a / b; // 3 (целочисленное деление)

int mod = a % b; // 1 (остаток от деления)

  

// Сокращенные формы

a++; // a = a + 1

b--; // b = b - 1

a += 5; // a = a + 5

```

Важно: При делении целых чисел дробная часть отбрасывается!

---

## Условные конструкции
---

if-else if-else:

```java

if (5 == 4) {

    System.out.print("if");

} else if (5 == 5) {

    System.out.print("else if"); 

} else {

    System.out.print("else");

}

// Результат: else if

```

Сравнение строк:

```java

// НЕПРАВИЛЬНО!

if (role == "Admin") 

  

// ПРАВИЛЬНО!

if (role.equals("Admin"))

```


Логические операторы:

· && — И (and)

· || — ИЛИ (or)

· ! — НЕ (not)

```java

boolean isHasCar = false;

if (!isHasCar) {

    System.out.print("No car");

}

```

---

## Операторы сравнения
---

· == — равно

· != — не равно

· > — больше

· < — меньше

· >= — больше или равно

· <= — меньше или равно

---

## Switch statement

---

```java

Scanner scan = new Scanner(System.in);

int num = scan.nextInt();

  

switch (num) {

    case 1: 

        System.out.print("Number is 1");

        break;

    case 5: 

        System.out.print("Number is 5");

        break;

    case 10: 

        System.out.print("Number is 10");

        break;

    default:

        System.out.print("Default case");

}

```

---

## Циклы
---

For loop:

```java

for (int i = 0; i <= 10; i++) {

    System.out.println("Element: " + i);

}

```


While loop:

```java

int i = 0;

while (i < 10) {

    System.out.println("Element: " + i);

    i++;

}

```


Do-while loop:

```java

int a = 100;

do {

    System.out.println("Element: " + a);

    a *= 100;

} while (a < 10);

// Выполнится хотя бы один раз!

```

---

## Управление циклами
---

· break; — завершает цикл

· continue; — пропускает текущую итерацию

· return; — возвращает из метода

---

## Массивы
---

Объявление и инициализация:

```java

// Способ 1

int[] nums = new int[5];

nums[0] = 1;

nums[1] = 2;

  

// Способ 2  

float[] nums2 = new float[] {5.0f, 6.45f, 89.984f};

  

// Обращение к элементам

int res = nums[2] + nums[3];

System.out.print(nums[0]);

```


Перебор массива:

```java

for (int i = 0; i < nums2.length; i++) {

    System.out.println("Element: " + nums2[i]);

}

```

---

## Многомерные массивы
---

Двумерный массив:

```java

char[][] syms = new char[2][2];

syms[0][0] = 't';

System.out.print(syms[0][0]);

  

// Инициализация значениями

byte[][] nums = new byte[][] {

    {5, 7},

    {7, 3}, 

    {2, 0}

};

nums[1][1] = 67;

```

---

## Модификаторы static, void, final
---

Static — принадлежит классу, а не объекту:

```java

public class Person {

    public static int count;

    public Person() {

        count++;

    }

}

// Использование:

Person obj1 = new Person();

Person obj2 = new Person(); 

obj2.getCount(); // Выведет: 2

```

Void — метод не возвращает значение

Final — нельзя изменить:

```java

final int COUNT = 10; // Константа

final class MyClass {} // Нельзя наследовать

final void method() {} // Нельзя переопределить

```

---

## Коллекции
---

ArrayList — динамический массив:

```java

import java.util.ArrayList;

  

ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(5); // Добавить элемент

numbers.add(1, 30); // Добавить на позицию

numbers.get(0); // Получить элемент

numbers.size(); // Размер коллекции

numbers.remove(1); // Удалить элемент

numbers.clear(); // Очистить коллекцию

```


LinkedList — лучше при частом изменении:

```java

import java.util.LinkedList;

  

LinkedList<Float> numbers2 = new LinkedList<>();

numbers2.add(5.3f);

```

---

## Методы
---

Создание методов:

```java

public static void main(String[] args) {

    info("Hello");

    String java = "Java";

    info(java);

}

  

public static void info(String word) {

    System.out.print(word);

    System.out.print("!");

}

```


Перегрузка методов:

```java

public static void info() {

    System.out.print("Hello");

}

  

public static void info(String word) {

    System.out.print(word + "!");

}

// Можно вызывать info() и info("text")

```

---

## Классы и объекты
---

Создание класса:

```java

public class Transport {

    public float speed;

    public int weight;

    public String color;

    public byte[] coordinate;

}

```


Создание объекта:

```java

Transport bmw = new Transport();

bmw.speed = 255.5f;

bmw.weight = 2500;

bmw.color = "White";

bmw.coordinate = new byte[] {0, 0, 0};

```

---

## Модификаторы доступа
---

· public — доступен везде

· protected — доступен в классе и наследниках

· private — доступен только в классе

---

## Конструкторы
---

```java

public class Transport {

    private float speed;

    private int weight;

    // ... другие поля

    // Конструктор

    public Transport(float speed, int weight, String color, byte[] coordinate) {

        System.out.println("Object created");

        setValues(speed, weight, color, coordinate);

    }

    public void setValues(float speed, int weight, String color, byte[] coordinate) {

        this.speed = speed;

        this.weight = weight;

        // ...

    }

}

  

// Использование:

Transport bmw = new Transport(250.5f, 2500, "White", new byte[] {0, 0, 0});

```

---

## Наследование
---

```java

public class Car extends Transport {

    // Конструктор наследника

    public Car(float speed, int weight, String color, byte[] coordinate) {

        super(speed, weight, color, coordinate); // Вызов конструктора родителя

    }

}

```


Переопределение методов:

```java

@Override

public void setValues(float speed, int weight, String color, byte[] coordinate) {

    super.setValues(speed, weight, color, coordinate); // Вызов родительского метода

    System.out.println("Наш второй метод");

}

```

---

## Абстрактные классы и методы
---

```java

public abstract class Transport {

    protected float speed;

    // Абстрактные методы (без реализации)

    public abstract void moveObject(float speed);

    public abstract boolean stopObject();

}

  

public class Truck extends Transport {

    @Override

    public void moveObject(float speed) {

        System.out.println("Объект двигается со скоростью: " + speed);

    }

    @Override 

    public boolean stopObject() {

        this.speed = 0;

        return true;

    }

}

```

---

## Вложенные классы
---

```java

public class Transport {

    public Engine engine = new Engine();

    class Engine {

        private boolean isReady;

        private int km;

        public void setValues(boolean isReady, int km) {

            this.isReady = isReady;

            [this.km](http://this.km) = km;

        }

        public void info() {

            if (isReady)

                System.out.println("Двигатель исправен");

            else

                System.out.println("Не работает. Проехал " + km + " км");

        }

    }

}

```

---

## Анонимные классы
---

```java

Car flyCar = new Car(250.5f, 2500, "White", new byte[] {0, 0, 0}) {

    @Override

    public void moveObject(float speed) {

        super.moveObject(speed);

        // Дополнительная логика для летающей машины

    }

};

```

---

## Пакеты
---

Создание пакета: New → Package

Импорт:

```java

package com.urok12;

import com.urok12.db.DB; // Импорт класса из другого пакета

  

public class Main {

    public static void main(String[] args) {

        DB database = new DB();

    }

}

```

---

## Интерфейсы
---

Создание интерфейса:

```java

public interface ILights {

    void setLight(boolean set);

    void blinkLight();

}

```


Реализация интерфейса:

```java

public class Car extends Transport implements ILights {

    private boolean isOn;

    @Override

    public void setLight(boolean set) {

        this.isOn = set;

    }

    @Override

    public void blinkLight() {

        System.out.println("Мигаем фарами");

    }

}

```

---

**----------------------------------------------------------**


# Ключевые особенности Java:
**----------------------------------------------------------**
  
1. Статическая типизация — все типы проверяются при компиляции

2. Объектно-ориентированный — всё является объектами (кроме примитивов)

3. Кроссплатформенность — "write once, run anywhere"

4. Автоматическое управление памятью — сборщик мусора

5. Многопоточность — встроенная поддержка потоков

**----------------------------------------------------------**