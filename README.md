# Árboles B y Bε

Implementación en C++17 de un árbol B y dos variantes de árbol Bε, con búsqueda por rango, simulación de I/Os y serialización en bloques de 4096 bytes. Tarea 2 del curso CC4102.

## Tecnologías

C++17 (solo biblioteca estándar), Make y Python con Matplotlib para los gráficos.

## Cómo ejecutar

```bash
cd "T2 Logs"
make clean && make selftest   # recompila y ejecuta las pruebas
```

Los experimentos necesitan un archivo `datos.bin` que no está en el repositorio. Instrucciones, formato de salida y decisiones de diseño: [`T2 Logs/README.md`](T2%20Logs/README.md).
