# README6.md
# Лабораторная работа №6: Создание внутренней формы представления программы

**Название:** Создание внутренней формы представления программы (тетрады и ПОЛИЗ) для арифметических выражений

**Автор:** Еловикова К.С.

**Дисциплина:** Теория формальных языков и компиляторов

**Группа:** АВТ-313

## Вариант задания 
E → T A

A → ε | + T A | - T A

T → F B

B → ε | * F B | / F B

F → num | id | (E)

id → letter {letter | digit | _}

num → digit {digit}

### Примеры верных строк

**Пример 1:**
a + b * c

**Пример 2:**
10 + 20 - 5

**Пример 3:**
(a + b) * (c - d)

**Пример 4:**
(5 + 3) * 2

**Пример 5:**
a + b * (c - d) / e

---

## Лексические и синтаксические ошибки

### Диаграмма лексера

```mermaid
stateDiagram-v2
    [*] --> S0_START
    
    S0_START --> S1_BUKVA: буква (a-z, A-Z)
    S0_START --> S2_CIFRA: цифра (0-9)
    S0_START --> S3_OP: '+', '-'
    S0_START --> S4_OP: '*', '/'
    S0_START --> S5_SKOBKA: '(', ')'
    S0_START --> ERROR: другой символ
    
    S1_BUKVA --> S6_IDENT: буква/цифра/_
    S1_BUKVA --> VYHOD_ID: другой символ
    
    S6_IDENT --> S6_IDENT: буква/цифра/_
    S6_IDENT --> VYHOD_ID: другой символ
    
    S2_CIFRA --> S7_CHISLO: цифра
    S2_CIFRA --> VYHOD_CHISLO: другой символ
    
    S7_CHISLO --> S7_CHISLO: цифра
    S7_CHISLO --> VYHOD_CHISLO: другой символ
    
    S3_OP --> VYHOD_OP: конец токена
    S4_OP --> VYHOD_OP: конец токена
    S5_SKOBKA --> VYHOD_SKOBKA: конец токена
    
    VYHOD_ID --> [*]
    VYHOD_CHISLO --> [*]
    VYHOD_OP --> [*]
    VYHOD_SKOBKA --> [*]
    ERROR --> [*]
```

