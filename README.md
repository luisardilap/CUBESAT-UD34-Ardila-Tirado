# CubeSat UD34 — Diseño electrónico de la OBC

## Información del proyecto

**Universidad de Antioquia**  
Facultad de Ingeniería  
Departamento de Ingeniería Electrónica y Telecomunicaciones  
Laboratorio de Diseño de Productos Electrónicos  
Semestre 2026-2

### Integrantes

- Luis Alberto Ardila Páez
- Daniel Esteban Tirado Rojas

---

## 1. Descripción del proyecto

El CubeSat UD34 es un nanosatélite de formato 1U concebido para la adquisición de imágenes multiespectrales de las regiones cafeteras de Colombia, desde una órbita heliosíncrona de referencia de 550 km.

El sistema está conformado por cuatro tarjetas electrónicas principales:

- **OBC:** computador de a bordo.
- **EPS:** sistema de alimentación y gestión de energía.
- **COM:** sistema de comunicaciones.
- **CAM:** sistema de adquisición de imágenes multiespectrales.

Este repositorio contiene el desarrollo electrónico de la tarjeta OBC, elaborado a partir de los requisitos, especificaciones técnicas y arquitectura definidos en la práctica 3.

## 2. Objetivos del diseño

La OBC constituye la unidad central de procesamiento, almacenamiento y coordinación de los subsistemas del CubeSat.

Sus principales funciones son:

- Procesamiento y almacenamiento de imágenes.
- Coordinación de los subsistemas electrónicos.
- Adquisición de información de los sensores de actitud.
- Control de ruedas de reacción y magnetorquers.
- Comunicación con las tarjetas EPS, COM y CAM.
- Supervisión del funcionamiento del microcontrolador.
- Programación, depuración y diagnóstico del sistema.

## 3. Arquitectura electrónica de la OBC

El diseño se basa en el microcontrolador STM32H743IIT6, complementado con memorias externas, sensores, interfaces de comunicación y circuitos auxiliares.
### Arquitectura general del CubeSat

<p align="center">
  <img src="Evidencias/arquitectura_cubesat.png" width="850">
</p>

### Organización jerárquica de la OBC

<p align="center">
  <img src="Evidencias/conexiones_jerarquicas.png" width="850">
</p>

### Componentes principales

| Componente | Referencia | Función |
|---|---|---|
| Microcontrolador | STM32H743IIT6 | Procesamiento central |
| SDRAM | IS42S83200G-7TL | Memoria volátil de 32 MB |
| eMMC | EMMC04G-W627-06D00 | Almacenamiento de 4 GB |
| Flash NOR | S25HL512TFANHI010 | Almacenamiento no volátil de 64 MB |
| MRAM | MR25H40MDF | Almacenamiento de parámetros críticos |
| IMU | ISM330DLCTR | Medición de aceleración y velocidad angular |
| Magnetómetro | MMC5983MA | Medición del campo magnético |
| Transceptor CAN | TCAN332GDCNT | Comunicación entre subsistemas |
| Watchdog | TPL5010 | Supervisión del microcontrolador |
| Conectores PC/104 | ESQ-126-39-G-D-001 | Interconexión entre tarjetas |

### Interfaces implementadas

| Interfaz | Aplicación |
|---|---|
| FMC | Comunicación con la SDRAM |
| SDMMC | Comunicación con la eMMC |
| Quad SPI | Memoria Flash NOR |
| SPI | Sensores, MRAM y comunicaciones |
| CAN | Comunicación interna del CubeSat |
| I2C | Comunicación con subsistemas externos |
| DCMI | Adquisición de imágenes |
| UART | Ruedas de reacción, comunicaciones y depuración |
| PWM | Control externo de magnetorquers |
| ADC | Adquisición de señales analógicas |
| SWD | Programación y depuración |
| GPIO | Control, supervisión y expansión |

## 4. Cambios respecto a la práctica 3

Durante el desarrollo detallado del diseño electrónico se realizaron modificaciones orientadas a simplificar la arquitectura y mantener los recursos necesarios para las funciones de la OBC.

El esquemático tomó como punto de partida un proyecto de CubeSat de código abierto disponible en GitHub, cuya arquitectura fue adaptada a las necesidades del CubeSat UD34.

Las principales modificaciones fueron:

- Incorporación de una SDRAM externa de 32 MB con bus de datos de 8 bits.
- Incorporación de una memoria eMMC de 4 GB.
- Conservación de una memoria Flash NOR mediante Quad SPI.
- Reducción del sistema de almacenamiento MRAM a una memoria.
- Eliminación del receptor GPS del diseño de referencia.
- Reducción a una única interfaz física CAN.
- Redistribución de los pines y periféricos del microcontrolador.
- Incorporación de interfaces UART para las ruedas de reacción.
- Incorporación de señales PWM para el control de magnetorquers.
- Incorporación de un conector de expansión GPIO.
- Adaptación de las interfaces del conector PC/104.
- Reorganización y validación de las conexiones jerárquicas.

## 5. Organización del esquemático

El proyecto fue desarrollado en Altium Designer mediante una estructura jerárquica de siete hojas esquemáticas.

