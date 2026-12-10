# Auditoría de mi equipo – Rubén Argudo

**Asignatura:** Sistemas Informáticos · 1º DAM

---

## Fase 1 · El origen de la máquina

El equipo que audito es un **HP EliteBook 840 G7**, un portátil profesional de 14".
Lo tengo desde 2024 y no recuerdo el precio exacto que se pagó ya que me lo pagaron mis padres para los estudios.
Lo uso principalmente para estudiar en clase, así que lo que más me importaba era la movilidad y la batería para poder llevarlo a clase.

---

## Fase 2 · La autopsia del hardware

### CPU

```
Name                      : Intel(R) Core(TM) i5-10210U CPU @ 1.60GHz
NumberOfCores             : 4
NumberOfLogicalProcessors : 8
MaxClockSpeed             : 2112
```

Explicación:

- **Modelo:** Intel Core i5-10210U.
- **Generación:** 10ª generación de Intel (arquitectura _Comet Lake_). Lo indica el "10" del modelo. La **U** significa que es un procesador de bajo consumo, pensado para portátiles finos.
- **Núcleos e hilos:** 4 núcleos físicos (`NumberOfCores`) y 8 hilos (`NumberOfLogicalProcessors`), gracias al Hyper-Threading, que permite que cada núcleo trabaje con 2 hilos a la vez.
- **Velocidad:**
  - **Frecuencia base:** 1,60 GHz, la que aparece en el nombre.
  - **Turbo máximo:** hasta 4,20 GHz, según la ficha de Intel.
  - **Por qué Windows da 2112 MHz:** `MaxClockSpeed` marca unos 2,1 GHz porque este procesador tiene un modo de consumo configurable (_TDP-up_) con base de 2,10 GHz, que es el que usa HP en este portátil.

### RAM

```
DeviceLocator          Capacity Speed SMBIOSMemoryType
-------------          -------- ----- ----------------
Bottom-Slot 1(left)  8589934592  2667               26
Bottom-Slot 2(right) 8589934592  2667               26
```

```
MemoryDevices : 2
```

Explicación:

- **Capacidad:** cada módulo tiene `8589934592` bytes.
  - En GiB: 8.589.934.592 / 1.073.741.824 = **8 GiB**.
  - En GB: 8.589.934.592 / 1.000.000.000 = **8,59 GB**.
  - Con dos módulos, el total es **16 GiB** de RAM.
- **Tipo:** `SMBIOSMemoryType = 26`, que corresponde a **DDR4**.
- **Velocidad:** `2667` MT/s, es decir, DDR4-2666, la velocidad máxima que admite este portátil.
- **Zócalos:** `MemoryDevices : 2` indica que la placa tiene **2 zócalos en total**, y los dos están **ocupados** (las dos filas del primer comando: `Bottom-Slot 1` y `Bottom-Slot 2`).
- **Formato:** al ser un portátil, los módulos son **SO-DIMM**. No van soldados, se pueden cambiar.
- **Doble canal:** tener dos módulos iguales (2 × 8 GiB) hace que la RAM funcione en _dual channel_, lo que mejora el rendimiento frente a un solo módulo de 16 GiB.

### Almacenamiento

```
FriendlyName         MediaType BusType         Size
------------         --------- -------         ----
KXG6AZNV512G TOSHIBA SSD       NVMe    512110190592
```

```
Number FriendlyName         PartitionStyle         Size
------ ------------         --------------         ----
     0 KXG6AZNV512G TOSHIBA GPT            512110190592
```

```
DiskNumber PartitionNumber DriveLetter Type             Size
---------- --------------- ----------- ----             ----
         0               1            System      131035136
         0               2            Reserved     16777216
         0               3           C Basic    510683103744
         0               4            Recovery   1276128256
```

Explicación:

- **Disco:** un único **SSD NVMe** (`MediaType = SSD`, `BusType = NVMe`), modelo **KXG6AZNV512G**: un Toshiba/KIOXIA XG6, conectado por **M.2 PCIe**.
- **Capacidad:** `512110190592` bytes.
  - En GB: 512.110.190.592 / 1.000.000.000 = **512,11 GB** (lo que anuncia el fabricante).
  - En GiB: 512.110.190.592 / 1.073.741.824 = **476,94 GiB** (lo que muestra Windows).
- **Esquema de particiones:** **GPT**, el moderno, propio de equipos con UEFI.
- **Particiones:**

