Связано с [[🔎 Kotlin Navigation.canvas|🔎 Kotlin Navigation]]

<div align="center">  
<h1>Encapsulation</h1> 
</div>
**--------------------------------------------------------**

---
**`Encapsulation`** – Это правило писать классы так,  
чтобы **скрыть внутренности** и **показывать только нужное**.

```Kotlin
class BankAccount {
    private var balance: Int = 0   // скрываем прямой доступ

    fun deposit(amount: Int) {
        if (amount > 0) balance += amount
    }

    fun getBalance(): Int {
        return balance
    }
}
```

---

**--------------------------------------------------------**