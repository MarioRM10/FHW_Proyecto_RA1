# <M.2 (NVMe-SATA)>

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