| Nº  | Tipo       | Tamaño     | Para qué sirve                                       |
| --- | ---------- | ---------- | ---------------------------------------------------- |
| 1   | System     | 125 MiB    | Partición EFI: contiene el arranque del sistema      |
| 2   | Reserved   | 16 MiB     | Reservada de Microsoft (MSR), uso interno de Windows |
| 3   | Basic (C:) | 475,61 GiB | Unidad C:, donde están Windows, programas y archivos |
| 4   | Recovery   | 1,19 GiB   | Entorno de recuperación de Windows                   |

### GPU

```
Name          : Intel(R) UHD Graphics
DriverVersion : 31.0.101.2135
```

No uso `nvidia-smi` porque este equipo no tiene gráfica NVIDIA; para ver la memoria de vídeo uso `dxdiag`.

```
Card name: Intel(R) UHD Graphics
Dedicated Memory: 128 MB
Shared Memory: 8078 MB
```

Explicación:

- **Modelo:** Intel UHD Graphics, la gráfica **integrada** dentro del propio procesador i5-10210U. No hay gráfica dedicada.
- **Driver:** versión `31.0.101.2135`, el controlador de Intel.
- **Memoria de vídeo:**
  - **Dedicated Memory: 128 MB.** Al ser integrada, no tiene VRAM propia. Estos 128 MB son una pequeña parte de la RAM del sistema que se reserva para la gráfica desde el arranque.
  - **Shared Memory: 8078 MB.** Es la RAM que la gráfica puede **tomar prestada** cuando la necesita. Equivale a la mitad de los 16 GiB de RAM, que es el límite que pone Windows.
- **Consecuencia:** la gráfica y el resto de programas compiten por la misma RAM. Si la gráfica usa mucha memoria, queda menos para el IDE, el navegador o una base de datos.
- **Uso:** es suficiente para programar, ofimática y vídeo, pero no para juegos exigentes ni tareas gráficas pesadas.
- **Ampliable:** **no**. Va dentro del procesador, que en este portátil está soldado a la placa base.

### Virtualización

```
True
```

Explicación:

- El comando devuelve `True`, así que la **virtualización por hardware está activada** en la BIOS/UEFI.
- Como el procesador es Intel, la tecnología se llama **Intel VT-x**. En los procesadores AMD sería AMD-V.
- Es necesaria para la asignatura: permite usar **máquinas virtuales** (VirtualBox, VMware, Hyper-V) y **contenedores** (Docker) de forma eficiente.

### Resumen del hardware

| Componente         | Modelo                            | Datos clave                                                                    |
| ------------------ | --------------------------------- | ------------------------------------------------------------------------------ |
| **CPU**            | Intel Core i5-10210U              | 10ª gen (Comet Lake), 4 núcleos / 8 hilos, 1,60 GHz base, hasta 4,20 GHz turbo |
| **RAM**            | 2 × 8 GiB SO-DIMM                 | 16 GiB **DDR4-2666**, 2 de 2 zócalos ocupados, dual channel                    |
| **Almacenamiento** | Toshiba/KIOXIA XG6 (KXG6AZNV512G) | **SSD NVMe M.2**, 512 GB (476,94 GiB), GPT, 4 particiones                      |
| **GPU**            | Intel UHD Graphics                | **Integrada**, sin VRAM propia (128 MB reservados + hasta 8078 MB compartidos) |
| **Virtualización** | Intel VT-x                        | **Activada**                                                                   |

---

## Fase 3 · Prueba de rendimiento

### Prueba de estrés

He abierto a la vez **VS Code**, el **navegador con varias pestañas** y otros programas que uso en clase, y he vigilado el Administrador de tareas (pestaña Rendimiento).

![Uso de CPU](capturas/cpu.png)
![Uso de RAM](capturas/ram.png)
![Uso de disco](capturas/disco.png)

| Componente | Resultado observado                                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **CPU**    | Uso normal entre 4 % y 15 %, con un **pico del 100 %** durante unos segundos al abrir programas. Llega a 2,84 GHz gracias al turbo |
| **RAM**    | 5,8 – 6,3 GB de 15,8 GB (**37-40 %**). 9,9 GB disponibles                                                                          |
| **Disco**  | 0-3 % de actividad y **0 ms** de tiempo de respuesta                                                                               |

**¿Qué colapsa primero?** Con mi uso habitual **no colapsa ningún componente**. Lo único que llega al 100 % es la **CPU**, y solo en picos cortos al abrir programas. Es lo esperable en un procesador de bajo consumo (serie U) con 4 núcleos. La RAM va sobrada (menos de la mitad en uso) y el disco no es un problema gracias a que es NVMe.

### Benchmark: CrystalDiskMark

![CrystalDiskMark](capturas/crystaldiskmark.png)

