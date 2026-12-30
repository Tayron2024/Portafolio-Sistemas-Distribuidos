# APE 09 — Exclusión Mutua: experimento de inanición (anillo de token)

**Asignatura:** Sistemas Distribuidos  
**Contenido:** Proyecto `lab_mutual_exclusion/` (dentro de `lab_mutual_exclusion.zip`) con dos scripts en Python 3 (librería estándar):

1. `algoritmos_exclusion.py` — los 3 algoritmos clásicos de exclusión mutua con menú interactivo:
   - Servidor centralizado
   - Ricart y Agrawala
   - Anillo de token
2. `experimento_inanicion.py` — variante del **anillo de token** diseñada para demostrar **inanición (starvation)**: el nodo 0 inicia con el token, **siempre quiere entrar a la sección crítica** y usa un ciclo muy rápido fuera de ella, mientras los nodos 1 y 2 tienen comportamiento normal. Como el nodo 0 retoma el token casi inmediatamente, los otros nodos pueden quedarse sin acceder a la SC durante varias rondas.

## Cómo está organizado el entrega

```
APE_09/
├── lab_mutual_exclusion.zip    # Proyecto (descomprimir para usar)
├── Tayron_Morales_APE9.pdf     # Informe de la práctica
└── README.md                   # Este archivo
```

Al descomprimir el zip se crea `lab_mutual_exclusion/` con:

```
lab_mutual_exclusion/
├── algoritmos_exclusion.py     # 3 algoritmos + menú interactivo (mismo que APE 07)
├── experimento_inanicion.py    # Anillo de token con nodo 0 "glotón" (inanición)
└── __pycache__/                # Bytecode compilado (ignorar)
```

## Requisitos

- Python 3
- No se requieren paquetes externos (solo librería estándar)

## Ejecución

Desde `APE_09/`, descomprime el zip:

```bash
unzip lab_mutual_exclusion.zip
cd lab_mutual_exclusion
```

### Ejecutar el menú de los 3 algoritmos

```bash
python3 algoritmos_exclusion.py
```

Selecciona `1` (centralizado), `2` (Ricart y Agrawala) o `3` (anillo de token). Cada nodo entra 2 veces a la sección crítica.

### Ejecutar el experimento de inanición

```bash
python3 experimento_inanicion.py
```

Salida esperada: el nodo 0 entra a la sección crítica en casi todas las rondas (siempre quiere SC + ciclo rápido de 0.2 s fuera de SC), mientras los nodos 1 y 2 ven pasar el token sin poder usarlo o usarlo pocas veces — eso es la **inanición**.

```
--- Experimento de Inanición: Anillo de Token ---
Nodo 0: quiere la SC SIEMPRE + ciclo rápido fuera de SC
Nodos 1 y 2: comportamiento normal

[Anillo-Inanicion] NODO 0 ENTRANDO a la Sección Crítica...
[Anillo-Inanicion] Nodo 0 pasa Token a Nodo 1 (usó SC: True)
[Anillo-Inanicion] Nodo 1 pasa Token a Nodo 2 (usó SC: False)
[Anillo-Inanicion] Nodo 2 pasa Token a Nodo 0 (usó SC: False)
[Anillo-Inanicion] NODO 0 ENTRANDO a la Sección Crítica...
...
```

## Notas para la comprobación

- Ejecuta `experimento_inanicion.py` y verifica que el nodo 0 acceda a la SC muchas más veces que los nodos 1 y 2 (inanición del anillo de token cuando un nodo no libera el token con justicia).
- Ejecuta `algoritmos_exclusion.py` y elige cualquiera de las 3 opciones; comprueba que los nodos entren a la SC de forma ordenada (exclusión mutua respetada) y que el programa termine.
- El informe detallado está en `Tayron_Morales_APE9.pdf`.
