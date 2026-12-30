# APE 08 — Sincronización de Relojes Distribuidos

**Asignatura:** Sistemas Distribuidos  
**Contenido:** Proyecto completo `reloj-distribuido-main/` (dentro de `reloj.zip`) con 4 algoritmos de sincronización de relojes en sistemas distribuidos, ejecutados sobre 5 nodos (N1–N5).

## Algoritmos incluidos

| Algoritmo | Archivo principal | Puerto | Rol de N1 |
|-----------|-------------------|--------|-----------|
| **Cristian** (cliente-servidor) | `codigo/cristian_servidor.py` / `cristian_cliente.py` | 5000 | Servidor de tiempo |
| **Berkeley** (maestro-esclavo) | `codigo/berkeley_coordinador.py` / `berkeley_esclavo.py` | 5001 / 5002 | Coordinador |
| **Lamport** (reloj lógico) | `codigo/lamport_nodo.py` | 6000 | Nodo con 3 mensajes |
| **Relojes vectoriales** | `codigo/vectores_nodo.py` | 7000 | Envía a N3 |

## Cómo está organizado el entrega

```
APE_08/
├── reloj.zip                              # Proyecto completo (descomprimir para usar)
├── Ape_08_Morales_Tayron.docx.pdf         # Informe de la práctica
└── README.md                              # Este archivo
```

Al descomprimir `reloj.zip` se crea la carpeta `reloj-distribuido-main/` con:

```
reloj-distribuido-main/
├── codigo/                    # Scripts Python de cada algoritmo (solo librería estándar)
│   ├── cristian_servidor.py
│   ├── cristian_cliente.py
│   ├── berkeley_coordinador.py
│   ├── berkeley_esclavo.py
│   ├── lamport_nodo.py
│   ├── vectores_nodo.py
│   └── INSTRUCCIONES_EJECUCION.md
├── src/                       # Módulos comunes (common, cristian, lamport, berkeley, vector, tools)
├── tests/                     # Pruebas locales de cada algoritmo
├── docs/                      # Informe (informe.md) y gráficos
├── evidencias/                # Logs, CSV, capturas .pcap y capturas de Wireshark por fase
├── infra/                     # Aprovisionamiento de VMs (VMware + Debian)
├── scripts/                   # Captura de tráfico y netem (dentro de cada nodo)
├── orchestrator/              # Ejecución de las 5 fases
└── ape8.sh                    # Orquestador principal (up / down / status / destroy)
```

## Opción A — Ejecución sencilla (5 procesos / PCs locales)

Requisitos: Python 3 instalado en cada máquina; todas en la misma red (cable, Wi-Fi desactivado); IPs estáticas (ej. PC1=10, PC2=11, ..., PC5=14).

Descomprime `reloj.zip` y entra a `reloj-distribuido-main/codigo/`. Sigue `INSTRUCCIONES_EJECUCION.md`:

1. **Cristian (Fase 2):**
   - PC1 (servidor): `python3 cristian_servidor.py` (puerto 5000, deja corriendo).
   - PC2–PC5 (clientes): desincroniza el reloj manualmente, luego `python3 cristian_cliente.py`. Cada cliente imprime `t1`, `t2`, `t3`, RTT, delay, nuevo tiempo ajustado y diferencia vs servidor.
   - Captura Wireshark: `tcp.port == 5000`.

2. **Berkeley (Fase 3):**
   - PC1 (coordinador): `python3 berkeley_coordinador.py` (puerto 5001).
   - PC2–PC5 (esclavos): desincroniza el reloj a una hora distinta, luego `python3 berkeley_esclavo.py` (puerto 5002). El coordinador promedia los 5 relojes y envía el offset a cada esclavo.
   - Captura Wireshark: `tcp.port == 5001 or tcp.port == 5002`.

3. **Lamport (Fase 4):** en cada PC, `python3 lamport_nodo.py <id 0-4>`; comandos: `e <dest> <texto>` (envía), `l` (muestra contador lógico), `q` (sale). Cada integrante envía 3 mensajes a destinos distintos.
   - Captura Wireshark: `tcp.port == 6000`.

4. **Vectores de tiempo (Fase 5):** igual que Lamport con `python3 vectores_nodo.py <id 0-4>`; comandos: `l` (evento local), `e <dest> <texto>`, `v` (vector), `c [v1] [v2]` (compara vectores para detectar concurrencia).
   - Captura Wireshark: `tcp.port == 7000`.

## Opción B — Entorno completo con máquinas virtuales

El proyecto incluye aprovisionamiento automático de 4 VMs Debian (mínimo 256 MB) sobre VMware, conectadas en red virtual (`vmnet8`, NAT) que funciona en cualquier red (casa, universidad, sin internet), con latencia simulada mediante `tc netem`.

```bash
# Descomprimir primero
unzip reloj.zip
cd reloj-distribuido-main

# Levantar todo: ISO → VMs → despliegue → ping 5x5 → las 4 fases
./ape8.sh up

# Al terminar
./ape8.sh down
```

Comandos útiles:

| Comando | Qué hace |
|---------|----------|
| `./ape8.sh up` | Instala y despliega todo, ejecuta las 4 fases |
| `./ape8.sh up --sin-fases` | Deja las VMs listas sin correr las fases |
| `./ape8.sh status` | Estado de cada VM (encendida/SSH) |
| `./ape8.sh destroy` | Borra las VMs (pide confirmación) |
| `make cristian` (o `berkeley`, `lamport`, `vector`) | Corre una sola fase |
| `make test-local` | Prueba los 4 algoritmos con 5 procesos en esta máquina (sin VMs) |

Requisito extra (una sola vez en el host): `sudo dnf install -y xorg-x11-server-Xvfb xdotool` y `sudo usermod -aG wireshark $USER` (para capturas de Wireshark).

La primera instalación de las 4 VMs tarda unos 10–20 minutos según la conexión (descarga Debian netinst).

## Resultados e evidencias

- `docs/informe.md` — informe completo con resultados, capturas, tabla comparativa y preguntas.
- `evidencias/<fase>/<nodo>/` — logs, CSV y capturas `.pcap` de cada nodo.
- `evidencias/wireshark/*.png` — capturas de pantalla de Wireshark.
- `docs/img/` — gráficos del informe (se regeneran con `python3 docs/tools/graficos.py`).

## Notas para la comprobación

- Opción A: ejecuta al menos una fase completa (por ejemplo Cristian) y muestra que el cliente ajusta su reloj según la respuesta del servidor (RTT, delay, nuevo tiempo).
- Opción B: `./ape8.sh up` despliega el entorno completo y ejecuta las fases automáticamente.
- El informe detallado está en `Ape_08_Morales_Tayron.docx.pdf` (y en `reloj-distribuido-main/docs/informe.md` tras descomprimir).
