# Declaración de uso de IA · Laboratorio 8

## Entrada 1 · Diagnóstico y cierre

- **Herramienta:** OpenAI Codex.
- **Prompt:** Se compartieron las salidas de instalación, de `type caso8 t8 incidente8`, de la verificación de INC-803 y de la verificación final del Laboratorio 8.
- **Código recibido:** SQL para terminar la sesión de prueba de INC-803, crear su índice en línea, redefinir `U8.V_CAMPANA` con `NOT EXISTS` y recompilar `U8.L8_PAGAR`.
- **Dónde lo usé:** En FREEPDB1, en el diagnóstico de los alias de Bash, en la organización de la evidencia y en la redacción de la bitácora del Lab 8.
- **Propósito:** Diagnosticar y resolver los fallos mostrados por el instalador y por el verificador sin reinicializar el banco U8.
- **Qué hace:** Revierte la inserción de prueba que bloqueaba INC-803, indexa la FK, filtra la campaña sin perder el NULL de la lista de vetos y valida el procedimiento de pagos.
- **Evidencia de ejecución:** `lab8/evidencia/incidentes/20261203T165438Z_INC-803_verificar.txt`, `lab8/evidencia/incidentes/20261203T165720Z_INC-808_verificar.txt` y `lab8/evidencia/09-verificacion-final.txt`.
