Связано с [[🔎 XML Navigation.canvas|🔎 XML Navigation]]

# 📱 Android UI Components Cheat Sheet (Views, Layouts, Widgets)

## 🧱 Basic UI Widgets

| Component                   | Description                  |
| --------------------------- | ---------------------------- |
| `TextView`                  | Вивід тексту                 |
| `EditText`                  | Поле для вводу тексту        |
| `Button`                    | Кнопка                       |
| `ImageView`                 | Картинка                     |
| `CheckBox`                  | Чекбокс                      |
| `RadioButton`               | Перемикач                    |
| `Switch`                    | Перемикач (вкл/викл)         |
| `ToggleButton`              | Кнопка-перемикач             |
| `SeekBar`                   | Слайдер                      |
| `RatingBar`                 | Зірочки рейтингу             |
| `ProgressBar`               | Індикатор прогресу           |
| `AutoCompleteTextView`      | Ввід із підказками           |
| `MultiAutoCompleteTextView` | Як вище, але багатостроковий |
| `TimePicker`                | Вибір часу                   |
| `DatePicker`                | Вибір дати                   |
| `NumberPicker`              | Вибір чисел (спінер)         |


### ✨ XML Attributes Examples

#### `TextView`

- `android:text="Hello"` – задаёт текст
    
- `android:textSize="16sp"` – размер текста
    
- `android:textColor="#000000"` – цвет текста
    
- `android:gravity="center"` – выравнивание текста
    
- `android:padding="8dp"` – внутренний отступ
    
- `android:layout_width="wrap_content"`, `match_parent` – ширина
    
- `android:layout_height="wrap_content"` – высота
    

#### `EditText`

- `android:hint="Enter name"` – подсказка в поле
    
- `android:inputType="text"` – тип ввода (text, number, phone, password)
    
- `android:maxLines="1"` – макс. количество строк
    

#### `Button`

- `android:text="Click me"` – текст кнопки
    
- `android:onClick="submitData"` – метод, вызываемый при клике
    
- `android:background="@color/blue"` – фон
    

#### `ImageView`

- `android:src="@drawable/image"` – изображение
    
- `android:scaleType="centerCrop"` – способ масштабирования
    
- `android:contentDescription="Description"` – описание (для доступности)
    

#### `CheckBox`

- `android:checked="true"` – по умолчанию отмечен
    
- `android:text="Accept terms"` – подпись рядом
    

#### `RadioButton`

- `android:checked="false"`
    
- `android:text="Option 1"`
    

#### `Switch`

- `android:textOn="ON"`
    
- `android:textOff="OFF"`
    
- `android:checked="false"`
    

#### `ToggleButton`

- `android:textOn="Enabled"`
    
- `android:textOff="Disabled"`
    

#### `SeekBar`

- `android:max="100"`
    
- `android:progress="50"`
    

#### `RatingBar`

- `android:numStars="5"`
    
- `android:stepSize="1"`
    
- `android:rating="3"`
    

#### `ProgressBar`

- `android:indeterminate="true"` – бесконечный индикатор
    
- `android:progress="60"`
    

#### `AutoCompleteTextView`

- `android:completionThreshold="1"` – сколько символов до показа подсказок
    
- `android:hint="Start typing..."`
    

#### `TimePicker`

- `android:timePickerMode="spinner"` – режим (spinner / clock)
    
- `android:hour="12"`, `android:minute="30"`
    

#### `DatePicker`

- `android:calendarViewShown="true"`
    
- `android:spinnersShown="false"`

---

## 📐 Layout Containers

|                     |                                                     |
| ------------------- | --------------------------------------------------- |
| Layout              | Description                                         |
| `LinearLayout`      | Всі елементи йдуть вертикально або горизонтально    |
| `RelativeLayout`    | Розташування відносно інших вью                     |
| `ConstraintLayout`  | Сучасний потужний layout із гнучким позиціонуванням |
| `FrameLayout`       | Один поверх одного                                  |
| `TableLayout`       | Табличне розташування                               |
| `GridLayout`        | Сітка                                               |
| `CoordinatorLayout` | Для анімацій і складних рухів                       |

---

## 📜 Scroll Containers

|                        |                                               |
| ---------------------- | --------------------------------------------- |
| Component              | Description                                   |
| `ScrollView`           | Вертикальна прокрутка                         |
| `HorizontalScrollView` | Горизонтальна прокрутка                       |
| `NestedScrollView`     | Покращений ScrollView для вкладених елементів |

---

## 📋 Lists & Collections

|                      |                                                 |
| -------------------- | ----------------------------------------------- |
| Component            | Description                                     |
| `RecyclerView`       | Потужний адаптивний список (наступник ListView) |
| `ListView`           | Старий список                                   |
| `GridView`           | Сітка елементів                                 |
| `ExpandableListView` | Список із вкладеннями                           |

