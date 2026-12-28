# App QRandomGenerator

Esqueleto de aplicación de consola con `QCoreApplication`.

## Estado

Incompleto. El `main.cpp` solo crea la `QCoreApplication` y llama a `exec()`; todavía **no implementa ninguna funcionalidad**. En el proyecto original existe además un `main.cpp.autosave`, señal de que quedó en progreso.

## Estructura del proyecto

```
app-qrandom-generator/
├── main.cpp
└── appQRandomGenerator.pro
```

## Requisitos

- Qt 6 (QtCore)
- C++17

## Compilar y ejecutar

```bash
qmake6 appQRandomGenerator.pro
make -j4
./appQRandomGenerator
```

## Autor

Paco Woo — Práctica de la materia de **Graficación**.
