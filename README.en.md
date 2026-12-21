# Traffic Intersection Simulator (`traffic_sim_4`)

A distributed multithreaded traffic intersection simulator built with **C11** and **POSIX sockets (TCP/IP)**.

The project models a signalized traffic intersection using a client-server architecture: a central server manages the intersection state, signal phases, and queues, independent clients generate vehicle and pedestrian traffic flows, and observer clients display the system state in real time.

---

## Key Features

- **Zero external dependencies** — pure C (`-std=gnu11`) using the standard POSIX library (`pthreads`, `poll`, `getaddrinfo`).
- **Custom binary protocol (`TS41`)** over TCP (`SOCK_STREAM`) with length prefixing, network byte order (Big-Endian), packet sequence numbers (`Seq`), and acknowledgments (`MSG_ACK`).
- **Dual-stack networking (IPv4 / IPv6)** — connection and listening handled via `getaddrinfo(..., AF_UNSPEC, ...)`.
- **Two traffic signal control strategies**:
  - `fixed` — fixed-cycle phase switching;
  - `adaptive` — adaptive switching based on queue lengths and waiting times.
- **Safety and model invariants**:
  - a conflict matrix ensures incompatible directions never receive a green signal simultaneously;
  - a safety transition interval (yellow / all-red) is enforced between conflicting phases;
  - early termination of the current phase (respecting the safety transition interval) when emergency vehicles arrive (`emergency_priority`);
  - bounded queue capacity with overflow rejection tracking.
- **Fault tolerance and graceful shutdown**:
  - the server supports up to 64 concurrent connections and remains unaffected by abrupt disconnection of any client;
  - clients automatically wait for server startup with connection retries;
  - arbitrary number of observer clients (`app_observer`) with hot-plug and hot-unplug support;
  - catching `SIGINT` / `SIGTERM` on the server triggers a `MSG_SHUTDOWN` broadcast to all clients, saves summary statistics to `traffic_sim_4_server.log`, and terminates all processes cleanly with exit code `0`.

---

## Architecture

```mermaid
flowchart TB
    subgraph Server["Server (app_server)"]
        direction TB
        CTRL["Controller thread (ticks, phase switching, priority)"]
        DIRS["Direction threads 0..N-1 (queues and throughput)"]
        STATE["Model state SharedState (pthread_mutex_t + atomic_int stop)"]
        REG["Client registry up to 64 slots (per-client send_lock)"]
        ACCEPT["TCP Listener poll + accept (thread per client)"]

        CTRL <--> STATE
        DIRS <--> STATE
        STATE <--> REG
        ACCEPT <--> REG
    end

    CAR["app_client_car — Vehicle generator (direction 0..N-1)"]
    PED["app_client_ped — Pedestrian generator (direction 0..N-1)"]
    OBS["app_observer xN — Real-time console dashboard"]

    CAR <-->|"TCP (TS41)"| ACCEPT
    PED <-->|"TCP (TS41)"| ACCEPT
    ACCEPT -->|"MSG_SNAPSHOT / MSG_EVENT"| OBS
```

### Component Roles

| Component | Binary | Purpose |
| :--- | :--- | :--- |
| **Server** | `app_server` | Single source of truth for the intersection state. Drives simulation ticks, traffic signal phases, queues, and event/snapshot broadcasting. |
| **Vehicle Client** | `app_client_car` | Connects to the server with role `ROLE_CAR` for a given direction, generates vehicles with allowed maneuvers (`straight`, `right`, `left`) and an emergency vehicle ratio, and prints local logs. |
| **Pedestrian Client** | `app_client_ped` | Connects with role `ROLE_PED` and generates crosswalk call-button requests (`MSG_PED_REQUEST`). |
| **Observer** | `app_observer` | Connects with role `ROLE_OBSERVER`, receives a stream of `MSG_SNAPSHOT` and `MSG_EVENT` messages, and renders a live intersection dashboard. |

---

## Quick Start

### Requirements

- C compiler with C11 support (`gcc` or `clang`)
- `make` and `pthread` (Linux / POSIX)

### Build

```bash
make all        # Build app_server, app_client_car, app_client_ped, app_observer
make check      # Build and run protocol unit tests (test_protocol)
make test       # Run the full integration test suite (tests/run_tests.sh)
make clean      # Remove binaries and temporary log files
```

### Local Run

Convenience wrapper scripts `run_*.sh` are provided in the repository root (they automatically invoke `make` if binaries are missing). Run each in a separate terminal window:

