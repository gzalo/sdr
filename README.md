# SDR casero

La idea es armar un receptor de radio definido por software (SDR) casero, para entender como funcionan las distintas partes del mismo. El diseño es modular, cada parte se debería poder probar por separado.

![Diagrama en bloques del receptor](diagrama.drawio.png)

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