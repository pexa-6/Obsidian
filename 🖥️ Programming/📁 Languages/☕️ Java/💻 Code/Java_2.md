Связано с [[🔎 Java Navigation.canvas|🔎 Java Navigation]]

# Java
**----------------------------------------------------------**

---

_____________Колекцій____________

                       ArrayList 

  

Колекція це проще сказано дінамичний масив записуця так.

                       Приклад:

import java.util.ArrayList:

  

public class Main {

     public static void main(String[] args) {

          ArrayList<Integer> numbers = new ArrayList<>();

          numbers.add(5);

          numbers.add(50);

          numbers.add(1, 30);

         System.out.print(numbers.    

        get(0));

     }

  

                     Пояснення:

Ми тут імпортували нашу колекцію і записали разбор запису діманичного масиву.

  

ArrayList<Integer> numbers = new ArrayList<>();

  

ArrayList це назва коду.

В трикутні дужки ми записуємо тип даних тіки назву типу пишемо повною.

numbers це назва нашого діманичного масива.

new це ми видали колекції пам'ять.

ArrayList<>(); це часть коду а в круглих дужках можна записувати елементи.

  

  

  

numbers.add(5);

  

numbers це до якого діманичного масиву ми щя говоримо.

.add(5); це ми додали до колекції новий елемент з значенням 5.

  

  

numbers.add(1, 30);

  

Це то саме що просто ми додавали тіки ми додали число 30 до 1 елемента а то яке було ранче 1 елементом то воно стало 2 елементом.

  

  

System.out.print(numbers.get(0));

  

Ми тут виводимо 0 елемент колекції.

  

P.S. Дінамичний масив від просто масива даних відрізняються тим що в простого масива скільки ми задали елементів більше менше ми зробити не зможемо а в діманичного можна додавати і віднімати.

  

Ще є numbers.size() можна писати в print і т.д. а виводе воно дліну колекції тіки воно рахує не з 0 а починає з 1.

  

І якщо ми хочемо видалити якісь елемент треба написати numbers.remove(1); в такому случаю видалеця 1 елемент.

А numbers.clear(); видалить весь дінамичний масив.

  

                    LinkedList

                     Приклад:

  

import java.util.LinkedList;

  

public class Main {

     public static void Main(String[] args) {

           LinkedList<Float> numbers2 = new LinkedList<>();

           numbers.add(5.3f);

     }

}

  

                 Пояснення:

LinkedList і ArrayList по функціоналу однакові ну якщо ми часто щось змінюємо в колекції додаємо віднімаємо то для чого більше пітходе LinkedList він бистріше з цим справляє ця.

А вот якщо нам просто потрібний динамічний масив і ми не будем його так змінювати для цього берут ArrayList.

___________________________________

––––––––––––––––––––––––

  

________public_static_void_________

                    Приклад:

  

public static void main(String[] args) {

     info("Hello");

     String java = "Java";

     info(java);

     info("");

}

  

public static void info(String word) {

     System.out.print(word);

     System.out.print("!");

}

                    Пояснения:

В нас є код який треба часто писати для такого случаю є public static void це як def в Python тіки пишеця по інакшиму.

  

 public static void це сама назва коду.

  

 info це назва тіпа java def в Python.

  

А в дужках пишуця параметри тіпа якщо нам треба в def якась пиреманая ілі щось інше і ми пишемо її назву java не зрозуміє бо вони тіпа в різних блоках а в дужках ми пишемо що нам треба з її public static void main но коли ми пишемо треба писати так.

  

В дужках якщо пиреманая то String word тип даних такий самий как і в public static void main і назва така сама но цього буде мало там де ми писали info(); це в public static void main ми в дужках info пишем вже тіки назву або число ілі текст це як треба тіпа ми можемо присвоїти word пиременою ілі самому word якесь значення в () info в public static void і все.

  

info(); В public static void це ми викликаєм наш def.

  

      Ще один приклад як можна         

                       писати:

  

public static void main(String[] args) {

     short num1 = 7;

     short num2 = 3;

     int result = summa((short) num2, num1);

  

     info(String.value0f(result))

}

  

public static void summa(short a, short b) {

     int res = a + b;

     System.out.print(res);

     return res;

}

  

public static void info(String word) {

     System.out.print(word);

     System.out.print("!");

}

  

