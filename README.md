# Simple Python

Small scripts from when I was learning Python, coming from C++ and Java. Each file is one idea, so you can open any of them and run it on its own. Comments and messages are in Romanian.

## Basics

| File | What it does |
|---|---|
| `AfisarePrint.py` | All the ways to print: f-strings, decimals, alignment |
| `FunctiiPython.py` | String functions, compared with their C++ versions |
| `ListComprehension.py` | List comprehensions next to the equivalent loops |
| `DictionarExemplu.py` | Dictionaries: reading, adding and deleting keys |
| `TryAndExept.py` | Checking the input with `try` / `except` |
| `Calculator.py` | Four-operation calculator |
| `Conversii.py` | Unit conversions with a menu: cm/inch, °C/°F, km/mile |
| `ListaCumparaturi.py` | Shopping list in the console |
| `RandomNumber.py` | Guess the number |

## Plots and animations (Matplotlib)

| File | What it does |
|---|---|
| `GraficSimplu.py` | Line, scatter and bar charts |
| `SinusAnimat.py` | Sine and cosine waves moving in opposite directions |
| `MingeCade.py` | A ball that falls and bounces, losing speed at each hit |
| `MotorPID.py` | Motor speed controlled by a PID, with sliders |

`MotorPID.py` later grew into its own project: [PID_Simulator](https://github.com/DarkWounds/PID_Simulator).

## Robot classes

`MotorClass.py` models a motor the way the FTC SDK does. `Python_Robot/` is a started, unfinished attempt to rewrite parts of our FTC robot code in Python.

## Run

```bash
pip install matplotlib numpy
python MingeCade.py
```
