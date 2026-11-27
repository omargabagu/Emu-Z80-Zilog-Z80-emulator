# EmuZ80

Emulador del Zilog Z80 escrito en C. Desde la consola puedes ejecutar un programa instrucción por instrucción y ver cómo cambian los registros, las banderas y la memoria.

## Compilar

Desde la raíz del repositorio, con GCC instalado:

```powershell
gcc -std=c99 Z80.c -o Z80.exe
.\Z80.exe
```

En Linux:

```sh
gcc -std=c99 Z80.c -o Z80
./Z80
```

## Probar con Fibonacci

1. Elige **1) Cargar programa**, escribe `FIBO.hex` y usa `0` como dirección de carga.
2. Elige **2) Correr programa** y pulsa **Enter** para avanzar una instrucción.
3. Después de cada paso puedes consultar el contador de programa (`PC`), la última instrucción y los registros. El programa escribe la sucesión en memoria a partir de `0x0090` y termina con `HALT`. Pulsa **x** si quieres volver antes al menú.

El cargador copia los bytes de datos del archivo HEX a partir de la dirección indicada. Para los ejemplos del repositorio, usa la dirección `0` para que coincida con el `PC` inicial.

En **3) Editar memoria**, usa `a` y `d` para mover el cursor, `w` para saltar a una dirección, `s` para modificar un byte y `x` para salir.

## Instrucciones del procesador

Esta versión añade 40 opcodes sin prefijo. Las cuatro operaciones con operandos admiten `B`, `C`, `D`, `E`, `H`, `L`, `(HL)`, `A` y un byte inmediato.

| Instrucción | Opcodes | Estados T |
| --- | --- | --- |
| `ADC A,operando` | `88`–`8F`, `CE` | 4 con registro, 7 con memoria o inmediato |
| `SBC A,operando` | `98`–`9F`, `DE` | 4 con registro, 7 con memoria o inmediato |
| `AND operando` | `A0`–`A7`, `E6` | 4 con registro, 7 con memoria o inmediato |
| `XOR operando` | `A8`–`AF`, `EE` | 4 con registro, 7 con memoria o inmediato |
| `RLCA`, `RRCA`, `RLA`, `RRA` | `07`, `0F`, `17`, `1F` | 4 |

La cobertura del Z80 sigue siendo parcial. Quedan pendientes las interrupciones, la E/S y otras instrucciones. El menú avanza por instrucción y los estados T de la tabla son los que devuelve el decodificador.

## Referencias

- [Manual de uso de EmuZ80](https://docs.google.com/document/d/14_mNV07MLMQKWAN7Nvndz8rO4_aEsMrJc-zqRen7XVg/edit)
- [Manual del Z80 de Zilog](https://ftpmirror.your.org/pub/misc/bitsavers/components/zilog/z80/UM008003-1202_Z80_CPU_Users_Manual_2002.pdf)
- [Licencia del repositorio](LICENSE)