                    Пояснення:

  

info(String.value0f(result)) це ми перевели тип даних int в String.

___________________________________

––––––––––––––––––––––––

  

___________class_в_Java__________

   Руководство як треба сделать     

                         class

  

Пункт №1

ПКМ по основному пакету.

￼

  

Пункт №2

Наводимо курсор на New.

￼

  

Пункт №3

ЛКМ по Java Class.

￼

  

Пункт №4

там де Name вписуємо назву нашого Class як правило вона має сублюдати логичну назву для чого ми создаємо цей Class.

￼

  

            Записування Class

package urok12;

  

public class Transport {

  

     public float speed;

     public int weight;

     public String color;

     public byte[] coordinate;

}

              Записування Main 

package urok12;

  

public class Main; {

  

     public static void main(String[] args) {

          Transport bmw = new Transport();

  

          bmw.speed = 255.5f;

          bmw.weight = 2500;

          bmw.color = "White";

          bmw.coordinate = new byte[] {0, 0, 0};

     } 

                   Пояснения:

В class так само как и в Main ми пишемо package названия должны бить однаковеми в даному випадку це urok12.

  

public class Transport це ми відкрили class названия пишеця з того что ми писали в 4 пункте.

  

public float speed; це поле так само все остальний так сказать характеристики.

  

Transport bmw = new Transport(); це ми обращаємся до class в Main ми йому дали назву bmw в Main но можна зробити ще так сказати class Transport в Main тіки вже під їнчею назвою або зробити class наслідник.

  

bmw.speed = 255.5f; це ми нашому полю давали значення так само з всіма їнчема полями з class в Main.

___________________________________

––––––––––––––––––––––––

  

______Модифікатор_доступа_____

    Є три модифікатора доступа 

                    Приклад:

public - це публічний модифікатор доступа пояснення коли ми прописали його до класу, методу, полю і т.д. то получається що куда ми дописали public воно автоматически робеця до всього доступне з любого файла ілі класа і т.д.

  

protected - цей вже модифікатор доступа доступний тіки для самого себе і класам наследникам.

  

private - це закритий модифікатор доступа він доступний тіки там де його зробили.

___________________________________

––––––––––––––––––––––––

  

________Конструктори_Class______

     Пишуця конструктори в класі.

                      Приклад: 

                         Class

package urok12;

  

  

public class Transport {

     private float speed;

     private int weight;

     private String color;

     private byte[] coordinate;

  

  

     public Transport(float speed, int weight, String color, byte[] coordinate) {

        System.out.println("Object creted");

       setValues(speed, weight, color, coordinate);

       System.out.println(this.getValues());

     }

  

     public void setValues(float speed, int weight, String color, byte[] coordinate) {

    this.speed = speed;

    this.weight = weight;

    this.color = color;

    this.coordinate = coordinate;

}

  

     public String getValues() {

         String info = "Speed: 0 - " + this.speed + " Wight: " + this.weight + " Color: " + this.color + "\n";

         String infoCoordinates = "Coordinates: X Y Z\n";

  

         for(int i = 0; i < this.coordinate.length; i ++)

        infoCoordinates += this.coordinate[i] + "\n";

  

         return info + infoCoordinates;

  

}

                          Main

package urok12;

  

  

public class Main {

     public static void main(String[] agrs) {

          Transport bmw = new Transport(250.5f, 2500, "While", new byte[] {0, 0, 0});

     }

}

                  Пояснення:

this. Це то саме що і self в Python тіки він шукає в самому класі.

  

Конструктор це в класі public з такой самой назвою що і у класа.

  

Як правило начальні поля які ми пишемо должні мали модифікатор доступа private.

  

Сама суть конструктора це що приходеця менше писати в Main.

___________________________________

––––––––––––––––––––––––

  

_________class_наследник________

Для класа наследника треба зробити новий клас і написати так.

                     Приклад:

package urok12;

  

public class Car extends Transport {

  

}

                   Пояснення:

Пишеця назва яку ви хочете після ней extends і вже клас який буде батьківським.

  

P.S. з класом наслідником є проблема з тим що не переносеця правильно конструктор треба писати так.

                     Приклад:

public Car (float speed, int weight, String color, byte[] coordinate) {

super (speed, weight, color, coordinate);

}

