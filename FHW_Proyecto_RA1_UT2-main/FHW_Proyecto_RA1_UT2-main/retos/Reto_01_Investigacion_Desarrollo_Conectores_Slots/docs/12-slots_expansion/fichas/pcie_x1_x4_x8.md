<PCIe x1/x4/x8>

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