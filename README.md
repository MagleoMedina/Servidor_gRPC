# Servidor gRPC — almacén clave-valor distribuido

Sistema de almacenamiento **clave-valor no replicado** sobre gRPC. El servidor es persistente, atiende clientes concurrentes y se recupera solo tras un fallo. Incluye pruebas de rendimiento, escalabilidad y durabilidad que generan gráficos.

Proyecto de la materia **Sistemas Distribuidos**.

## Funcionalidades

- Almacenamiento de pares clave-valor con **Write-Ahead Log (WAL)**.
- API RPC: `Set(key, value)`, `Get(key)`, `GetPrefix(prefix)`, `Stat()`.
- Recuperación automática del estado tras caer el servidor.
- Concurrencia con bloqueos segmentados (striped locking).
- Pruebas automatizadas de:
  - latencia vs tamaño del valor,
  - durabilidad y tiempo de recuperación,
  - escalabilidad con clientes concurrentes.
- Generación automática de CSV y gráficos en `resultados/`.

## Stack

- Python 3
- gRPC + Protocol Buffers
- NumPy, Matplotlib
- Make (automatización)
- PyInstaller (ejecutables)

## Estructura

```
proto/keyvalue.proto        # contrato del servicio
proto/keyvalue_pb2*.py      # código generado
lbserver.py                 # servidor
lbclient.py                 # cliente de referencia
storage/persistence.py      # WAL y recuperación
test_script.py              # suite de pruebas y gráficos
makefile                    # setup, proto, test
resultados/                 # CSV y gráficos generados
```

## Instalación y pruebas

```bash
make setup
make proto
make test
```

El flujo levanta el servidor, corre todas las pruebas y genera los resultados en `resultados/`.

En Windows también puedes usar el ejecutable `test_script.exe`.

## Ejecución manual

`lbserver.py` y `lbclient.py` se incluyen como referencia, pero no forman parte del flujo automatizado:

```bash
python lbserver.py
python lbclient.py
```

## Notas

- El almacén no replica datos entre nodos: la durabilidad viene del WAL y de la recuperación al reiniciar.
- Los resultados de cada corrida sobrescriben los de `resultados/`.
- Trabajo en equipo con Franmari García.
