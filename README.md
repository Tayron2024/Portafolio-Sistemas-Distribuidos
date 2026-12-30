# Portafolio de Sistemas Distribuidos

**Universidad Nacional de Loja – FEIRNNR, Carrera de Computación**  
**Asignatura:** Sistemas Distribuidos · **Ciclo:** 6to · **Docente:** José O. Guamán Q.  
**Estudiante:** Tayron Morales (y compañeros indicados por práctica)

---

## Presentación

Registro de las once Actividades Práctico-Experimentales (APE) de la asignatura. La progresión abarca desde el análisis de arquitecturas distribuidas hasta la comunicación desacoplada, sincronización, tolerancia a fallas y consenso bizantino. Cada carpeta contiene el informe en PDF, el código fuente (cuando aplica) y un `README.md` con instrucciones de ejecución.

---

## Mapa de prácticas

| Práctica | Tema | Tecnologías | Integrantes |
|:---:|---|---|---|
| [**APE 01**](APE_01/README.md) | Arquitecturas distribuidas (cliente-servidor, P2P, multicapa, microservicios) | Draw.io | Tayron Morales, Ariana Córdova, Jorge Luzuriaga, Emilio Jaramillo |
| [**APE 02**](APE_02/README.md) | Cliente-servidor mediante archivos compartidos | Python | Tayron Morales |
| [**APE 03**](APE_03/README.md) | Sincronización de procesos (semáforos, mutex y concurrencia) | Java, Spring Boot, React, Vite | Mateo Rojas, Leonardo Sánchez, Tayron Morales |
| [**APE 04**](APE_04/README.md) | Asignación de pedidos con IPC, sockets TCP y agente IA | Python, sockets, `multiprocessing`, Open WebUI | Tayron Morales, Mateo Rojas, Leonardo Sánchez |
| [**APE 05**](APE_05/README.md) | Mensajería pub/sub y persistencia | Python, Mosquitto, RabbitMQ, SQLite, Docker | Tayron Morales |
| [**APE 06**](APE_06/README.md) | Microservicios Fleet Monitor | Java, Spring Boot, Spring AMQP, H2, Docker | Sin especificar en PDF |
| [**APE 07**](APE_07/README.md) | Exclusión mutua distribuida (centralizado, Ricart & Agrawala, anillo) | Python (`multiprocessing`) | Tayron Morales |
| [**APE 08**](APE_08/README.md) | Sincronización de relojes (Cristian, Berkeley, Lamport, Vectores) | Python, VMware, Debian, Wireshark, `tc netem` | Tayron Morales |
| [**APE 09**](APE_09/README.md) | Exclusión mutua e inanición en anillo de token | Python (`multiprocessing`) | Tayron Morales |
| [**APE 10**](APE_10/README.md) | Algoritmo Bully: elección de coordinador ante fallas | Java, Docker, Docker Compose | Tayron Morales |
| [**APE 11**](APE_11/README.md) | Consenso tolerante a fallas bizantinas (BFT) | Java 21, Maven, Gson, HTML/JS, Chart.js | Tayron Morales |

---

## Estructura del repositorio

```text
Portafolio-Sistemas-Distribuidos/
├── README.md
├── .gitignore
├── APE_01/  README.md · APE 1 SD.pdf · Pratica_01.md
├── APE_02/  README.md · Practica_02.pdf · Ape2/
├── APE_03/  README.md · Practica_03.pdf · Practica_03.zip
├── APE_04/  README.md · Practica_04.pdf · Practica_04.zip
├── APE_05/  README.md · Practica_05.pdf · Practica_05.zip · Ape5.md
├── APE_06/  README.md · Practica_06.pdf · Practica_06.zip
├── APE_07/  README.md · algoritmos_exclusion.py
├── APE_08/  README.md · reloj.zip · Ape_08_Morales_Tayron.docx.pdf
├── APE_09/  README.md · lab_mutual_exclusion.zip · Tayron_Morales_APE9.pdf
├── APE_10/  README.md · Practica_Bully.zip · Ape_10_Morales_Tayron.docx.pdf
└── APE_11/  README.md · Archivador.tar.gz · Ape_11_Morales_Tayron.docx.pdf
```

---

## Requisitos del entorno

* **Python:** 3.10+ (APE 02, 04, 05, 07, 08, 09)
* **Java (JDK):** 21+ (APE 03, 06, 10, 11)
* **Maven:** 3.9+ (APE 03, 06, 11)
* **Node.js / npm:** 18+ (APE 03)
* **Docker y Docker Compose:** (APE 05, 06, 10)
* **Adicionales:** Open WebUI / Ollama (APE 04, opcional), VMware + Debian y Wireshark/`tcpdump` (APE 08).

**Nota sobre puertos:** APE 05 y APE 06 comparten los puertos de RabbitMQ (`5672` y `15672`); no deben ejecutarse simultáneamente.

---

## Ejecución rápida

| Práctica | Comando principal |
|:---:|---|
| APE 01 | Lectura de `APE 1 SD.pdf` o `Pratica_01.md`. |
| APE 02 | `python3 servidor/servidor.py` y `python3 cliente/cliente.py` (desde `Ape2/`). |
| APE 03 | `mvn spring-boot:run` en cada `ejercicio-N`, más `npm install && npm run dev` en `frontend/`. |
| APE 04 | `pip install -r requirements.txt` y `python3 main.py`. |
| APE 05 | `docker compose up -d`, luego `suscriptor_sqlite.py`, `mqtt_rabbitmq_bridge.py` y `simulador_sensores.py`. |
| APE 06 | `./start.sh`, o `docker compose -f docker-compose-rabbitmq.yml up -d` y `mvn spring-boot:run`. |
| APE 07 | `python3 algoritmos_exclusion.py` (seleccionar opción 1, 2 o 3). |
| APE 08 | Descomprimir `reloj.zip` y seguir `codigo/INSTRUCCIONES_EJECUCION.md` o `./ape8.sh up`. |
| APE 09 | Descomprimir `lab_mutual_exclusion.zip`, luego `python3 algoritmos_exclusion.py` o `python3 experimento_inanicion.py`. |
| APE 10 | `./run.sh` (modos: `guia`, `comparar`, `fallas` o `todo`). |
| APE 11 | `mvn compile` y `mvn exec:java -Dexec.mainClass="co.edu.unl.bft.backend.BftServer"` (`http://localhost:8080`). |

---

## Notas de revisión

* **APE 01:** falta la conclusión de Ariana Córdova y el diagrama del caso de estudio.
* **APE 04:** el título del PDF menciona Node.js/REST, pero la implementación es en Python (IPC, sockets e IA).
* **APE 05:** el encabezado del PDF conserva la plantilla de la práctica 1.
* **APE 06:** API con datos estáticos de ejemplo y preguntas de control pendientes. Los guiones indican Java 17 / Spring Boot 3.2, pero el proyecto usa Java 25 / Spring Boot 3.5.16.
* **Repositorio:** `.gitignore` excluye directorios generados (`target/`, `dist/`, `__pycache__/`, `node_modules/`).

---

## Evaluación

Todos los APE están publicados con su `README.md` individual para demostrar su funcionamiento ante la selección de cualquier práctica durante la revisión.

*Tayron Morales — Ciclo 6to de Computación, UNL–FEIRNNR*
