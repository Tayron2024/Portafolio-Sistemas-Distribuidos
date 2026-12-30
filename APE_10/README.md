# APE 10 — Algoritmo Bully (elección de coordinador)

**Asignatura:** Sistemas Distribuidos  
**Contenido:** Proyecto `Practica_Bully/` (dentro de `Practica_Bully.zip`) que implementa y simula el **Algoritmo Bully** de elección de coordinador en sistemas distribuidos, escrito en Java y empaquetado para ejecutar con Docker.

El proyecto simula procesos distribuidos que intercambian mensajes reales `ELECTION`, `OK` y `COORDINATOR`, provoca la caída del coordinador y registra todo el proceso de elección, midiendo mensajes y tiempo de convergencia.

## Cómo está organizado el entrega

```
APE_10/
├── Practica_Bully.zip         # Proyecto ejecutable (descomprimir para usar)
├── Ape_10_Morales_Tayron.docx.pdf   # Informe de la práctica
└── README.md                  # Este archivo
```

Al descomprimir el zip se crea `Practica_Bully/` con:

```
Practica_Bully/
├── run.sh                     # Orquestador: ./run.sh [guia|comparar|fallas|todo] [maxN]
├── Dockerfile                 # Imagen multi-etapa (JDK 21 -> JRE alpine)
├── docker-compose.yml
├── src/
│   ├── Main.java              # Modos: guia | comparar | fallas | todo
│   ├── Proceso.java           # Proceso distribuido (ID, estado, envío/recepción)
│   ├── Sistema.java           # Conjunto de procesos + red + coordinador
│   ├── Simulacion.java        # Escenario completo: falla + elección + métricas
│   ├── Mensaje.java           # Mensaje ELECTION / OK / COORDINATOR
│   ├── RedSimulada.java       # Red con latencia fija y reloj virtual (eventos discretos)
│   ├── Registro.java          # Cronología y contadores de mensajes
│   ├── Registro.java
│   ├── Resultado.java         # Datos de salida de una simulación
│   ├── Salida.java            # Salida duplicada consola/archivo
│   └── README.md              # README interno del proyecto
└── resultados/                # Logs (*.log) y CSV generados al ejecutar
```

## Requisitos

| Opción | Requisito |
|--------|-----------|
| **Con Docker** (recomendado) | Docker instalado. No hace falta instalar Java en el host. |
| **Sin Docker** | JDK 21+ y `javac`/`java` disponibles. |

## Ejecución rápida con Docker

Desde `APE_10/`:

```bash
unzip Practica_Bully.zip
cd Practica_Bully
chmod +x run.sh
```

Modos disponibles:

| Comando | Descripción |
|---------|-------------|
| `./run.sh guia` | Escenario exacto de la guía (P1..P5, P5 coordinador, P5 cae, P2 detecta). Resultado esperado: nuevo coordinador **P4**, **9 mensajes** (3 ELECTION + 3 OK + 3 COORDINATOR), convergencia **2 ut**. |
| `./run.sh comparar [maxN]` | Repite el escenario para N = 3..maxN (por defecto 12) y exporta `resultados/comparacion.csv`. |
| `./run.sh fallas` | Falla simultánea de varios procesos, incluido el detector. |
| `./run.sh todo` | Ejecuta los tres modos anteriores (por defecto). |

Ejemplos:

```bash
./run.sh                  # modo "todo" por defecto
./run.sh guia             # solo el escenario de la guía
./run.sh comparar 10      # compara de N=3 a N=10
```

Equivalente con Docker Compose:

```bash
docker compose up --build          # modo "todo"
docker compose run --rm bully guia # un modo específico
```

Los resultados quedan en `resultados/` (`*.log` y `comparacion.csv`).

### Sin Docker (opcional)

```bash
javac -encoding UTF-8 -d out src/*.java
java -cp out Main todo
```

## Resultado esperado del escenario de la guía

Con P1..P5 activos y P5 como coordinador:

1. P5 se desactiva y P2 detecta la falla.
2. P2 envía `ELECTION` a P3 y P4; ambos responden `OK`.
3. P3 envía `ELECTION` a P4; P4 responde `OK` y, al no tener procesos superiores activos, se declara coordinador.
4. P4 envía `COORDINATOR` a P1, P2 y P3.

Resultado: **nuevo coordinador P4**, **9 mensajes** y convergencia de **2 ut**.

## Notas para la comprobación

- Ejecuta `./run.sh guia` y muestra que se elige un nuevo coordinador tras la caída del anterior, con el conteo de mensajes (ELECTION/OK/COORDINATOR) y el tiempo de convergencia.
- Los registros de cada ejecución quedan en `resultados/` para presentarlos como evidencia.
- El informe detallado está en `Ape_10_Morales_Tayron.docx.pdf`.
