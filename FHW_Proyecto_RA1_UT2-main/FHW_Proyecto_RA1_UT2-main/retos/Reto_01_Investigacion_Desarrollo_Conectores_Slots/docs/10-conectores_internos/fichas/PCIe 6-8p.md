# <PCIe 6/8p>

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