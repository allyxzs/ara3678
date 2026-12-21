# Rutas en bicicleta · Estimador de altitud y esfuerzo · ARA 3678

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima el esfuerzo para rutas en bicicleta con un modelo tipo Naismith: tiempo, subida por km, índice de esfuerzo y energía.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima el esfuerzo para rutas en bicicleta con un modelo tipo Naismith: tiempo, subida por km, índice de esfuerzo y energía. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Regla de Naismith: 1 hora por 5 km más 1 hora por 600 m de subida, antes del terreno.
- La subida por km separa un paseo de un día de montaña más rápido que la distancia.
- La energía aquí es una estimación de planificación, no una medida médica; come y bebe por sensación y horario.
- La carga cuenta: cada kilo extra se lleva en cada metro de subida.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:36780> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Distancia (km, tu número)** = `55.0`
- **Subida total (m)** = `620.0`
- **Bajada total (m)** = `496`
- **Mochila / carga (kg)** = `8.0`

Salidas:

- **Tiempo tipo Naismith (horas)**: `12.31`
- **Subida por km (m/km)**: `11.27`
- **Índice de esfuerzo**: `66.0`
- **Energía estimada (kcal)**: `4421.0`

```console
$ ./bin/ara3678 demo
Cycling Routes Elevation & Effort Estimator
{"agent": "ara3678", "name": "Cycling Routes Elevation & Effort Estimator", "inputs": [55.0, 620.0, 496, 8.0], "result": [12.31, 11.27, 66.0, 4421.0]}
$ ./bin/ara3678 calculate 55.0 620.0 496 8.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3678","port":36780}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no navegación: este agente no tiene mapa externo, GPS ni datos en vivo: cada distancia, escala, desplazamiento y declinación es un número que escribes de tu mapa o plan. La matemática de ruta, rumbo y esfuerzo es exacta para el modelo declarado (desplazamientos locales planos, esfuerzo tipo Naismith), pero el terreno real, el clima, los cierres y tu condición deciden el día. Lleva siempre mapa y brújula reales y revisa fuentes oficiales antes de ir.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