                  Пояснення:

super (); то саме що і this тіки воно шукає в батьківському класі можна ще писати як super.speed = 10; і т.д. 

___________________________________

––––––––––––––––––––––––

  

____________@Override____________

@Override нужен для переписування якогось модуля батьківського класа в наслідник тіпа вот так.

                      Приклад:

  

                    Насліднику:

@Override

public void setValues(float speed, int weight, String color, byte[] coordinate) {

     super.setValues(speed, weight, color, coordinate);

     System.out.println("Наш второй метод");

}

                 Батьківський:

public void setValues(float speed, int weight, String color, byte[] coordinate) {

     this.speed = speed;

     this.weight = weight;

     this.color = color;

     this.coordinate = coordinate;

}

                    Пояснення:

Якщо вам потрібно зміни якось модуль в насліднику а цей модуль з батьківського класа то треба написати.

@Override а нише public void можна і не void дальше.

Назву того модуля що в батьківського класі.

І в дужках пишемо ті самі параметри що і в батьківського класі якщо не писати такі самі тіпа на одне менше ілі нове написати щось то це вже були як новий модуль і @Override буде не нужен.

Потом вже в цьому модуль пишемо super.назву цього модуля і в дужках всі ті самі параметри що і в дужках вище тіки без пиремен тіки назви і все можемо переписувати модуль но він переписаний буде тіки для цього наслідника.

___________________________________

––––––––––––––––––––––––

  

_____________abstract_____________

abstract нужен для того щоб ми писали мудуль в батьківському класі і писали в насліднику яку він буде робити функцію.

                      Приклад:

  

                 Батьківський:

package urok12;

  

public abstract class Transport {

     protected float speed;

  

     public abstract void moveObject(float speed);

     public abstract boolean stopObject();

}

                     Наслідки:

package urok12;

  

public class Truck extends Transport {

  

     @Override

     public void moveObject(float speed) {

     System.out.println("Наш объект двигается со скоростью: " + speed);

     }

  

     @Override

     public void stopObject() {

     this.speed = 0;

     return true;

     }

}

                    Пояснення:

Во перших щоб в нас клас бул abstract треба в батьківському класі написати в самому началі в public class Transport після public написати abstract.

Тепер ми можемо писати модуль abstract їх прикол в том що ми в батьківського класі робемо модуль public abstract void ілі щось інше, назву в дужках параметри які нам пригоди ця в модуль.

Потом ми в насліднику пишемо @Override

public void ілі щось інше назва того абстрактного модуля(в дужках все то саме що і в батьківському класі);

Тепер ми пишемо в нашому абстракт модуль.

  

P.S. abstract треба для того щоб ми робити якісь основні модуль в батьківському класі і в насліднику їхню часть із міняли.

 Тіпа в батьківському класі abstract модуль виход із транспорта в насліднику легкова мишина в цьому abstract модулю вихід трохе із міняємо а в насліднику грузавік тоже якось по інакшиму із міняємо.

  

Важне правило abstract: абстракт не може бути об'єктом тіки якоюсь функцію тіпа функція вихід.

___________________________________

––––––––––––––––––––––––

  

___________class_в_class__________

Ми можемо писати клас в класі для того щоб ми робити якісь важливі елементи допустима двіготель і його робота.

                       Приклад:

  

                   Батьківський:

package urok12;

  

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

               if(isReady)

                    System.out.println

("Двиатель исправен");

               else

                    System.out.println

("Нет, он не работает. Он проехал уже " + km + " км");

          }

  

     }

  

}

                      Наслідки:

package urok12;

  

public class Car extends Transport {

     public Engine engine = new Engine();

}

                          Main:

package urok12;

  

