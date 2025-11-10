# Reto 02 — Análisis de Chasis (UT2 · RA1)

> **Instrucciones:** Copia aquí el contenido final de cada sección (puedes mantener los enlaces relativos a imágenes).

COPIAR: Portada, índice y introducción
**Alumno/a:** Ruiz Martínez, Mario   
**Grupo:**  1ºASIR
**Fecha:**  9/11/2025
**Repositorio:** (URL opcional)
![[Pasted image 20251109172233.png]]
1. [Portada](00-portada.md)
2. [Introducción](02-introduccion.md)
3. [Tabla de materiales](10-tabla_materiales/tu_tabla_materiales.md)
4. [Formatos y diagrama](20-formatos_y_diagrama/tu_diagrama_y_analisis.md)
5. [Caso práctico](30-caso_practico/tu_resolucion_caso.md)
6. [Reflexión personal](40-reflexion_personal/tu_reflexion.md)
7. [Entrega y checklist](99-entrega_y_checklist.md)
En este documento analizamos **materiales** (acero SECC, aluminio, plástico, vidrio templado y compuestos) y **formatos** de chasis (p. ej., Torre Completa vs Mini Torre), para entender cómo afectan a **capacidad de componentes**, **refrigeración** y **experiencia de usuario**. Finalmente, resolvemos un **caso práctico** de recomendación.


## 1) Tabla comparativa de materiales
(pegado desde `10-tabla_materiales/tu_tabla_materiales.md`)

| Material         | Ventajas (3–4)                                                                                                                                                                                                               | Desventajas (2–3)                                                                                                                                                                         | Aplicaciones comunes (ejemplos)                                                                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Acero SECC       | <br>- Resistencia a la corrosión (por galvanizado)  <br>- Buena formabilidad/conformabilidad  <br>- Superficie uniforme apta para recubrimientos (pintura)  <br>- Buena relación resistencia-costo\|                         | - Menor resistencia a la corrosión que el galvanizado en caliente en ambientes muy agresivos  <br>- Puede desarrollar bordes blancos o rayarse fácilmente si no se maneja con cuidado     | - Carcasas de electrodomésticos (lavadoras, neveras)  <br>- Componentes automotrices no estructurales  <br>- Paneles de equipos electrónicos                                         |
| Aluminio         | - Altamente ligero, excelente relación resistencia-peso  <br>- Gran resistencia a la corrosión y oxidación  <br>- 100% reciclable y conductor de calor/electricidad  <br>- No es magnético                                   | - Menor resistencia a la tracción que el acero  <br>- Menor punto de fusión comparado con el acero  <br>- Costes de producción o fabricación específicos pueden ser altos                 | - Aeronáutica y transporte (aviones, coches, bicicletas)  <br>- Envases y latas  <br>- Ventanas y perfiles de construcción                                                           |
| Plástico         | - Muy ligero y versátil  <br>- Resistente a la rotura y a muchos químicos  <br>- Aislante eléctrico y térmico  <br>- Fácilmente moldeable y de bajo coste de producción                                                      | - Larga persistencia en el medio ambiente (contaminación)  <br>- Menor resistencia a altas temperaturas que metales/vidrio  <br>- Posible lixiviación de químicos en ciertas aplicaciones | - Envases de alimentos y bebidas  <br>- Componentes electrónicos  <br>- Tuberías y juguetes                                                                                          |
| Vidrio templado  | - Mayor resistencia al impacto y rotura que el vidrio normal  <br>- En caso de rotura, se fragmenta en trozos pequeños y menos peligrosos  <br>- Alta transparencia y estética superior  <br>- Resistencia química y térmica | - Coste más elevado que el vidrio recocido  <br>- Difícil de cortar o modificar después de templar  <br>- Poca flexibilidad                                                               | - Puertas de ducha y mamparas  <br>- Ventanas laterales de automóviles  <br>- Mesas y estanterías de vidrio                                                                          |
| Materiales comp. | - Muy alta relación resistencia-peso  <br>- Gran flexibilidad de diseño y personalización de propiedades  <br>- Resistencia a la fatiga y a la corrosión superior a muchos metales                                           | - Coste de producción y reparación muy elevado  <br>- Procesos de fabricación complejos  <br>- Dificultad para reciclar eficientemente                                                    | - Industria aeroespacial (aviones, satélites)  <br>- Equipamiento deportivo de alto rendimiento (palos de golf, raquetas)  <br>- Cascos de barcos y componentes automotrices de lujo |

## 2) Formatos: diagrama y análisis
(pegado desde `20-formatos_y_diagrama/tu_diagrama_y_analisis.md` con la(s) imagen(es))
**Formatos elegidos:**   Slim Tower / SFF (Small Form Factor) vs Chasis Rack-Mount