---

## 🧭 Navigation & Structure

|                           |                                 |
| ------------------------- | ------------------------------- |
| Component                 | Description                     |
| `Toolbar`                 | Верхня панель з кнопками        |
| `BottomNavigationView`    | Нижня панель навігації          |
| `TabLayout`               | Вкладки                         |
| `DrawerLayout`            | Бічне меню                      |
| `NavigationView`          | Контент меню в `DrawerLayout`   |
| `AppBarLayout`            | Верхня панель, що прокручується |
| `CollapsingToolbarLayout` | Ефект приховування заголовка    |

---

## 🎨 Other Views

|               |                                       |
| ------------- | ------------------------------------- |
| Component     | Description                           |
| `View`        | Базовий блок, нічого не показує       |
| `ViewStub`    | Порожня вью для пізнього завантаження |
| `Space`       | Порожній простір                      |
| `SurfaceView` | Для кастомної графіки (ігри, відео)   |
| `TextureView` | Альтернатива SurfaceView              |
| `WebView`     | Відображення веб-контенту             |
| `VideoView`   | Програвання відео                     |

---

## 💎 Material Design Components (from AndroidX)

|                           |                             |
| ------------------------- | --------------------------- |
| Component                 | Description                 |
| `MaterialButton`          | Красива кнопка              |
| `TextInputLayout`         | Кастомні поля вводу         |
| `TextInputEditText`       | Кастомні поля вводу         |
| `FloatingActionButton`    | Плаваюча кнопка             |
| `MaterialCardView`        | Картка з ефектами           |
| `Chip`, `ChipGroup`       | Теги/категорії              |
| `Snackbar`, `BottomSheet` | Повідомлення/висувні панелі |
| `MotionLayout`            | Анімації та переходи        |

---

## 🧠 General Terms

- **Views** – Усі компоненти візуального UI
    
- **Widgets** – Інтерактивні компоненти (Наприклад. buttons, inputs)
    
- **Layouts** – Контейнери, що впорядковують інші представлення (Views)
    
- **Containers** – ScrollViews, макети, висувні ящики
    
- **Material Components** – Покращені елементи UI з Material Design












# 📱 Android UI Components Cheat Sheet (Views, Layouts, Widgets)

## 🧱 Basic UI Widgets

|ComponentDescription||
|---|---|
|`TextView`|Displays text|
|`EditText`|Input field for text|
|`Button`|Clickable button|
|`ImageView`|Displays an image|
|`CheckBox`|Checkbox toggle|
|`RadioButton`|Radio-style toggle|
|`Switch`|ON/OFF switch|
|`ToggleButton`|Toggleable button|
|`SeekBar`|Slider bar|
|`RatingBar`|Star rating indicator|
|`ProgressBar`|Loading/progress indicator|
|`AutoCompleteTextView`|Input with suggestions|
|`TimePicker`|Selects time|
|`DatePicker`|Selects date|

### ✅ Примеры и атрибуты:

`**TextView**`

- `text`: текст
    
- `textSize`: "16sp"
    
- `textColor`: "#FF0000"
    
- `gravity`: "center", "left", "right"
    
- `maxLines`: ограничение строк
    

`**EditText**`

- `hint`: подсказка
    
- `inputType`: "text", "number", "password"
    
- `textColorHint`: цвет подсказки
    

`**Button**`

- `text`: надпись на кнопке
    
- `onClick`: название метода в Activity
    
- `background`: фон (цвет, drawable)
    

`**ImageView**`

- `src`: изображение
    
- `scaleType`: "centerCrop", "fitXY"
    

`**CheckBox**` / `**RadioButton**`

- `text`: подпись
    
- `checked`: начальное состояние
    

`**Switch**` / `**ToggleButton**`

- `textOn`: текст во включенном состоянии
    
- `textOff`: текст в выключенном
    

`**SeekBar**`

- `max`: максимальное значение
    
- `progress`: текущий прогресс
    

`**RatingBar**`

- `numStars`: количество звезд
    
- `rating`: текущее значение
    

`**ProgressBar**`

- `indeterminate`: true/false
    
- `progress`: текущее значение
    

`**AutoCompleteTextView**`

- `hint`, `threshold`: с какого символа показывать подсказки
    

`**TimePicker**` / `**DatePicker**`

- `android:timePickerMode`, `android:calendarViewShown`
    

---

## 📐 Layout Containers

|                     |                                                       |
| ------------------- | ----------------------------------------------------- |
| Layout              | Description                                           |
| `LinearLayout`      | Aligns views in vertical or horizontal                |
| `RelativeLayout`    | Positions views relative to each other _(deprecated)_ |
| `ConstraintLayout`  | Modern, flexible layout                               |
| `FrameLayout`       | Stacks views on top of each other                     |
| `TableLayout`       | Arranges views in a grid of rows                      |
| `GridLayout`        | Grid-based layout                                     |
| `CoordinatorLayout` | Advanced behavior layout                              |

