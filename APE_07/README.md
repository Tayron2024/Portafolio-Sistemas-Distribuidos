# APE 07 — Exclusión Mutua Distribuida

**Asignatura:** Sistemas Distribuidos  
**Contenido:** Implementación y ejecución de 3 algoritmos clásicos de exclusión mutua en sistemas distribuidos, escritos en Python 3 con la librería estándar (`multiprocessing`).

## Algoritmos incluidos

| Opción | Algoritmo | Descripción |
|--------|-----------|-------------|
| 1 | **Servidor centralizado** | Un nodo actúa de servidor: ordena las peticiones y otorga la sección crítica (SC) al siguiente en la cola. |
| 2 | **Ricart y Agrawala** | Algoritmo distribuido basado en relojes lógicos: cada nodo multicast una REQUEST, espera N-1 REPLY y usa timestamps para decidir prioridad; las peticiones con menor prioridad se diferían. |
| 3 | **Anillo de token** | Los nodos están en un anillo lógico; solo el nodo que posee el TOKEN puede entrar a la SC y luego pasa el token al siguiente. |

Cada algoritmo se ejecuta con **3 nodos (procesos)** y cada nodo entra **2 veces** a la sección crítica, simulando trabajo dentro y fuera de la SC con `time.sleep`.

## Requisitos

- Python 3 (probado con Python 3.x)
- No se requieren paquetes externos (solo librería estándar)

## Ejecución

Desde la carpeta `APE_07/`:

```bash
python3 algoritmos_exclusion.py
```

El programa muestra un menú:

```
--- Práctica de Exclusión Mutua Distribuida ---
1. Servidor Centralizado
2. Ricart y Agrawala
3. Anillo de Token

Seleccione el algoritmo a ejecutar (1-3):
```

Escribe el número del algoritmo (`1`, `2` o `3`) y presiona Enter. Verás en consola cómo los nodos piden, entran y salen de la sección crítica, y cómo se pasa el control entre ellos.

### Ejemplo de salida esperada (algoritmo 1)

```
--- Práctica de Exclusión Mutua Distribuida ---
...
[Centralizado] Nodo 0 solicitando SC...
[Centralizado] Servidor: Otorgando SC a Nodo 0
[Centralizado] NODO 0 ENTRANDO a la Sección Crítica...
[Centralizado] NODO 0 SALIENDO de la Sección Crítica.
[Centralizado] Servidor: Nodo 0 liberó la SC.
...
```

## Estructura

```
APE_07/
├── algoritmos_exclusion.py   # Código fuente con los 3 algoritmos y menú principal
└── README.md                 # Este archivo
```

## Notas para la comprobación

- Selecciona cualquiera de las 3 opciones y verifica que los nodos entren a la sección crítica de forma ordenada (sin dos nodos dentro al mismo tiempo) y que todos terminen.
- El algoritmo 1 termina porque el servidor se detiene tras `server.terminate()`.
- En el algoritmo 2 (Ricart y Agrawala) los nodos diferien respuestas según el timestamp; comprueba que cada nodo reciba sus `N-1` REPLY antes de entrar.
- En el algoritmo 3 (anillo de token) comprueba que el token dé la vuelta al anillo y que solo quien lo tenga entre a la SC.
