# Contador hematológico de 8 canales — PIC16F877A

> **Estado de desarrollo:** prototipo experimental. Este proyecto no está validado para diagnóstico ni decisiones clínicas y no debe usarse con pacientes.

## Alcance

Implementación de referencia para un contador manual de ocho canales y pantalla multiplexada. La rama actual proporciona:

- ocho contadores individuales de 16 bits;
- saturación objetivo en 9999;
- RESET lógico;
- navegación de porcentajes;
- estructura MPASM para PIC16F877A;
- preparación para CI de ensamblado y pruebas de lógica.

## Hardware

| Señal | PIC16F877A | Nota |
|---|---|---|
| Segmentos | RD0-RD7 | Usar resistencias limitadoras |
| Dígitos | RC0-RC3 | Usar controladores adecuados |
| K1-K8 | RB0-RB7 | Entradas activas en bajo |
| RESET | RA0 | Pull-up externo |
| Porcentaje | RA1 | Pull-up externo |
| Buzzer | RC4 | Usar etapa de potencia si hace falta |

## Desarrollo seguro

Antes de considerar un uso clínico:

1. congelar requisitos y arquitectura;
2. definir comportamiento ante fallos y energía;
3. completar trazabilidad de requisitos y pruebas;
4. eliminar prototipos/boilerplate que no sean firmware PIC;
5. validar compilador, HEX, hardware y borrados;
6. aplicar gestión de riesgos según IEC 62304 e ISO 14971;
7. obtener revisión eléctrica, software y cumplimiento regulatorio aplicable;
8. someter a estudios reproducibles con datos conocidos y operación independiente.

## Compilación

Se recomienda MPLAB X o MPLAB XC8 con las herramientas compatibles con MPASM. La configuración exacta del cristal, watchdog y oscilador debe coincidir con el hardware probado.

```bash
# Ejemplo pendiente de adaptar al entorno MPASM instalado
mpasm -p16f877a hemato.asm
```

## CI propuesto

- instalación controlada de herramientas;
- ensamblado reproducible;
- pruebas unitarias de contadores y porcentaje;
- revisión de artefactos HEX;
- lint de archivos ASM;
- conservación de logs y reporte de pruebas.

## Estado

El firmware requiere todavía compilación real, separación de memoria por bancos, pruebas de ISR, multiplexado y validación eléctrica. No constituye un dispositivo producido ni listo para laboratorio clínico.