### 📐 Атрибуты:

**Общие для всех Layout:**

- `layout_width` / `layout_height`: "match_parent", "wrap_content"
    
- `layout_margin`: отступы
    
- `padding`: внутренние отступы
    

`**LinearLayout**`

- `orientation`: "horizontal" / "vertical"
    
- `layout_weight`: пропорция пространства
    

`**RelativeLayout**` _(устаревший)_

- `layout_below`, `layout_alignParentTop`, `layout_centerInParent`, и т.д.
    

`**ConstraintLayout**`

- `layout_constraintTop_toTopOf`, `layout_constraintStart_toStartOf`, и т.д.
    
- `app:layout_constraintDimensionRatio`: соотношение сторон
    

`**FrameLayout**`

- Нет специфичных, кладет элементы один поверх другого
    

`**GridLayout**`

- `layout_column`, `layout_row`
    

`**TableLayout**`

- Строки = `TableRow`, в каждой — элементы
    

`**CoordinatorLayout**`

- Используется с `AppBarLayout`, `FloatingActionButton`, `Snackbar`
    

---

## 📜 Scroll Containers

|   |   |
|---|---|
|Component|Description|
|`ScrollView`|Vertical scroll container|
|`HorizontalScrollView`|Horizontal scroll container|
|`NestedScrollView`|ScrollView with nested support|

**Общие атрибуты:**

- `fillViewport`: true — растягивает дочерний layout до размера экрана
    

---

## 📋 Lists & Collections

|   |   |
|---|---|
|Component|Description|
|`RecyclerView`|Modern, efficient scrollable list|
|`ListView`|Legacy vertical list|
|`GridView`|Displays items in a grid|
|`ExpandableListView`|List with collapsible items|

**Примеры атрибутов:**

- `layoutManager`: указывается в коде
    
- `dividerHeight`, `numColumns` для `GridView`
    

---

## 🧭 Navigation & Structure

|   |   |
|---|---|
|Component|Description|
|`Toolbar`|Top app bar|
|`BottomNavigationView`|Bottom navigation bar|
|`TabLayout`|Tab navigation|
|`DrawerLayout`|Side navigation drawer|
|`NavigationView`|Content in drawer|
|`AppBarLayout`|Scrolling app bar container|
|`CollapsingToolbarLayout`|Animated collapsible top bar|

**Полезные атрибуты:**

- `menu`: файл меню
    
- `app:layout_scrollFlags`, `app:tabMode`, `app:tabGravity`
    

---

## 🎨 Other Views

|   |   |
|---|---|
|Component|Description|
|`View`|Base invisible block view|
|`ViewStub`|Placeholder to inflate later|
|`Space`|Blank space|
|`SurfaceView`|For custom rendering|
|`TextureView`|Alternative rendering (video, games)|
|`WebView`|Display webpages|
|`VideoView`|Play videos|

**Примеры:**

- `WebView`: `loadUrl("https://example.com")`
    
- `VideoView`: `setVideoURI`, `start()`
    

---

## 💎 Material Design Components (from AndroidX)

|   |   |
|---|---|
|Component|Description|
|`MaterialButton`|Styled button with effects|
|`TextInputLayout`|Wrapper for input fields|
|`TextInputEditText`|Material input field|
|`FloatingActionButton`|Circular floating button|
|`MaterialCardView`|Card-style container|
|`Chip`, `ChipGroup`|Compact elements (tags, filters)|
|`Snackbar`, `BottomSheet`|Lightweight notifications/sheets|
|`MotionLayout`|Advanced motion and animation|

**Примеры и атрибуты:**

`**MaterialButton**`

- `icon`, `iconGravity`, `rippleColor`, `cornerRadius`
    

`**TextInputLayout**` **+** `**TextInputEditText**`

- `hint`, `error`, `counterEnabled`
    

`**FloatingActionButton**`

- `src`, `backgroundTint`, `elevation`
    

`**MaterialCardView**`

- `cardElevation`, `cardCornerRadius`, `strokeColor`
    

`**Chip**`

- `chipIcon`, `closeIcon`, `chipBackgroundColor`
    

`**Snackbar**`**,** `**BottomSheet**`

- `behavior`, `animationMode`
    

`**MotionLayout**`

- `app:layoutDescription`: XML анімації (MotionScene)
    

---

## 🧠 General Terms

- **Views** – All visual UI components
    
- **Widgets** – Interactive components (e.g., buttons, inputs)
    
- **Layouts** – Containers that organize other Views
    
- **Containers** – ScrollViews, Layouts, Drawers
    
- **Material Components** – Enhanced UI elements from Material Design