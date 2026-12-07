# 🧬 Genericidad en C++

> Ejemplo de programación genérica con plantillas de función en C++.

## 📌 Descripción

Implementa una plantilla `mayor()` que devuelve el mayor de dos valores sin importar su tipo, e incluso admite dos tipos distintos:

```cpp
template <class T, class T2>
T mayor(T dato1, T2 dato2);
```

El programa la prueba con enteros y con números en coma flotante introducidos por teclado.

## 🗂️ Estructura

```text
Genericidad/
├── Genericidad.cpp   # Programa principal
└── mayor.h           # Plantilla de función
```

## ⚙️ Requisitos

- Visual Studio o un compilador de C++11 (`g++`, `clang++`).

## 🚀 Uso

```bash
g++ -std=c++11 Genericidad.cpp -o genericidad
./genericidad
```

---

## 👤 Autor

**Germán López Pineda** · [GitHub @me1lopig](https://github.com/me1lopig) · [Directorio de repositorios](https://me1lopig.github.io)
