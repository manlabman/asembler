# Contador hematológico de 8 canales — PIC16F877A

Proyecto de aplicación embebida en **lenguaje ensamblador para el PIC16F877A**. El equipo registra manualmente eventos en ocho canales mediante ocho teclas, muestra los conteos en un display multiplexado de siete segmentos con punto decimal y ofrece una vista del porcentaje de cada canal respecto del total.

> **Importante:** este documento es una propuesta de diseño y una base para el firmware. No constituye un dispositivo médico validado ni debe usarse para diagnóstico o decisiones clínicas. El circuito y el software deben verificarse y validarse para el uso previsto.

## Funciones

- **Teclas K1–K8:** cada pulsación válida incrementa el contador de su canal.
- **Tecla RESET:** pone a cero los ocho contadores.
- **Tecla `%`:** entra en la vista de porcentajes. Cada pulsación avanza al siguiente canal; después del canal 8 vuelve al canal 1. Mantener RESET durante el encendido puede iniciar el equipo en modo normal (esta combinación es opcional).
- **Display:** en modo de conteo muestra el valor del último canal incrementado. En modo porcentaje muestra el identificador de canal y su porcentaje: el primer dígito indica el canal (1–8) y los tres siguientes el porcentaje (000–100). Por ejemplo, `2 025` representa 25 % para el canal 2.
- **Aviso sonoro:** cada tecla produce una señal; la tecla de conteo, RESET y `%` tienen patrones diferentes. Las teclas K1–K8 pueden compartir el patrón de conteo o usar tonos distintos según la implementación.
- **Multiplexado:** los cuatro dígitos se refrescan periódicamente para que parezcan encendidos de forma continua.

## Hardware propuesto

| Señal | Pin PIC16F877A | Descripción |
|---|---|---|
| Segmentos a, b, c, d, e, f, g, dp | RD0–RD7 (PORTD) | Bus de segmentos; usar resistencias limitadoras individuales. |
| Selección de dígitos D1–D4 | RC0–RC3 (PORTC) | Activación de cada dígito mediante transistores o drivers. |
| Teclas K1–K8 | RB0–RB7 (PORTB) | Entradas activas en bajo con resistencias pull-up; habilitar pull-ups internos de PORTB o instalar externos. |
| Tecla RESET | RA0 | Entrada activa en bajo; requiere pull-up externo. Es un reset lógico de contadores, no el pin MCLR. |
| Tecla `%` | RA1 | Entrada activa en bajo; requiere pull-up externo. |
| Buzzer piezoeléctrico | RC4 | Salida de tonos. Usar etapa de manejo si la corriente del buzzer excede la capacidad del pin. |
| MCLR | MCLR/VPP | Pull-up y circuito de programación/reset conforme a la hoja de datos. |
| Oscilador | OSC1/OSC2 | Cristal y capacitores según la frecuencia seleccionada y la hoja de datos. |

**Display:** esta propuesta considera cuatro dígitos de siete segmentos más punto decimal (ocho líneas de segmentos), de **cátodo común**. Si se usa ánodo común, invertir la polaridad lógica de segmentos y revisar la etapa de selección. No conectar varios dígitos directamente sin limitar corriente y verificar los límites eléctricos del PIC; usar drivers apropiados.

### Diagrama funcional

```text
K1–K8 ──> PORTB ─┐
RESET ──> RA0     ├──> PIC16F877A ── PORTD ──> segmentos a–g + dp
% ──────> RA1     │               ├─ RC0–RC3 ─> selección de dígitos
                  └───────────────└─ RC4 ─────> buzzer/driver
```

La asignación de pines es una propuesta y debe comprobarse contra el encapsulado, la placa y las funciones alternativas de cada pin. Añadir desacoplo de alimentación cerca del microcontrolador y respetar los niveles y corrientes máximos de la hoja de datos.

## Lógica del firmware

