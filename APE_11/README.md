# Practica 11 - Tolerancia a Fallas Bizantinas (BFT)

**Asignatura:** Sistemas Distribuidos - 6to Ciclo  
**Carrera:** Computación - FEIRNNR  
**Guía de Actividades Practico-Experimentales Nro. 011**  
**Docente:** José O. Guamán Q.

---

## Estructura del proyecto (Backend + Frontend)

```
Practica_11/
├── pom.xml                      # Configuracion Maven + dependencia Gson
├── README.md                    # Este archivo
├── src/
│   └── main/java/co/edu/unl/bft/
│       ├── core/                # Logica original del consenso BFT
│       │   ├── TipoVoto.java
│       │   ├── EstadoNodo.java
│       │   ├── Nodo.java
│       │   ├── NodoHonesto.java
│       │   ├── NodoBizantino.java
│       │   ├── Coordinador.java
│       │   ├── ResultadoRonda.java
│       │   └── SimulacionBFT.java
│       └── backend/             # Servidor HTTP embebido + API REST
│           └── BftServer.java   # Endpoints /api/parte1..4 y frontend estatico
└── src/main/resources/static/   # Frontend (HTML/CSS/JS)
    ├── index.html
    ├── style.css
    └── app.js
```

---

## Recursos

| Recurso | Detalle |
|---------|---------|
| Lenguaje backend | Java (JDK 21) |
| Servidor HTTP | `com.sun.net.httpserver.HttpServer` (JDK embebido) |
| JSON | Gson 2.10.1 |
| Frontend | HTML5 + CSS3 + JavaScript vanilla + Chart.js (CDN) |
| Build | Apache Maven |

---

## Como ejecutar

### 1. Compilar
```bash
cd /home/tayronfmv/Documentos/SistemasDistribuidos/APE_11
mvn compile
```

### 2. Ejecutar el backend (servidor + frontend)
```bash
mvn exec:java -Dexec.mainClass="co.edu.unl.bft.backend.BftServer"
```

El servidor queda escuchando en: **http://localhost:8080**

Abre esa URL en tu navegador para ver el frontend. Desde ahí puedes ejecutar cada parte de la práctica con un clic.

### 3. Detener el servidor
Presiona `Ctrl+C` en la terminal donde se ejecuta, o busca el proceso y mátalo:
```bash
pkill -f BftServer
```

---

## Endpoints REST (API)

| Endpoint | Método | Descripción |
|----------|--------|-------------|
| `/api/parte1` | GET | Info del escenario Bully (coordinador P4, mensajes, convergencia) |
| `/api/parte2` | POST | Consenso simple con N nodos (body: `{ "n": 4 }`) |
| `/api/parte3` | POST | Fallas bizantinas en varias rondas (body: `{ "n": 4, "f": 2, "rondas": 3 }`) |
| `/api/parte4` | POST | Evaluación tolerancia 0/1/2 bizantinos (body: `{ "n": 7 }`) |
| `/api/resultados` | GET | Últimos resultados almacenados |

---

## Qué hace cada parte

- **Parte 1:** Recupera el escenario de la Práctica 6 (Algoritmo Bully). Muestra procesos, falla simulada, elección y coordinador elegido (P4).
- **Parte 2:** Escenario mínimo 4 nodos, decisión "Aprobar Transacción", cada nodo vota SI/NO, el coordinador decide por mayoría.
- **Parte 3:** Selecciona nodos bizantinos que envían votos contradictorios (SI a algunos, NO a otros). Ejecuta varias rondas y detecta inconsistencias.
- **Parte 4:** Compara escenarios con 0, 1 y 2 nodos bizantinos para N=7, verifica la cota **N ≥ 3f + 1** y genera gráficos con Chart.js.

---

## Archivos eliminados (inecesarios para la nueva arquitectura)

- `Main.java` — punto de entrada de consola, reemplazado por `BftServer.java` (servidor web).
- `GraficoJFreeChart.java` + dependencia JFreeChart — los gráficos ahora se dibujan en el frontend con Chart.js.
- `target/` y `resultados/*.png` — artefactos de build y gráficos estáticos, regenerados por el frontend.
