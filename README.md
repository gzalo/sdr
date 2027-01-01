# SDR casero

La idea es armar un receptor de radio definido por software (SDR) casero, para entender como funcionan las distintas partes del mismo. 

## Especificaciones del diseño

| Parámetro | Valor |
| --- | --- |
| Frecuencia máxima de muestreo | 32 MSPS por canal |
| Resolución | 8 bits |
| Ancho de banda teórico | 32 MHz |
| Rango dinámico esperable | entre 48 y 60 dB |
| Ganancia total estimada | 38 dB |
| Señal de entrada para variar salida en 3 cuentas (pico a pico) | -66 dBm (104 µV sobre 50 Ω) |

![Diagrama en bloques del receptor](diagrama.drawio.png)

![Conexiones](sdr-connections.jpg)

## Placa de pruebas de radiofrecuencia

La placa [filter-power-meter](filter-power-meter/filter-power-meter.kicad_pro) tiene varios circuitos con conectores propios para probarlos por separado.

- Dos redes de filtrado, para realizar los filtros preselectores.
- Un divisor de señal para alimentar los dos mezcladores con la señal de entrada ya filtrada y amplificada.
- Un medidor de potencia con un AD8307 (amplificador logarítmico). La tensión de salida es proporcional al nivel de la señal de entrada.

![Placa del filtro, el divisor y el medidor de potencia](filter-power-meter.png)

## Amplificador y conversores

La placa [amp-and-adc](amp-and-adc/amp-and-adc.kicad_pro) tiene dos canales, uno para la salida de cada mezclador. En cada canal, un OPA2354 amplifica la señal unos 6 dB y hace de filtro pasabajos (anti-aliasing). Después, un AD9280 la convierte en muestras de 8 bits a una velocidad de hasta 32 millones de muestras por segundo.

![Placa con las dos entradas y los conversores](amp-and-adc.png)

## Conexiones

La señal proveniente de la antena se conecta a una de las redes de filtrado para elegir la banda que se quiere escuchar (e.j, 144-148 MHz). Después de un amplificador de bajo ruido de 32 dB (modulito que se consigue localmente), el divisor reparte la señal entre dos mezcladores AD831. Un Si5351A genera las señales de reloj para los mezcladores, que estarán desfasadas 90 grados entre sí.

Las salidas de los mezcladores van a las entradas IN1 e IN2 de la placa de conversores. La idea es usar una FPGA o un RP2350 para leer y procesar las muestras de los dos canales.

## Componentes

La elección de los componentes se hizo pensando en la disponibilidad local y el costo. Hasta ahora la casa de componentes que más tenía este estilo de componentes rápidos para RF es [Dicomse](https://icsargentina.com.ar/), en Parque Chacabuco, CABA.

Todavía no se eligieron los componentes para la etapa de filtrado.

## Costo estimado

Para armar un receptor el costo estimado es de menos de **100 USD**. A esto hay que agregarle algo que procese las muestras. Los precios son orientativos.

| Componente | Cantidad | Precio unitario (USD) | Subtotal (USD) |
| --- | ---: | ---: | ---: |
| PCBs | 2 | 3 | 6 |
| Componentes para dos redes de filtrado | X | 5 | 5 |
| [Módulo LNA](https://www.mercadolibre.com.ar/amplificador-rf-bajo-ruido-lna-20db-5-6000-mhz-5v/p/MLA2087864231) | 1 | 6.25 | 6.25 |
| [Mezclador AD831](https://www.mercadolibre.com.ar/transductor-de-alta-frecuencia-ad831-modulo-mezclador-rf-b/p/MLA2057919487) | 2 | 15 | 30 |
| [Módulo Si5351a](https://www.adafruit.com/product/2045) | 1 | 5 | 5 |
| [Opamp OPA2354](https://icsargentina.com.ar/producto/3cfdd756-0411-48f2-9411-19f2f63c715a) | 2 | 7 | 14 |
| [ADC AD9280](https://icsargentina.com.ar/producto/406911c8-f8a0-41d1-8969-d88757437a1f) | 2 | 7 | 14 |
| Cable RG316 | 1 | 6 | 6 |
| Componentes pasivos y tiras de pines | 1 | 5 | 5 |
| FPGA o Pi Pico 2 | ? | ? | ? |
| **Total estimado** | | | **91.25** |
