# ENTREGA ÚNICA - Reto 01

> Exporta este archivo como **PDF único** con nombre:  
> `apellido1_apellido2_nombre_FHW01_Tarea`  *(sin ñ ni tildes)*

## Índice

- [Portada](#portada)
- [1. Introducción](#1-introduccion)
- [2. Conectores internos (energía)](#2-conectores-internos-energia)
- [3. Conectores de datos](#3-conectores-de-datos)
- [4. Slots de expansión](#4-slots-de-expansion)
- [5. Conectores externos](#5-conectores-externos)
- [6. Bibliografía](#6-bibliografia)

<a id="portada"></a>
## Portada
(Resumen e imagen)
**Módulo:** Fundamentos de Hardware (ASIR)  
**Alumno/a:** Mario Ruiz Martinez
**Curso:** 2025/26
![[Pasted image 20251108190808.png]]
<a id="1-introduccion"></a>
## 1. Introducción
(Pega aquí tu introducción final)
Piensa el PC como una **ciudad**:  
- **Conectores** = **carreteras y puentes** (energía y datos).  
- **Slots** = **parcelas** para ampliar (tarjetas).

Objetivo del reto: **identificar** y **explicar** conectores/slots **actuales** y, si procede, **legacy** aún en uso.

<a id="2-conectores-internos-energia"></a>
## 2. Conectores internos (energía)
(Pega aquí las **fichas** finales de esta sección; incluir una tabla resumen)
 <ESP y 8p (4+4)>

**Descripción breve:** <2–3 líneas> Conector de alimentación suplementaria para la CPU (procesador), proporcionando energía estable y dedicada.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave> 8 pines · +12V
**Uso principal:** <texto> Alimentación de la CPU en placas base modernas
**Compatibilidad actual:** Alta 

## Identificación física

- <forma/llaves(muescas o ranuras)/colores/símbolos/ubicación> - Bloque cuadrado de 8 pines con clip, situado normalmente en el borde superior izquierdo de la placa base, cerca del zócalo de la CPU. Puede ser un conector de una sola pieza de 8 pines o dos conectores de 4 pines unidos.

## Notas técnicas

- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- A menudo referido como "CPU 8p".
- Sustituyó a los conectores P4 de 4 pines y a menudo se puede dividir en 2x4 pines para compatibilidad con placas base antiguas que solo requieren 4 pines.
- Algunas placas base de alto rendimiento pueden requerir conectores EPS duales de 8 pines (16 pines en total) para un suministro de energía adicional.
## - El diseño de los pines es diferente al conector PCIe de 8 pines; no son intercambiables.
## Fotos 

FHW_Proyecto_RA1_UT2-main/FHW_Proyecto_RA1_UT2-main/retos/Reto_01_Investigacion_Desarrollo_Conectores_Slots/assets/img/10-conectores_internos/ESP 8p_02.md
## Fuentes 
https://www.geeknetic.es/Guia/2211/Conectores-de-Placa-Base-Todos-los-tipos-y-modelos.html#:~:text=Conector%20EPS%20(CPU).,dando%20solo%20192W%20de%20alimentaci%C3%B3n.
![[Pasted image 20251107121849.png]]

<SATA power>

**Descripción breve:** <2–3 líneas>Conector de alimentación de 15 pines utilizado para suministrar energía a dispositivos de almacenamiento Serial ATA (discos duros, SSDs, unidades ópticas).
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  15 pines · +3.3V, +5V, +12V
**Uso principal:** <texto>  Alimentación de dispositivos SATA internos.
**Compatibilidad actual:** Alta

## Identificación física

- <forma/llaves(muescas o ranuras)/colores/símbolos/ubicación> - Conector alargado y plano con 15 pines en una sola fila, más ancho que el conector de datos SATA (que es de 7 pines).
- Tiene una forma de "L" invertida para asegurar una inserción correcta y evitar la polaridad inversa.
- Suele tener cables de color naranja (+3.3V), rojo (+5V), amarillo (+12V) y negro (tierra) conectados a él.

## Notas técnicas

- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…> - Puede suministrar hasta 54 vatios de potencia de forma segura.
- Aunque el estándar incluye el raíl de +3.3V, muchas fuentes de alimentación antiguas o adaptadores Molex a SATA omiten este cable (el naranja) porque la mayoría de los dispositivos SATA no lo requieren.
- No es intercambiable con el conector de datos SATA, que es mucho más pequeño y transfiere información, no energía.
- Existen versiones menos comunes como el conector "Slimline" de 6 pines y el "Micro" de 9 pines para dispositivos de factor de forma más pequeño.

## Fotos
FHW_Proyecto_RA1_UT2-main\FHW_Proyecto_RA1_UT2-main\retos\Reto_01_Investigacion_Desarrollo_Conectores_Slots\assets\img\10-conectores_internos\SATA power.md
## Fuentes
https://pinoutguide.com/Power/sata-power_pinout.shtml
https://www.lifewire.com/sata-15-pin-power-connector-pinout-2624584

![[Pasted image 20251107142218.png]]

 <PCIe 6/8p>

**Descripción breve:** <2–3 líneas>Conectores de alimentación auxiliares para tarjetas gráficas (GPUs). El de 6 pines suministra hasta 75 W y el de 8 pines hasta 150 W, complementando la energía de la ranura PCIe de la placa base. Son esenciales para GPUs de gama media y alta.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>- **Voltaje:** 12 V.
- **Pines:** 6 pines (3 de +12V, 3 de tierra); 8 pines (3 de +12V, 5 de tierra).
- **Potencia:** 6 pines = 75 W; 8 pines = 150 W (especificación PCI-SIG).
- **Velocidad:** No aplica (alimentación DC).
**cUso principal:** <texto> Suministro de energía suplementaria a tarjetas gráficas de alto rendimiento que demandan más potencia de la que la ranura PCIe x16 de la placa base puede ofrecer (75 W).
**Compatibilidad actual:** Alta | Media | Baja
 Alta
## Identifiación física

- <forma/llaves(muescas o ranuras)/colores/símbolos/ubicación>- **Forma/Llaves (muescas o ranuras):** Conectores de plástico negro con muescas específicas para asegurar la correcta inserción y evitar errores.
- **Colores:** Generalmente negros, con cables amarillos (+12V) y negros (tierra).
- **Símbolos/Ubicación:** Se encuentran en el lateral o extremo superior de la GPU y se conectan a cables de la PSU. Los conectores de PSU suelen ser versátiles "6+2 pines".

## Notas técnicas

- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>- **Versiones:** El conector de 6 pines evolucionó al de 8 pines. El diseño 6+2 pines es común en PSUs, permitiendo compatibilidad con ambos zócalos.
- **Limitaciones:** No se debe usar un solo adaptador de 6 a 8 pines si la tarjeta requiere 150 W, ya que el cable de 6 pines se calentará.
- **Requisitos de cable:** Usar siempre los cables originales de la fuente de alimentación modular. Los cables de CPU (EPS12V) no son compatibles.
- **PD/Hz/GT/s:** La potencia es clave. El nuevo estándar 12V-2x6 (PCIe Gen 5) soporta hasta 600 W, pero los conectores 6/8 pines siguen siendo muy relevantes.

## Fotos
FHW_Proyecto_RA1_UT2-main/FHW_Proyecto_RA1_UT2-main/retos/Reto_01_Investigacion_Desarrollo_Conectores_Slots/assets/img/10-conectores_internos/PCIe 6-8p.md
## Fuentes
- https://www.corsair.com/es/es/explorer/diy-builder/power-supply-units/individual-8-pin-vs-pigtail-connectors-for-gpus/
[https://www.gigabyte.com.en2es.search.translate.goog/Support/Consumer/FAQ/2773](https://www.gigabyte.com/Support/Consumer/FAQ/2773)
  https://www.ultralibrarian.com.en2es.search.translate.goog/2024/06/27/pcie-power-pin-layout-best-practices-ulc/
  <12VHPWR 12V-2x6>

**Descripción breve:** <2–3 líneas>Conector de alimentación de alta densidad para GPUs de gama alta (PCIe 5.0). Suministra hasta 600 W mediante un solo cable. El 12V-2x6 es una revisión mejorada del 12VHPWR con pines de detección más seguros para garantizar una conexión completa y evitar sobrecalentamiento.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>- **Voltaje:** 12 V.
- **Pines:** 16 pines totales (12 alimentación, 4 señal).
- **Potencia:** 150 W, 300 W, 450 W o 600 W (configurable).
- **Velocidad:** No aplica (alimentación DC).
**Uso principal:** <texto> Alimentación de tarjetas gráficas (GPUs) de ultra alto rendimiento, como las series NVIDIA RTX 4000 y futuras generaciones.
**Compatibilidad actual:** Alta | Media | Baja
Alta 
## Identificación física

- <forma/llaves(muescas o ranuras)/colores/símbolos/ubicación>- **Forma/Llaves (muescas o ranuras):** Conector compacto de plástico negro con clip de retención.
- **Colores:** Generalmente negro, con cables amarillos (+12V) y negros (tierra).
- **Símbolos/Ubicación:** Se ubica en el lateral o extremo superior de las GPUs de gama alta. Los zócalos 12V-2x6 a veces llevan la marca "H++".

## Notas técnicas

- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>- **Versiones:** 12VHPWR (H+) es el original; 12V-2x6 (H++) es la revisión con pines de detección más cortos para mayor seguridad.
- **Limitaciones:** Evitar doblar el cable cerca del conector (radio mínimo de 35 mm) para prevenir fallos y fusiones.
- **Requisitos de cable:** Usar cables AWG16 gruesos, preferiblemente nativos de la PSU ATX 3.0/3.1.
- **PD/Hz/GT/s:** Estándar de corriente continua (DC).

## Fotos
FHW_Proyecto_RA1_UT2-main\FHW_Proyecto_RA1_UT2-main\retos\Reto_01_Investigacion_Desarrollo_Conectores_Slots\assets\img\10-conectores_internos\12VHPWR 12V-2x6.md
## Fuentes 
-  https://www.corsair.com/es/es/explorer/diy-builder/power-supply-units/evolving-standards-12vhpwr-and-12v-2x6/
-  [https://www.overclockers.co.uk/blog/12v-2x6-explained-is-12vhpwr-already-dead/](https://www.overclockers.co.uk/blog/12v-2x6-explained-is-12vhpwr-already-dead/)
https://www.silverstonetek.com/downloads/Manual/Important%20notice%20about%20the%2012VHPWR%20connector.pdf



<a id="3-conectores-de-datos"></a>

## 3. Conectores de datos
(Pega aquí las fichas finales de esta sección)
M.2 (NVMe-SATA)>

**Descripción breve:** <2–3 líneas>  Ranura de expansión para almacenamiento compacto de estado sólido (SSD) y otros módulos. Soporta dos protocolos principales: SATA (lento, compatible con AHCI) y NVMe (rápido, interfaz PCIe).
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - **Voltaje:** 3.3 V.
- **Interfaz NVMe:** Utiliza carriles PCIe x2 o x4 (hasta ~8 GB/s con PCIe 4.0 x4 o ~16 GB/s con PCIe 5.0 x4).
- **Interfaz SATA:** Utiliza la señal SATA tradicional (hasta 6 Gb/s).
- **Pines:** Varía según el tipo de llave (Key ID).
- **Velocidad:** Depende del protocolo y la generación PCIe de la placa base/SSD.
**Uso principal:** <texto>  Instalación de SSDs internos para sistemas operativos y almacenamiento de datos de alta velocidad en portátiles, PCs de escritorio y servidores.
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** Formato de tarjeta rectangular.
    - **Key B:** Soporta SATA, PCIe x2, USB 2.0/3.0, Audio (2 muescas).
    - **Key M:** Soporta PCIe x4, SATA (1 muesca).
    - **Key B+M:** Presente en muchos SSDs SATA o PCIe x2 para compatibilidad universal (2 muescas).
- **Colores:** Conector dorado en la placa base; PCB del SSD usualmente verde o negro.
- **Símbolos/Ubicación:** Se encuentra directamente en la placa base (motherboard), usualmente marcado cerca de la ranura. Vienen en diferentes longitudes (ej. 2280 es la más común: 22mm de ancho, 80mm de largo).
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** El estándar M.2 (anteriormente conocido como NGFF - Next Generation Form Factor) ha evolucionado con las generaciones de PCIe (Gen 3, 4, y 5).
- **Limitaciones:** La compatibilidad es crucial. Un zócalo Key M puede aceptar NVMe o SATA, pero un zócalo Key B+M solo funcionará en zócalos Key B o Key M que soporten el protocolo específico (NVMe/SATA) del SSD. No todos los zócalos M.2 soportan ambos protocolos simultáneamente.
- **Requisitos de cable:** No requiere cables; se conecta directamente a la placa base.
- **PD/Hz/GT/s:** La velocidad se mide en GT/s (Gigatransfers por segundo) o GB/s (Gigabytes por segundo), vinculada a la versión PCIe.
## Fotos
![<alt>](../../../assets/img/11-conectores_datos/<tu-imagen>.jpg "<title>")

## Fuentes
- <enlaces oficiales>
- - https://www.atpinc.com/blog/what-is-m.2-b-key-m-key-b-m-key-socket-3
-  https://www.kingston.com/es/blog/pc-performance/nvme-vs-sata-better-performance
-  https://www.crucial.com/articles/about-ssd/m2-with-pcie-or-sata
<a id="4-slots-de-expansion"></a>

## 4. Slots de expansión
(Pega aquí las fichas finales de esta sección)
## <PCIe x1/x4/x8>

**Descripción breve:** <2–3 líneas>  Interfaces de expansión en la placa base utilizadas para conectar diversos periféricos. La "x" indica el número de carriles de datos (lanes): x1, x4, x8 (y x16 para tarjetas gráficas), que determinan el ancho de banda disponible.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - Voltaje: 12 V y 3.3 V.
- Pines/Longitud
    - **x1:** 18 pines (25 mm de largo).
    - **x4:** 32 pines (39 mm de largo).
    - **x8:** 49 pines (56 mm de largo).
    
- Velocidad (Ancho de banda por carril): La velocidad depende de la generación (Gen):
    - **Gen 3.0:** ~985 MB/s por carril.
    - **Gen 4.0:** ~1.97 GB/s por carril.
    - **Gen 5.0:** ~3.94 GB/s por carril.
**Uso principal:** <texto>  - **x1:** Tarjetas de sonido, tarjetas de red Wi-Fi/Ethernet de baja velocidad, capturadoras de vídeo sencillas.
- **x4:** SSDs NVMe en tarjeta de expansión, algunas tarjetas de red de alta velocidad o tarjetas controladoras.
- **x8:** Tarjetas de red de 10 Gigabit, controladoras SAS/Fibre Channel, o GPUs en configuraciones multi-GPU (donde los 16 carriles se dividen)
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** Son ranuras abiertas en un extremo, permitiendo la instalación de tarjetas físicas más cortas en ranuras más largas (ej. una tarjeta x1 en una ranura x16). La longitud física es la principal diferencia visual.
- **Colores:** Generalmente de plástico negro, aunque algunas placas base de alta gama usan gris metálico o tienen refuerzos de metal.
- **Símbolos/Ubicación:** Se ubican en la placa base, orientadas perpendicularmente a la superficie de la placa. Cerca de la ranura, la placa base suele tener una etiqueta (ej. PCIE_X1) que indica su configuración.
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** Existen Gen 1.0 a Gen 6.0 (en desarrollo). Cada generación duplica el ancho de banda de la anterior.
- **Limitaciones:** Una tarjeta más larga no puede entrar físicamente en una ranura más corta (a menos que la ranura corta tenga el extremo abierto, lo cual es raro en x1/x4). Una tarjeta x4 insertada en un zócalo x1 funcionará a velocidad x1.
- **Requisitos de cable:** No se usan cables para estas ranuras; la conexión es directa a la placa base.
- **PD/Hz/GT/s:** Las velocidades se miden en GT/s (Gigatransfers por segundo). PCIe 3.0 = 8 GT/s, PCIe 4.0 = 16 GT/s, PCIe 5.0 = 32 GT/s.
## Fotos
![<alt>](../../../assets/img/12-slots_expansion/<tu-imagen>.jpg "<title>")
FHW_Proyecto_RA1_UT2-main\FHW_Proyecto_RA1_UT2-main\retos\Reto_01_Investigacion_Desarrollo_Conectores_Slots\assets\img\12-slots_expansion\pcie_1x_4x_x8.md
## Fuentes
- <enlaces oficiales>
-  https://www.hp.com/us-en/shop/tech-takes/what-are-pcie-slots-pc
-  [https://www.digitalcitizen.life/pci-express-pcie/](https://www.digitalcitizen.life/pci-express-pcie/)
-  [https://www.fibermall.com/es/blog/pci-e-8-things-need-to-know.htm](https://www.fibermall.com/es/blog/pci-e-8-things-need-to-know.htm)
<a id="5-conectores-externos"></a>

## 5. Conectores externos
(Pega aquí las fichas finales de esta sección)
 <USB-A 2.0/3.x>

**Descripción breve:** <2–3 líneas>  El conector USB tipo A es la interfaz física más común para conectar dispositivos periféricos (teclados, ratones, memorias USB, etc.) a un _host_ (PC, consola, cargador)
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>- **Voltaje:** 5 V (estándar), aunque puede llegar hasta 20 V o más con estándares Power Delivery (PD) compatibles.
- **Pines USB 2.0:** 4 pines (VCC, D-, D+, GND).
- **Pines USB 3.x:** 9 pines (los 4 de 2.0 más 5 pines SuperSpeed adicionales para TX/RX diferenciales).
- **Velocidad:**
    - **USB 2.0 (High Speed):** Hasta 480 Mbps (Megabits por segundo) teóricos.
    - **USB 3.x (SuperSpeed):**
        - USB 3.0 / 3.1 Gen 1 / 3.2 Gen 1: Hasta 5 Gbps (Gigabits por segundo).
        - USB 3.1 Gen 2 / 3.2 Gen 2: Hasta 10 Gbps.
        - USB 3.2 Gen 2x2: Hasta 20 Gbps (requiere conector USB-C).  
**Uso principal:** <texto>Conexión de casi cualquier periférico a computadoras de escritorio, portátiles, consolas y cargadores. Es la interfaz estándar de facto para la mayoría de los accesorios durante décadas.
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** Conector rectangular robusto y familiar. El conector es simétrico en el plano horizontal, pero solo se puede insertar en una orientación vertical específica (a menudo requiere girarlo varias veces para acertar).
- **Colores:**
    - **USB 2.0:** El interior del conector (la lengüeta de plástico) suele ser **negro** o, a veces, **blanco** o **gris**.
    - **USB 3.x:** El interior del conector suele ser **azul** (a veces rojo o amarillo para indicar carga rápida o funciones especiales), y los pines SuperSpeed son visibles en la parte superior.
- **Símbolos/Ubicación:** Las placas base y los dispositivos suelen marcar los puertos 3.x con un símbolo de "SS" (SuperSpeed) o un rayo junto al símbolo estándar de tridente USB. Se encuentran en el panel trasero (I/O Shield) y frontal de los PCs, y en los laterales de los portátiles.
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** El USB 3.x ha tenido cambios de nombre confusos. USB 3.0, 3.1 Gen 1 y 3.2 Gen 1 son lo mismo (5 Gbps). USB 3.1 Gen 2 y 3.2 Gen 2 son lo mismo (10 Gbps).
- **Limitaciones:** El diseño físico del USB-A está obsoleto por su orientación vertical única y su incapacidad para manejar la funcionalidad completa de USB 3.2 Gen 2x2 o USB4.
- **Requisitos de cable:** Los cables USB 3.x son ligeramente más gruesos debido a los pares de cables adicionales.
- **PD/Hz/GT/s:** La potencia de carga por defecto es baja (0.5A para USB 2.0, 0.9A para USB 3.x), pero muchos puertos modernos (especialmente los rojos/amarillos) pueden entregar mucha más corriente (BC 1.2, carga rápida).
## Fotos
![<alt>](../../../assets/img/20-conectores_externos/<tu-imagen>.jpg "<title>")
FHW_Proyecto_RA1_UT2-main/FHW_Proyecto_RA1_UT2-main/retos/Reto_01_Investigacion_Desarrollo_Conectores_Slots/assets/img/20-conectores_externos/USB-A.md
## Fuentes
- <enlaces oficiales>
-  [https://novaltti.com/los-colores-de-los-puertos-usb-significado-y-velocidades/](https://novaltti.com/los-colores-de-los-puertos-usb-significado-y-velocidades/)
- https://www.startech.com/es/faq/learn-about-usb-3-1-gen-2
- https://www.xataka.com/basics/usb-3-0-que-cuales-sus-diferencias-respecto-a-usb-2-0

# <USB-B>

**Descripción breve:** <2–3 líneas>  Conector con forma casi cuadrada que se encuentra en dispositivos periféricos de mayor tamaño, como impresoras, escáneres y algunos discos duros externos. Ha evolucionado de la versión 2.0 (más lenta) a la 3.0 (más rápida y con más pines).
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - **Voltaje:** 5 V (estándar).
- **Pines USB 2.0:** 4 pines.
- **Pines USB 3.0:** 9 pines (los 4 de 2.0 más 5 pines SuperSpeed adicionales).
- **Velocidad:**
    - **USB 2.0:** Hasta 480 Mbps.
    - **USB 3.0 (Gen 1):** Hasta 5 Gbps.
**Uso principal:** <texto>  Conexión de dispositivos periféricos de mayor tamaño que no se conectan y desconectan con frecuencia.
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):**
    - **USB-B 2.0:** Conector casi cuadrado con bordes superiores biselados.
    - **USB-B 3.0:** Más grande que el 2.0, con una sección adicional para los pines SuperSpeed, lo que le da una forma irregular y un tope en la parte superior.
- **Colores:** A diferencia del USB-A, el conector USB-B no tiene un color interno estandarizado para diferenciar 2.0 y 3.0, aunque el conector USB-A en el otro extremo del cable sí lo tiene (azul para 3.0).
- **Símbolos/Ubicación:** Se encuentra en el dispositivo periférico (impresora, escáner, etc.).
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** Los conectores USB-B 3.0 no son compatibles físicamente con los zócalos USB-B 2.0 debido a su tamaño. Sin embargo, los zócalos USB-B 3.0 son compatibles con los conectores USB-B 2.0.
- **Limitaciones:** La velocidad de transferencia de datos de un dispositivo USB 3.0 conectado a un puerto USB 2.0 estará limitada a la velocidad de este último.
- **Requisitos de cable:** Los cables USB-B 3.0 tienen un grosor mayor para acomodar los pines adicionales.
- **PD/Hz/GT/s:** USB 3.0 puede ofrecer hasta 900 mA de corriente, frente a los 500 mA del USB 2.0.
## Fotos
![<alt>](../../../assets/img/20-conectores_externos/<tu-imagen>.jpg "<title>")
FHW_Proyecto_RA1_UT2-main/FHW_Proyecto_RA1_UT2-main/retos/Reto_01_Investigacion_Desarrollo_Conectores_Slots/assets/img/20-conectores_externos/USB-B.md
## Fuentes
- <enlaces oficiales>
- https://www.cablewholesale.com/blog/index.php/2016/08/22/usb-2-0-vs-3-0-cables-what-to-know-before-you-buy/
- https://www.embedded.com/usb-3-0-vs-usb-2-0-a-quick-reference-summary-for-the-busy-engineer/
- [https://en.wikipedia.org/wiki/USB_hardware](https://en.wikipedia.org/wiki/USB_hardware)

# <HDMI 2.1>

**Descripción breve:** <2–3 líneas>  El estándar HDMI 2.1 es la versión más reciente que eleva significativamente el ancho de banda a 48 Gbps, lo que permite una mayor resolución (hasta 10K), tasas de refresco más altas (como 4K a 120Hz u 8K a 60Hz) y nuevas funciones para mejorar el audio y la experiencia de juego.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - **Voltaje:** 5 V para la línea de alimentación.
- **Pines:** 19 pines en el conector tipo A (estándar). El conector es físicamente idéntico al de versiones anteriores de HDMI, la diferencia está en la capacidad del cable y los puertos.
- **Velocidad:** Hasta 48 Gbps de ancho de banda total.
**Uso principal:** <texto>  Conexión de dispositivos de alta gama, como consolas de última generación (PS5, Xbox Series X), tarjetas gráficas modernas y reproductores multimedia 4K/8K a televisores, monitores y sistemas de cine en casa compatibles.
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** El conector HDMI tipo A (el más común) es rectangular con dos bordes biselados y una forma única, sin sistema de bloqueo. El conector es físicamente idéntico en todas las versiones de HDMI.
- **Colores:** No hay un código de color estandarizado en el conector para identificar la versión 2.1.
- **Símbolos/Ubicación:** Para identificar si un cable soporta HDMI 2.1, debe buscar el embalaje o el propio cable, que debe tener la etiqueta de "Ultra High Speed HDMI Cable" y un logo de certificación
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** La última revisión es HDMI 2.1b, pero no representa grandes cambios para la mayoría de los consumidores en comparación con 2.1a.
- **Limitaciones:** La compatibilidad con las funciones de HDMI 2.1 depende tanto del cable como de los puertos en los dispositivos conectados. No todos los dispositivos con puertos 2.1 admiten todas las funciones.
- **Características clave:**
    - **VRR (Variable Refresh Rate):** Reduce o elimina el _stuttering_ y el _tearing_ de la pantalla, ideal para _gaming_.
    - **ALLM (Auto Low Latency Mode):** Cambia automáticamente a un modo de baja latencia para juegos.
    - **eARC (Enhanced Audio Return Channel):** Permite la transmisión de formatos de audio avanzados y sin comprimir.
    - **HDR Dinámico:** Ajusta los valores de color y brillo escena por escena.
- **PD/Hz/GT/s:** Ancho de banda de 48 Gbps, soportando hasta 8K a 60 Hz y 4K a 120 Hz sin compresión.
## Fotos
![<alt>](../../../assets/img/20-conectores_externos/<tu-imagen>.jpg "<title>")

## Fuentes
- <enlaces oficiales>
-   [https://www.cablestogo.com/tech/hdmi-2-1](https://www.cablestogo.com/tech/hdmi-2-1)
-  [https://www.rtings.com/tv/learn/hdmi-2-1](https://www.rtings.com/tv/learn/hdmi-2-1)
- [https://www.anker.com/blogs/hubs-and-docks/how-to-tell-if-hdmi-cable-is-2-1](https://www.anker.com/blogs/hubs-and-docks/how-to-tell-if-hdmi-cable-is-2-1)+
<DisplayPort 1.4/2.x>

**Descripción breve:** <2–3 líneas>  El estándar DisplayPort, desarrollado por VESA (Video Electronics Standards Association), es una interfaz digital de audio y vídeo de alto rendimiento, utilizada principalmente para conectar computadoras a monitores.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - **Voltaje:** 3.3 V y 5 V (línea de alimentación).
- **Pines:** 20 pines en el conector estándar y 20 pines en el Mini DisplayPort.
- **Velocidad (Ancho de banda total):**
    - **DisplayPort 1.4:** Hasta 32.4 Gbps (25.92 Gbps efectivos).
    - **DisplayPort 2.x (2.0/2.1):** Hasta 80 Gbps (77.37 Gbps efectivos).
**Uso principal:** <texto>  Conexión de tarjetas gráficas de alta gama, consolas de última generación, ordenadores y docks a monitores con altas resoluciones y tasas de refresco. Es el estándar preferido en el mundo _gaming_ para PCs
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** Conector rectangular con un borde biselado y, a menudo, un sistema de bloqueo con clip que se libera presionando un botón. El Mini DisplayPort es más pequeño.
- **Colores:** No hay un código de color estandarizado en los conectores DisplayPort.
- **Símbolos/Ubicación:** Los puertos en dispositivos y monitores suelen estar marcados con un icono que parece una "D" con una "P" en su interior. A veces también se indica la versión.
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** La última revisión es DisplayPort 2.1. El estándar 2.0 fue actualizado a 2.1 para mejorar la interoperabilidad y el soporte a USB4.
- **Limitaciones:** La funcionalidad completa de las características de DisplayPort 2.x depende del cable y de que tanto la fuente como la pantalla lo soporten. La compatibilidad con versiones anteriores puede limitar la velocidad.
- **Características clave:**
    - **DSC (Display Stream Compression):** Permite resoluciones y tasas de refresco aún mayores (por ejemplo, 8K a 120Hz).
    - **MST (Multi-Stream Transport):** Permite conectar varios monitores en cadena (daisy-chain) desde un solo puerto.
    - **FreeSync/G-Sync:** Compatibilidad con tecnologías de sincronización adaptativa para evitar el desgarro de la pantalla.
- **PD/Hz/GT/s:** Las velocidades de DisplayPort 2.x permiten hasta 16K a 60Hz o 4K a 240Hz sin compresión.
## Fotos
![<alt>](../../../assets/img/20-conectores_externos/<tu-imagen>.jpg "<title>")
FHW_Proyecto_RA1_UT2-main/FHW_Proyecto_RA1_UT2-main/retos/Reto_01_Investigacion_Desarrollo_Conectores_Slots/assets/img/20-conectores_externos/DisplayPort 1.4-2.x.md
## Fuentes
- <enlaces oficiales>
- [https://www.cablematters.com/Blog/DisplayPort/what-is-displayport-1-4](https://www.cablematters.com/Blog/DisplayPort/what-is-displayport-1-4)
- [https://vesa.org/displayport-developer/why-displayport/](https://vesa.org/displayport-developer/why-displayport/)
- [https://silklandtech.com/blogs/news/displayport-1-4-vs-displayport2-1](https://silklandtech.com/blogs/news/displayport-1-4-vs-displayport2-1)

#<RJ-45 1G/2.5G/10G.>

**Descripción breve:** <2–3 líneas> El conector Registered Jack 45 (RJ-45) es el estándar físico para redes Ethernet cableadas (LAN). Se utiliza con cables de par trenzado (Cat5e, Cat6, Cat6a/7) para conectar computadoras, routers y switches. El mismo conector soporta múltiples velocidades, desde 1 Gigabit hasta 10 Gigabit por segundo.
**Pines/Carriles/Voltajes/Velocidad:** <datos clave>  - **Voltaje:** No aplica directamente a la señal de datos; la alimentación se gestiona mediante PoE (Power over Ethernet).
- **Pines:** 8 pines (configuración 8P8C).
- **Velocidad:**
    - **1G (1000BASE-T):** 1 Gigabit por segundo (1000 Mbps).
    - **2.5G (2.5GBASE-T):** 2.5 Gigabit por segundo (2500 Mbps).
    - **10G (10GBASE-T):** 10 Gigabit por segundo (10000 Mbps). 
## Uso principal: Conexión de dispositivos en redes de área local (LAN) para acceso a internet, transferencia de archivos y comunicación en red. Se usa en hogares, oficinas, centros de datos y entornos industriales.
**Compatibilidad actual:** Alta | Media | Baja
Alta
## Identificación física
- <forma/llaves/colores/símbolos/ubicación>
- **Forma/Llaves (muescas o ranuras):** Conector rectangular de plástico transparente con una pestaña de bloqueo. No hay diferencias físicas visibles en el conector RJ-45 estándar para diferentes velocidades; la velocidad la determinan los dispositivos y el cableado.
- **Colores:** El conector es transparente. Los cables internos siguen los códigos de color T568A o T568B (naranja, verde, azul, marrón, con sus respectivos pares blancos/rayados).
- **Símbolos/Ubicación:** Se encuentran en routers, módems, switches de red, placas base de PC, portátiles, consolas y dispositivos IoT. Algunos puertos de switch 2.5G o 10G pueden tener una etiqueta o un color de LED específico para indicar la velocidad actual de la conexión
## Notas técnicas
- <versiones, limitaciones, requisitos de cable, PD/Hz/GT/s…>
- **Versiones:** Los estándares Ethernet 2.5G y 5G (Multi-Gigabit Ethernet) se introdujeron más tarde para aprovechar el cableado Cat5e y Cat6 existente sin necesidad de recablear a Cat6a/7, que es necesario para distancias completas de 10G.
- **Limitaciones:**
    - **1G** funciona bien en cables Cat5e hasta 100m.
    - **2.5G** funciona bien en cables Cat5e hasta 100m.
    - **10G** requiere cableado Cat6 para distancias cortas (hasta 55m) y Cat6a o superior para distancias completas (hasta 100m).
- **Requisitos de cable:** La velocidad máxima depende directamente de la categoría del cable (Cat5e, Cat6, Cat6a, etc.).
- **PD/Hz/GT/s:** Velocidades de 1, 2.5 o 10 Gigabits por segundo (Gbps).
## Fotos
![<alt>](../../../assets/img/20-conectores_externos/<tu-imagen>.jpg "<title>")

<a id="6-bibliografia"></a>

## 6. Bibliografía
(Pega aquí la bibliografía consolidada)

https://www.formfactors.org/
 https://www.geeknetic.es/Guia/2211/Conectores-de-Placa-Base-Todos-los-tipos-y-modelos.html#:~:text=Conector%20EPS%20(CPU).,dando%20solo%20192W%20de%20alimentaci%C3%B3n.
 https://pinoutguide.com/Power/sata-power_pinout.shtml
https://www.lifewire.com/sata-15-pin-power-connector-pinout-2624584
 https://www.corsair.com/es/es/explorer/diy-builder/power-supply-units/individual-8-pin-vs-pigtail-connectors-for-gpus/
[https://www.gigabyte.com.en2es.search.translate.goog/Support/Consumer/FAQ/2773](https://www.gigabyte.com/Support/Consumer/FAQ/2773)
  https://www.ultralibrarian.com.en2es.search.translate.goog/2024/06/27/pcie-power-pin-layout-best-practices-ulc/
   https://www.atpinc.com/blog/what-is-m.2-b-key-m-key-b-m-key-socket-3
-  https://www.kingston.com/es/blog/pc-performance/nvme-vs-sata-better-performance
-  https://www.crucial.com/articles/about-ssd/m2-with-pcie-or-sata
-  https://www.hp.com/us-en/shop/tech-takes/what-are-pcie-slots-pc
-  [https://www.digitalcitizen.life/pci-express-pcie/](https://www.digitalcitizen.life/pci-express-pcie/)
-  [https://www.fibermall.com/es/blog/pci-e-8-things-need-to-know.htm](https://www.fibermall.com/es/blog/pci-e-8-things-need-to-know.htm)
-  [https://novaltti.com/los-colores-de-los-puertos-usb-significado-y-velocidades/](https://novaltti.com/los-colores-de-los-puertos-usb-significado-y-velocidades/)
- https://www.startech.com/es/faq/learn-about-usb-3-1-gen-2
- https://www.xataka.com/basics/usb-3-0-que-cuales-sus-diferencias-respecto-a-usb-2-0

https://www.cablewholesale.com/blog/index.php/2016/08/22/usb-2-0-vs-3-0-cables-what-to-know-before-you-buy/
- https://www.embedded.com/usb-3-0-vs-usb-2-0-a-quick-reference-summary-for-the-busy-engineer/
- [https://en.wikipedia.org/wiki/USB_hardware](https://en.wikipedia.org/wiki/USB_hardware)
 [https://www.cablestogo.com/tech/hdmi-2-1](https://www.cablestogo.com/tech/hdmi-2-1)
-  [https://www.rtings.com/tv/learn/hdmi-2-1](https://www.rtings.com/tv/learn/hdmi-2-1)
- [https://www.anker.com/blogs/hubs-and-docks/how-to-tell-if-hdmi-cable-is-2-1](https://www.anker.com/blogs/hubs-and-docks/how-to-tell-if-hdmi-cable-is-2-1)
- [https://www.cablematters.com/Blog/DisplayPort/what-is-displayport-1-4](https://www.cablematters.com/Blog/DisplayPort/what-is-displayport-1-4)
- [https://vesa.org/displayport-developer/why-displayport/](https://vesa.org/displayport-developer/why-displayport/)
- [https://silklandtech.com/blogs/news/displayport-1-4-vs-displayport2-1](https://silklandtech.com/blogs/news/displayport-1-4-vs-displayport2-1)
- - [https://resource.fs.com/mall/doc/20230703171048mayfbu.pdf](https://resource.fs.com/mall/doc/20230703171048mayfbu.pdf)
-  [https://www.qsfptek.com/qt-news/ultimate-introduction-to-rj45-interface.html](https://www.qsfptek.com/qt-news/ultimate-introduction-to-rj45-interface.html)
-  https://www.flukenetworks.com/knowledge-base/application-or-standards-articles-copper/differences-between-wiring-codes-t568a-vs