```bash
# 1. Server (defaults to 127.0.0.1:45678, config tests/cfg_server.txt)
./run_server.sh [ip] [port] [cfg] [fixed|adaptive]

# 2. Vehicle clients for directions 0 and 1
./run_client_car.sh 127.0.0.1 45678 0 tests/cfg_client_car.txt
./run_client_car.sh 127.0.0.1 45678 1 tests/cfg_client_car.txt

# 3. Pedestrian client for direction 0
./run_client_ped.sh 127.0.0.1 45678 0 tests/cfg_client_ped.txt

# 4. Observer (dashboard view)
./run_observer.sh 127.0.0.1 45678 obs_main
```

> [!TIP]
> To disable terminal screen clearing when rendering the observer dashboard (e.g., when redirecting output to a file), set the `NO_CLEAR=1` environment variable.

### Distributed Run (Across Multiple Machines)

```bash
# Host A (Server, 192.168.1.10):
./app_server 0.0.0.0 45678 tests/cfg_server.txt adaptive

# Host B (Traffic generators):
./app_client_car 192.168.1.10 45678 0 tests/cfg_client_car.txt
./app_client_ped 192.168.1.10 45678 0 tests/cfg_client_ped.txt

# Host C (Observer):
./app_observer 192.168.1.10 45678 remote_display
```

---

## Output Interface

*(Runtime CLI output is localized in Russian.)*

### Observer Dashboard (`app_observer`)

```text
==================== [НАБЛЮДАТЕЛЬ: СВОДНЫЙ ЭКРАН] ====================
Такт: 142    | Клиент #1    (obs1) | Сервер: 127.0.0.1:45678
Светофор: ФАЗА 0 [ЗЕЛЁНЫЙ СИГНАЛ] -> разрешены направления: 0 2
----------------------- Очереди по направлениям -----------------------
Напр | Авто (в оч/вместимость) [прямо/право/лево] (экстр) | Пешеходы | Обслужено
  0  |   2/10  [1/1/0]  (экстр: 0)                   |     1    | авто: 18  пеш: 12
  1  |   3/10  [2/0/1]  (экстр: 0)                   |     0    | авто: 14  пеш: 0
  2  |   1/10  [0/1/0]  (экстр: 1)                   |     0    | авто: 15  пеш: 0
  3  |   0/10  [0/0/0]  (экстр: 0)                   |     0    | авто: 11  пеш: 0
-------------------------- Общая статистика --------------------------
Прибыло: 61   | Обслужено: 58   | Отказов: 0    | Ср. ожидание: 4.82 такта
-------------------------- Последние события -------------------------
  * такт 139: пешеход #2 нажал кнопку вызова на напр. 0
  * такт 140: авто #19 в очереди напр. 1 (всего в очереди: 3)
  * такт 141: проезд авто на напр. 0
  * такт 142: прибыло авто #21 на напр. 2 (направо, ЭКСТРЕННЫЙ)
======================================================================
```

### Local Client Output (`app_client_car`)

```text
[клиент-авто 0] подключение к серверу 127.0.0.1:45678...
[клиент-авто 0] успешно подключён (id #2, вместимость очередей 10, такт 15 мс)
[клиент-авто 0] такт 1: авто #1 (прямо) принято сервером в очередь
[клиент-авто 0] такт 2: авто #2 (направо) принято сервером в очередь
[клиент-авто 0] такт 7: авто #3 (направо, ЭКСТРЕННЫЙ) принято сервером в очередь
...
[клиент-авто 0] сервер завершил работу (получен SHUTDOWN)
[клиент-авто 0] завершение: тактов 70, отправлено 26, принято 25, отказов 0
```

---

## Network Protocol (`TS41`)

TCP communication uses fixed-structure binary messages with a 16-byte header (Big-Endian) and a payload of up to `4096` bytes (`PROTO_MAX_PAYLOAD`).

### Message Header (16 bytes)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Magic (0x54533431 = "TS41")               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Version (1)          |           MsgType             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Sequence Number (Seq)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Payload Length (bytes)                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Payload (0..4096 B)                    |
|                               ...                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Message Types