public static void main(String[] agrs) {

  

     System.out.println("BMW");

     bmw.engine.setValues(false, 1000);

     [bmw.engine.info](http://bmw.engine.info)();

}

                    Пояснення:

Сам код просто написано но можна тіки доповнити цей клас в класі треба для дополнительной часті класа

___________________________________

––––––––––––––––––––––––

  

_________Анонімний_class________

Анонімний клас використовують для того щоб якщо нам треба зробити об'єкт спомощу класа і нам треба новий модуль для його об'єкта но цей модуль буди тіки один раз використовуватись це для цього об'єкта то писати для ного окремий модуль в класі не логічно для цього в нас є анонімний клас.

Працює так що ми пишемо в Main назву нашого клас з якого ми будем брати весь основний код потім назву ну короче все так само як і по обичнему тіки до писуєм фігурні дужки в кінці.

                     Приклад:

                        Main: 

Car flyCar = new Car(250.5f, 2500, "While", new byte[] {0, 0, 0}) {

    @Override

    public void moveObject(float, speed) {

          super.moveObject(speed);

     }

};

                   Пояснення:

Тут можна доповнити тіки що анонімний клас не прям создає модуль а дає поміняти бо moveObject такий модуль в класі Car є він відповідає за ізду на землі а в нас літаюця машина модуль з їздой по землі треба переписати як їзда по небі вот тіпа для такого треба анонімний клас.

___________________________________

––––––––––––––––––––––––

  

_____________package_____________

            Как создать package?

Пункт №1

ПКМ по основному пакету.

￼

  

Пункт №2

Наводимо курсор на New.

￼

  

Пункт №3

ЛКМ по Package.

￼

  

Пункт №4

Вписуємо назву нашого нового пакета по англійські після точки.

￼

  

Пояснення зачем нужен package:

  

В нас по умолчанию вже коли ми создаємо новий проект создаєця папка і в ній наш клас Main.

Но в дальнейшом ми будем багато робити класів і тримати їх всі в одної папки не удобно і для цього і є в нас возможности создавати нові папки в основні парці а в них класи і т.д.

                  Как писать?:

          Клас в папці яка папці 

  

package com.urok12.db;

  

public class DB {

  

}

           Main в основні папці

package com.urok12;

  

import com.urok12.db.DB;

  

public class Main {

     public static void main(String[] agrs) {

  

     }

}

                   Пояснення:

import com.urok12.db.DB; це я імпортирувал в main з папки db DB клас можна імпортірувати тіки клас цільний пакет не можна.

Ще можна в DB клас який в db папці імпортірувати класи з других папок тіпа допустим import com.urok12.Maim; цей кусок кода якщо написати в DB то ми в ного імпортирувал main з їнчой папки.

І ми можемо використовувати з ного разні параметри пиремени і т.д.

___________________________________

––––––––––––––––––––––––

  

______Прикольна_фішка_java_____

                    Приклад:

info();

info("Hello world");

  

public static void info() {

     System.out.print("Hello");

}

  

public static void info(String word) {

     System.out.print(word + "!");

}

                  Пояснення:

Ми пишемо дважди info но призиваєця два різних модуля бо для ного ми написали по разниму там з параметрами і призвали з параметрами а там без сама суть цього що не треба багато запоминати назв.

___________________________________

––––––––––––––––––––––––

  

_____________Interface_____________

Interface создаєця так само як часа клас тіки там де вписуємо назву нише надо нажати Interface.

                      Приклад:

ЛКМ по Interface потім в строку де Name вписуємо назву нашого інтерфейса як правило пишут так I і без пробілу по англійські приклад ILights.

￼

           Пояснення Interface:

Сам Interface похожий на abstract тоже не можна создавати об'єкти тіки схеми ілі по інакшому шаблони.

                  Приклад коду:

                       Interface:

  

package urok;

  

public interface ILights {

  

     boolean isOn = false;

  

     void setLight(boolean set);

     void blinkLight

  

}

                           Car

Package urok;

  

public class Car extends Transport implements ILights {

  

     private boolean isOn;

  

     @Override

     public void setLight(boolean set) {

          this.isOn = set;

     }

  

     @Override

     public void blinkLight() {

          System.out.println("ми моргаємо фарами");

     }

}

                   Пояснення:

Сам interface ми создали для того щоб в ном написати модуль і вних якісь функції а в других класах ми їх дописуємо або додаємо.

Вот щоб додати до класа interface ми в заголовку класа пишемо implements і назву interface потім ми в класі пишемо @Override і нише модуль назву його і все т.д. но якщо ми захочемо в класі де іспользуємо interface і в його модуль іспользовати його поля-типиданих в на не получеця можна писати в класі де модуль interface но з інтерфейса поля іспользовати в класі не можна.

  

P.S. якщо ви случйно создали class а не interface просто заменіть class на interface і так само якщо в нас ситуація на оборот.

Ще важно отметіть що сам Interface нужен для более мелких схем а abstract для більших.

___________________________________

––––––––––––––––––––––––

  

  

  

      Конец 2 часть по Java коду

  

.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.·.

---

**----------------------------------------------------------**