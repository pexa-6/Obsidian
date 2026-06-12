---
U: 1
R: 2
I: 3
P: 4
---
---

- U — Напряжение (В)
	
- R — Сопротивление (Ω)
	
- I — Ток (А)
	
- P — Мощность (Вт)

---
Связано с [[🧩 Knowledge Map.canvas|🧩 Knowledge Map]]

<div align="center">  
<h1>Закон Ома</h1> 
</div>
**----------------------------------------------------------**
## Calculation:
```dataviewjs
const U = dv.current().U;
const R = dv.current().R;
const I = dv.current().I;
const P = dv.current().P;

dv.paragraph("U: I * R = " + (I * R));
dv.paragraph("R: U / I = " + (U / I));
dv.paragraph("I: U / R = " + (U / R));
```

**----------------------------------------------------------**

<div align="center">  
<h1>Мощность</h1> 
</div>
**----------------------------------------------------------**
## Calculation:
```dataviewjs
const U = dv.current().U;
const R = dv.current().R;
const I = dv.current().I;
const P = dv.current().P;

dv.paragraph("P: U * I = " + (U * I));
dv.paragraph("P: I² * R = " + ((I * 2) * R));
dv.paragraph("P: U² / R = " + ((U * 2) / R));
```

**----------------------------------------------------------**

<div align="center">  
<h1>Сопротивления</h1> 
</div>
**----------------------------------------------------------**
## Последовательное соединение:
```
Rtotal = R1 + R2 + R3 + ...
```

## Параллельное соединение
```
1 / Rtotal = 1/R1 + 1/R2 + 1/R3 + ...
```

**Для двух резисторов:**
```
Rtotal = (R1 · R2) / (R1 + R2)
```

## Делитель напряжения
```
Vout = Vin · (R2 / (R1 + R2))
```

**----------------------------------------------------------**