| Hoja | Descripción |
|---|---|
| Top.SchDoc | Hoja principal e interconexión de bloques |
| MCU.SchDoc | Microcontrolador y asignación de periféricos |
| MEMORY.SchDoc | Memorias externas |
| SENSORS.SchDoc | IMU, magnetómetro e interfaces de sensores |
| POWER-CRYSTAL.SchDoc | Alimentación, osciladores y supervisión |
| Ports.SchDoc | Programación, depuración y expansión |
| PC104_52-52.SchDoc | Interconexión con las demás tarjetas |

La comunicación entre hojas se realiza mediante puertos, entradas de hoja, buses y Signal Harnesses.

## 6. Contenido del repositorio

El repositorio reúne los archivos correspondientes al diseño electrónico y su documentación técnica:

- Proyecto nativo de Altium Designer.
- Hojas esquemáticas.
- Librerías de símbolos y footprints.
- Hojas de datos de los componentes.
- Informe técnico de la práctica 4.
- Esquemáticos exportados en PDF.
- Lista de materiales (BOM).
- Análisis de costos por volumen de producción.
- Matriz de restricciones eléctricas y de fabricación.
- Cálculos de diseño.
- Evidencias de validación eléctrica.
- Diagramas de arquitectura e interconexión.

## 7. Condiciones de fabricación

Se seleccionó JLCPCB como fabricante de referencia para establecer las restricciones preliminares del diseño físico.

| Parámetro | Especificación adoptada |
|---|---|
| Fabricante | JLCPCB |
| Tipo de PCB | Rígida multicapa |
| Material | FR-4 |
| Número de capas | 6 |
| Espesor total | 1,6 mm |
| Cobre exterior | 1 oz |
| Cobre interior | 0,5 oz |
| Acabado superficial | ENIG |
| Ancho general de pista | 0,15 mm |
| Separación general de pistas | 0,15 mm |
| Diámetro exterior de vía convencional | 0,60 mm |
| Diámetro de taladro de vía | 0,30 mm |
| Anillo anular de vía | 0,15 mm |
| Distancia general del cobre al borde | 0,50 mm |

Estas condiciones constituyen la base para la posterior implementación física de la tarjeta.

## 8. Validación eléctrica

El esquemático fue sometido al proceso de validación eléctrica ERC de Altium Designer.

El reporte de validación conservado presenta:

| Clasificación | Cantidad |
|---|---:|
| Errores fatales | 0 |
| Errores | 0 |
| Advertencias | 322 |

Las advertencias registradas se encuentran clasificadas y documentadas en el informe técnico. Estas corresponden principalmente a objetos fuera de la cuadrícula, identificadores múltiples de red, tipos eléctricos de los pines y revisiones de componentes.

## 9. Lista de materiales y análisis económico

La lista de materiales contiene 41 partidas, correspondientes a 79 componentes físicos por tarjeta.

El análisis económico considera los precios de los componentes según los volúmenes de compra y las estimaciones documentadas para referencias sin cotización completa.

| Lote de tarjetas | Costo total (USD) | Costo por tarjeta (USD) |
|---:|---:|---:|
| 10 | 1.617,04 | 161,70 |
| 100 | 14.486,47 | 144,86 |
| 1000 | 139.812,54 | 139,81 |

El incremento del volumen de producción permite obtener una reducción estimada del 13,54 % en el costo de los componentes por tarjeta, al comparar los lotes de 10 y 1000 unidades.

El análisis excluye los costos de fabricación de la PCB, ensamblaje, transporte e impuestos.

## 10. Herramientas utilizadas

- Altium Designer.
- Manufacturer Part Search.
- ActiveBOM.
- Microsoft Excel.
- LaTeX / Overleaf.
- GitHub.

## 11. Instrucciones para abrir el proyecto

1. Clonar o descargar el contenido del repositorio.
2. Localizar la carpeta que contiene el proyecto de Altium.
3. Abrir el archivo de extensión `.PrjPcb` mediante Altium Designer.
4. Conservar la estructura original de carpetas y librerías.
5. Abrir `Top.SchDoc` para visualizar la organización general.
6. Ejecutar `Validate PCB Project` para consultar la validación eléctrica.

Los archivos PDF permiten consultar el diseño y su documentación sin necesidad de instalar Altium Designer.

## 12. Alcance académico

El proyecto corresponde a la práctica 4 del Laboratorio de Diseño de Productos Electrónicos.

Su alcance comprende la selección de componentes, el diseño de circuitos, la captura esquemática, la documentación de restricciones, la validación eléctrica y el análisis de costos.

No comprende la implementación del software de vuelo, el enrutamiento de la PCB, la fabricación física ni la certificación para aplicaciones espaciales.

## 13. Referencias

- [Altium Designer — Documentación oficial](https://www.altium.com/documentation/)
- [STMicroelectronics](https://www.st.com/)
- [JLCPCB — Capacidades de fabricación](https://jlcpcb.com/capabilities/pcb-capabilities)
- [JLCPCB — Control de impedancia](https://jlcpcb.com/impedance)
- [DigiKey](https://www.digikey.com/)
- [Mouser Electronics](https://www.mouser.com/)
- [LCSC Electronics](https://www.lcsc.com/)

Las referencias técnicas específicas y las hojas de datos utilizadas se encuentran documentadas en el informe técnico y en los archivos de soporte del proyecto.

---

**CubeSat UD34 | OBC | Práctica 4**

Universidad de Antioquia — Medellín, Colombia — 2026-2