## Impacto del tamaño
- **Capacidad de componentes:**  
- <u>**Slim Tower / SFF:**</u> Espacio muy limitado. A menudo requiere componentes de bajo perfil (LP) como tarjetas gráficas _slim_ y fuentes de alimentación SFX o TFX. Solo 1 o 2 ranuras de expansión.
- <u>**Rack-Mount:**</u> Capacidad alta pero especializada. Diseñados para placas base de servidor E-ATX o SSI-EEB, muchas unidades de disco duro (hot-swap) pero limitados en altura de disipador de CPU (depende de las U).
- **Refrigeración:**  
-  <u>**Slim Tower / SFF:**</u> Desafiante. Requiere una gestión térmica cuidadosa debido al poco volumen interno. El flujo de aire es muy ajustado y los componentes se calientan más rápido.
- <u>**Rack-Mount:**</u> Excelente, pero ruidosa. Utiliza ventiladores pequeños y de alta velocidad que mueven mucho aire de delante hacia atrás. Generan mucho ruido, no aptos para entornos domésticos.
- **Uso típico:**  
- <u>**Slim Tower / SFF:**</u> Entornos de oficina, puntos de venta (POS), HTPCs discretos y PCs empresariales donde el espacio es limitado y el rendimiento no es prioritario.
- <u>**Rack-Mount:**</u> Centros de datos, salas de servidores y estudios profesionales donde se optimiza el espacio vertical y se requiere gestión centralizada.

![[Pasted image 20251109175929.png]]
![[Pasted image 20251109175839.png]]


## 3) Caso práctico
(pegado desde `30-caso_practico/tu_resolucion_caso.md`)
## 1) Formato recomendado
**Elección:**  **Torre Completa (Full Tower) / E-ATX**
**Justificación:**  -
**Espacio para GPUs:** Un chasis de torre completa proporciona el espacio necesario para albergar varias tarjetas gráficas de gran tamaño, como las utilizadas para simulaciones o diseño. Asegura que haya suficiente distancia entre ellas para una ventilación óptima.
- **Capacidad de almacenamiento:** Estos gabinetes ofrecen múltiples bahías dedicadas para unidades de 3.5" (HDD) y 2.5" (SSD), a menudo con bandejas extraíbles y soporte para hasta 10 unidades o más, lo que satisface la necesidad de máximo almacenamiento.
- **Flujo de aire y radiadores:** El tamaño generoso permite una gestión del flujo de aire superior, con soporte para múltiples ventiladores grandes (120mm, 140mm o incluso 200mm) y espacio para radiadores de refrigeración líquida de hasta 360mm o más, ideal para componentes de alto rendimiento que generan mucho calor.
- **Gestión de cables:** El mayor espacio detrás de la placa base facilita una gestión de cables impecable, lo que mejora la estética y el flujo de aire interno.

## 2) Material recomendado
**Elección:**  **Acero (SPCC) con paneles de malla y vidrio templado**
**Justificación:**  
- **Rigidez/peso/coste/estética:** El acero SPCC (Steel Plate Cold Commercial) ofrece la mejor combinación de robustez, coste asequible y durabilidad. Aunque más pesado que el aluminio, su solidez previene vibraciones en un sistema con múltiples componentes. La adición de paneles de vidrio templado en uno o ambos lados proporciona una estética moderna y permite mostrar los componentes.
- **Disipación y vibraciones:** Los paneles frontales, superiores y laterales de malla metálica maximizan el flujo de aire, lo que es crucial para la buena refrigeración. El acero también es muy efectivo para amortiguar vibraciones, algo importante para la longevidad de los discos duros mecánicos (HDD) en un sistema con múltiples unidades.

## 4) Reflexión personal
(pegado desde `40-reflexion_personal/tu_reflexion.md`)
Elegir el chasis adecuado es, en el fondo, como elegir la casa donde va a vivir tu equipo. No es solo cuestión de que sea bonito; es asegurarte de que tus valiosos componentes estén cómodos, frescos y seguros. Cuando tienes un proyecto serio entre manos —con varias tarjetas gráficas potentes y muchos discos duros— las soluciones compactas se quedan cortas.

Optar por una **Torre Completa (Full Tower)** es, francamente, la decisión más sensata. Te quitas de problemas de espacio. Es ese tipo de chasis donde no tienes que hacer malabares para meter un componente nuevo, ni preocuparte de si el aire circula bien. Tiene espacio de sobra para esas GPUs que tanto se calientan y para todos los discos duros que puedas necesitar. Además, la gestión de cables se convierte en algo sencillo, no en un dolor de cabeza.

En cuanto a los materiales, la combinación de **acero con paneles de malla** es mi favorita. El acero es ese material fiable y robusto que aguanta el peso sin quejarse y mantiene todo en su sitio. Y la malla es fundamental: es la clave para que el aire entre y salga sin restricciones, manteniendo la temperatura a raya. Al final del día, esta elección te da tranquilidad; sabes que tu máquina, que es tu herramienta de trabajo, va a ser estable y duradera. Es invertir en fiabilidad.