| Prueba                  | Lectura (MB/s) | Escritura (MB/s) |
| ----------------------- | -------------- | ---------------- |
| SEQ1M Q8T1 (secuencial) | **3297,39**    | **2901,63**      |
| SEQ1M Q1T1              | 1547,92        | 1509,54          |
| RND4K Q32T1 (aleatorio) | 552,84         | 407,06           |
| RND4K Q1T1              | 55,57          | 161,53           |

**Interpretación:**

- **Secuencial:** casi **3300 MB/s de lectura**, muy cerca del máximo de una conexión PCIe 3.0 x4 (unos 3500 MB/s). Es unas **6 veces más rápido que un SSD SATA** (unos 550 MB/s) y muchísimo más que un disco duro HDD.
- **Aleatorio (RND4K):** son los archivos pequeños, lo que más se nota en el día a día: arrancar Windows, abrir programas o compilar. Los resultados son buenos para un SSD de este tipo.
- **Conclusión:** el disco es el **punto fuerte** del equipo. Por eso todo abre rápido aunque la CPU no sea muy potente.

### ¿Rinde como esperaba? ¿Fue una compra acertada?

Mi prioridad era la **movilidad y la batería**, y el equipo cumple: es un portátil ligero de 14" con un procesador de bajo consumo (i5-10210U, serie U) pensado para durar muchas horas sin enchufe.

En rendimiento **rinde como esperaba, o incluso mejor**: para el trabajo del ciclo (IDE, navegador, base de datos) no se satura nada. Los 16 GiB de RAM dan margen de sobra y el SSD NVMe hace que todo vaya fluido. El único límite es la **CPU**, que llega al 100 % en picos porque está recortada en consumo para ahorrar batería y no calentarse.

**Conclusión:** fue una **compra acertada** para lo que buscaba. Sacrifica potencia bruta a cambio de movilidad y autonomía, y para programar es suficiente. Donde más se notará el límite será al usar varias máquinas virtuales o Docker a la vez, que exigen más CPU y RAM.

---

## Plan de mejora

### ¿Qué se puede ampliar y qué va soldado?

| Componente         | ¿Ampliable? | Detalle                                                                                                                             |
| ------------------ | ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **CPU**            | ❌ No       | Va **soldada** a la placa base (formato BGA, típico de los procesadores de portátil serie U)                                        |
| **GPU**            | ❌ No       | Es **integrada** dentro de la CPU, así que tampoco se puede cambiar                                                                 |
| **RAM**            | ✅ Sí       | 2 zócalos **SO-DIMM** DDR4 **no soldados**. Están los dos ocupados (2 × 8 GiB), pero se pueden sustituir. HP admite hasta **64 GB** |
| **Almacenamiento** | ✅ Sí       | SSD **M.2 2280 NVMe** (PCIe 3.0) que se puede cambiar por otro de más capacidad                                                     |

### Qué cambiaría y por qué

En la prueba de rendimiento **nada colapsa** con mi uso actual, así que ahora mismo no es urgente cambiar nada. Aun así, pensando en lo que viene en el ciclo (máquinas virtuales, Docker, bases de datos), haría esto por orden de prioridad:

1. **RAM: de 16 GiB a 32 GiB (2 × 16 GiB DDR4-2666 SO-DIMM).**
   - Es la mejora más útil. Ahora uso un 37-40 % con mi uso normal, pero una sola máquina virtual puede pedir 4-8 GiB, y la gráfica integrada también toma RAM prestada.
   - Hay que comprar **dos módulos iguales** para mantener el _dual channel_, ya que los dos zócalos están ocupados y hay que quitar los actuales.
   - Coste aproximado: entre 50 y 80 €.

2. **SSD: de 512 GB a 1 TB NVMe.**
   - Mi disco ya va muy rápido (3300 MB/s en CrystalDiskMark), así que no lo cambiaría por velocidad, sino por **espacio**: las máquinas virtuales ocupan decenas de GB cada una.
   - Como el portátil es PCIe 3.0, con un SSD NVMe PCIe 3.0 o 4.0 (funcionaría a velocidad 3.0) es suficiente.

3. **CPU y GPU: no se pueden mejorar.** Si en el futuro la CPU se queda corta (por ejemplo, al compilar proyectos grandes o tener varias máquinas virtuales a la vez), la única solución sería **cambiar de equipo**.

### Qué exigiría en mi próxima compra

- **CPU** más moderna y con más núcleos (por ejemplo, 8 núcleos o más), pero que siga siendo eficiente para no perder batería.
- **32 GB de RAM** como mínimo y que **no vaya soldada**, para poder ampliarla.
- **SSD NVMe de 1 TB** o un hueco M.2 libre para añadir otro disco.
- **Movilidad y batería**: seguir con un portátil ligero y con buena autonomía, porque sigue siendo mi prioridad para llevarlo a clase.