| Code | Type | Direction | Description |
| :---: | :--- | :--- | :--- |
| `1` | `MSG_HELLO` | Client → Server | Handshake: role (`ROLE_CAR`, `ROLE_PED`, `ROLE_OBSERVER`), direction, and name. |
| `2` | `MSG_HELLO_ACK` | Server → Client | Handshake response: `client_id`, `queue_capacity`, `tick_ms`, allowed maneuvers, and phases. |
| `3` | `MSG_CAR_ARRIVAL` | Car → Server | Vehicle arrival request (direction, maneuver, emergency flag). |
| `4` | `MSG_PED_REQUEST` | Ped → Server | Pedestrian crosswalk call-button press. |
| `5` | `MSG_EVENT` | Server → Observer | Real-time simulation event (arrival, queueing, passing, phase change, priority). |
| `6` | `MSG_SNAPSHOT` | Server → Observer | Full intersection state snapshot for the current tick. |
| `7` | `MSG_STATS` | Server → Observer | Final summary statistics upon simulation stop. |
| `8` | `MSG_SHUTDOWN` | Server → All | Graceful server shutdown notification (`SHUTDOWN_NORMAL` / `SIGNAL` / `ERROR`). |
| `9` | `MSG_ACK` | Server → Client | Request acknowledgment (`code == 0` — accepted, `code != 0` — rejected). |
| `10` | `MSG_ERROR` | Server → Client | Error code and descriptive message (e.g., no free client slots or protocol error). |

---

## Configuration

Model parameters are specified in a plain-text `key = value` file (example: [`tests/cfg_server.txt`](tests/cfg_server.txt)). The control strategy can also be overridden via the fourth CLI argument to `app_server`.

| Parameter | Description | Example (`tests/cfg_server.txt`) |
| :--- | :--- | :--- |
| `num_directions` | Number of intersection directions (up to `8`) | `4` |
| `num_lanes` | Number of lanes per direction (up to `4`) | `2` |
| `queue_capacity` | Maximum queue length per direction | `10` |
| `strategy` | Controller strategy: `fixed` or `adaptive` | `fixed` |
| `phase_min`, `phase_max` | Minimum and maximum green phase duration (in ticks) | `3`, `9` |
| `transition` | Safety transition interval duration (in ticks) | `2` |
| `conflicts` | Direction conflict matrix (`\|` separates rows) | `0 1 0 1 \| 1 0 1 0 \| ...` |
| `phases` | Compatible direction groups per phase | `0,2 \| 1,3` |
| `maneuvers` | Allowed maneuvers per direction (`straight`, `right`, `left`) | `straight,right \| straight,left \| ...` |
| `emergency_priority` | Emergency vehicle preemption (`1` — enabled, `0` — disabled) | `1` |
| `ticks_limit`, `sim_limit` | Tick or served-participant limit before auto-stop (`0` — unlimited) | `250`, `0` |
| `tick_ms` | Duration of a single simulation tick (ms) | `15` |

---

## Project Structure

```text
.
├── apps/                       # Executable entry points
│   ├── app_server.c
│   ├── app_client_car.c
│   ├── app_client_ped.c
│   └── app_observer.c
├── include/                    # Module header files
│   ├── app.h, client.h, server.h
│   ├── config.h, events.h, model.h
│   └── io.h, net.h, protocol.h
├── src/                        # Core simulation, networking, and threading
│   ├── server.c                # TCP server, client registry, worker threads
│   ├── controller.c            # Tick loop and phase-switching logic
│   ├── direction.c             # Per-direction processing threads
│   ├── model.c                 # Intersection state and invariants
│   ├── client.c                # Base network client with reconnect/retry
│   ├── protocol.c              # TS41 serialization/deserialization
│   ├── net.c                   # Cross-platform TCP wrappers (IPv4/IPv6)
│   └── config.c, io.c, app.c   # Config parser, thread-safe I/O, signals
├── tests/                      # Unit and integration tests
│   ├── test_protocol.c         # Protocol serialization and round-trip unit tests
│   ├── run_tests.sh            # End-to-end scenarios (clients, observers, signals)
│   └── cfg_*.txt               # Sample configuration files
├── run_server.sh               # Server launch script
├── run_client_car.sh           # Vehicle generator launch script
├── run_client_ped.sh           # Pedestrian generator launch script
├── run_observer.sh             # Observer launch script
└── Makefile
```

---

## Testing

The project includes two levels of automated verification:

1. **Protocol unit tests (`make check`)** — compiles and runs `tests/test_protocol.c`, verifying serialization, deserialization, and round-trip behavior for all message types.
2. **Integration tests (`make test`)** — runs the scenarios in [`tests/run_tests.sh`](tests/run_tests.sh):
   - building all targets with `-Wall -Wextra -Wpedantic`;
   - message exchange between the server and multiple vehicle/pedestrian clients;
   - verification of the observer dashboard (`app_observer`);
   - resilience to abrupt observer termination (`SIGKILL`) and hot-plugging a new observer;
   - client disconnection and restart without server disruption;
   - client retry handling while waiting for delayed server startup;
   - clean shutdown of the entire distributed process group on `SIGINT` with exit code `0`.