1. Configurar oscilador, puertos, comparadores/entradas analógicas que no se utilicen, temporizadores y estado inicial de salidas.
2. Mantener una rutina periódica de refresco del display y lectura de teclas. El multiplexado debe continuar también mientras se genera el sonido.
3. Aplicar antirrebote por software: aceptar una tecla sólo después de detectar un nivel estable durante un intervalo definido y exigir que se suelte antes de aceptar otra pulsación.
4. Para K1–K8, incrementar únicamente el contador correspondiente, actualizar el canal mostrado y emitir el patrón sonoro de conteo.
5. Para RESET, poner a cero los contadores, seleccionar el canal 1, volver a la vista de conteo y emitir el patrón de reset. Evitar que el rebote dispare varios resets.
6. Para `%`, avanzar el canal seleccionado en la vista de porcentaje y emitir el patrón de esa función.
7. Si el total de los ocho contadores es cero, mostrar `000` como porcentaje. En caso contrario, calcular para el canal seleccionado:

   `porcentaje = (conteo_del_canal × 100) / total`

   La división entera trunca la parte decimal; si se necesita redondeo, debe especificarse e implementarse expresamente. La suma de porcentajes mostrados puede ser menor de 100 por el truncamiento.

8. Definir el comportamiento cuando un contador llega a 9999. Se recomienda saturarlo en 9999 para evitar desbordamiento silencioso; alternativamente, documentar si se desea que vuelva a cero.

## Sonidos

Con un buzzer **pasivo**, generar tonos con una frecuencia y duración definidas mediante temporizador o retardos controlados. Asignar patrones claramente distinguibles, por ejemplo:

- Conteo K1–K8: tono breve.
- RESET: tono más largo o dos tonos breves.
- `%`: dos tonos de frecuencia o duración diferente.

Un buzzer **activo** normalmente permite distinguir funciones mediante duración y número de pulsos, pero no necesariamente por frecuencia. Verificar que la generación sonora no bloquee el refresco del display ni la lectura de teclas.

## Estructura sugerida del firmware

Una implementación en MPASM puede organizarse en rutinas equivalentes a:

- `INICIALIZAR`: configuración de puertos, temporizador, variables y display.
- `BUCLE_PRINCIPAL`: refresco, lectura, antirrebote y despacho de eventos.
- `REFRESCAR_DISPLAY`: selección de dígito y patrón de segmentos.
- `LEER_TECLAS`: lectura de PORTB, RA0 y RA1, con detección de flanco/pulsación.
- `INCREMENTAR_CANAL`: incremento saturado del contador seleccionado.
- `CALCULAR_PORCENTAJE`: suma total y división entera.
- `SONIDO_CONTEO`, `SONIDO_RESET`, `SONIDO_PORCENTAJE`: patrones del buzzer.
- `LIMPIAR_CONTADORES`: inicialización de los ocho contadores.

Los nombres anteriores son una guía; no implican que el código ensamblador ya esté incluido en este repositorio.

## Compilación y programación

1. Crear un proyecto para **PIC16F877A** en MPLAB X con la herramienta de ensamblado compatible con el proyecto (por ejemplo, MPASM si está disponible).
2. Definir correctamente la frecuencia del oscilador y los bits de configuración (fuses/configuration words) de acuerdo con la placa.
3. Compilar y revisar advertencias, especialmente las relacionadas con bancos de memoria, configuración de puertos y saltos entre páginas.
4. Programar el HEX con un programador compatible y probar primero cada entrada y cada segmento de forma individual.

La configuración exacta de ensamblador, oscilador y programador depende de la versión de las herramientas y del hardware utilizado.

## Pruebas recomendadas

- Verificar que cada K1–K8 incremente sólo su contador y que el antirrebote acepte una pulsación por acción.
- Confirmar que RESET borre los ocho contadores una sola vez.
- Comprobar que `%` recorra los ocho canales y que el porcentaje sea `000` con total cero y `100` cuando un solo canal contiene todo el total.
- Verificar valores intermedios, el comportamiento en 9999, la estabilidad del display y que el sonido no cause parpadeos ni pérdida de pulsaciones.
- Medir tensiones y corrientes y revisar el diseño frente a la hoja de datos del PIC y de los componentes externos.

## Estado

Documento de diseño inicial. Pendiente: firmware ensamblador, esquema eléctrico, selección definitiva de display/buzzer, definición del rango de conteo y pruebas sobre hardware.
