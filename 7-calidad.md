# Misión 7 · Calidad

## Verificación técnica

La suite del paquete de entrega se ejecutó nuevamente con Node v22.16.0: **31 pruebas superadas, 0 fallidas y 0 omitidas**. Registro íntegro: [pruebas-documentacion.txt](evidencias/pruebas-documentacion.txt). Comando: `node --test pruebas/motor.test.js`. Las pruebas utilizan datos ficticios y servicios simulados; no acreditan por sí solas la recepción real de correo.

El equipo reportó la instalación, activación, recepción de once correos en modo PRUEBA y las mediciones comparativas. Las capturas respaldan las ejecuciones, estados deportivos, rechazos y los once mensajes de equipos y organización en modo PRUEBA. Los registros originales de cronometraje no se aportaron para inspección.

## Integración continua — 12 de diciembre de 2026

El job **Validar motor deportivo** en GitHub Actions finalizó exitosamente: 31 pruebas ejecutadas, 31 superadas, 0 fallidas, 0 canceladas, 0 omitidas. Duración de la suite: 133.980641 ms; duración del job: 14 s. [Captura](evidencias/github-actions.png) · [Historial de ejecuciones](https://github.com/LINK0N1/integrador-caso-30/actions). La suite comprueba el motor y escenarios locales con servicios simulados, no la integración real por sí sola.

## Resultados reproducibles del escenario deportivo

Referencia independiente del escenario: `pruebas/referencia-jornada5.json`.

| Comprobación | Resultado local |
|---|---|
| Calendario | 45 cruces únicos, 9 jornadas, 5 encuentros por jornada |
| Historial y cierre | 20 actas iniciales; 25 al finalizar J5; J6 abierta |
| Tigres | 5 victorias, 15 puntos, diferencia +5 |
| J001 | Quinta amarilla en P021; suspensión prevista P026 |
| Goleo | Coincide con referencia independiente; J047 registra 8 goles |
| Notificaciones | 11 identificadores únicos; envío mediante servicios simulados |
| Reejecución | Sin duplicación de actas o avisos en el escenario simulado |

## Indicadores antes y después

### Alcance y método de comparación

Se comparan cinco actas de la jornada 5 (P021–P025) desde la misma base histórica J1–J4. El procedimiento manual comprende la actualización de resultados, posiciones, goleo y disciplina sin scripts; el automático utiliza Google Forms y Apps Script. Según los datos proporcionados, P025 incluye además cierre de jornada, preparación del rol y envío de los 11 avisos en ambos procedimientos. La recepción efectiva de los mensajes se valida por separado. El protocolo requiere que un integrante opere y otro cronometre, excluyendo la instalación inicial y utilizando el mismo alcance en ambos métodos.

### Registros comparativos proporcionados por el equipo

| Registro | Entrada (J5) | Manual (s) | Automático (s) | Errores manuales | Errores automáticos | Sanción correcta manual | Sanción correcta automática |
|---|---|---:|---:|---:|---:|---|---|
| 1 | P021 | 310 | 8 | 1 | 0 | No | Sí |
| 2 | P022 | 275 | 7 | 0 | 0 | Sí | Sí |
| 3 | P023 | 290 | 7 | 1 | 0 | Sí | Sí |
| 4 | P024 | 265 | 8 | 0 | 0 | Sí | Sí |
| 5 | P025 | 490 | 15 | 1 | 0 | Sí | Sí |

[Registros comparativos en CSV](evidencias/registros-calidad.csv). Archivo transcrito de los datos proporcionados por el equipo; permite reproducir los cálculos, no sustituye los registros originales de cronometraje.

### Indicadores de calidad

| Indicador | Antes | Después | Método de cálculo |
|---|---:|---:|---|
| Tiempo por operación (s) | 326 | 9 | Suma de tiempos / 5 |
| Errores de procesamiento | 3 | 0 | Suma de discrepancias contra la referencia |
| Exactitud disciplinaria (%) | 80.0 | 100.0 | Registros disciplinarios correctos / 5 × 100 |

### Análisis cuantitativo

| Métrica | Resultado |
|---|---:|
| Tiempo total manual | 1630 s (27 min 10 s) |
| Tiempo total automático | 45 s |
| Ahorro por operación | 317 s |
| Ahorro total | 1585 s (26 min 25 s) |
| Reducción del tiempo | 97.24% |
| Reducción de errores | 100% (3 a 0) |
| Mejora de exactitud disciplinaria | 20 puntos porcentuales |

La reducción se calcula como `(326 − 9) / 326 × 100`. En P021 se reportó una omisión manual de la suspensión de J001 para P026 tras su quinta amarilla. Los otros dos errores manuales se reportan en P023 y P025, sin detalle de los campos afectados. Los valores muestran una mejora en el escenario aportado; no constituyen una garantía de ausencia de errores en otros escenarios. Conservar los registros originales de cronometraje y los resultados comparados para respaldar las cifras. La estimación del modelo de negocio (M2) es independiente de estos indicadores.

## Pruebas por requisito

| Prueba | Requisito | Entrada / esperado | Resultado local | Resultado en Google |
|---|---|---|---|---|
| T01 | RF01 | Acta válida; rechazar incidencias inválidas | Conforme | Conforme para casos observados: [rechazos](evidencias/validaciones.png); duplicado observado en P027 ([evidencia](evidencias/concurrencia-rechazos.png)). Marcador negativo no acreditado específicamente. |
| T02 | RF02 | Clasificación según actas | Conforme contra referencia J5 | Conforme en estado mostrado después de P026: Tigres 16 puntos, 6 PJ; [posiciones](evidencias/posiciones.png). No se adjunta comparación integral de J5. |
| T03 | RF03 | Goleo por jugador | Conforme contra referencia | J047 con 8 goles; [goleo](evidencias/goleo.png). |
| T04 | RF04 | Quinta amarilla, sanción y cumplimiento | Conforme | Conforme: J001, P021 → P026, CUMPLIDA; [sanciones](evidencias/sanciones.png) y [rechazos](evidencias/validaciones.png). |
| T05 | RF05 | Cierre J5 y apertura J6 | Conforme | Conforme: [jornadas](evidencias/jornadas.png). |
| T06 | RF06 | Cinco encuentros del siguiente rol | Conforme | Conforme: [correo Tigres](evidencias/correo-tigres.png). Fin del torneo comprobado localmente. |
| T07 | RF07 | Diez avisos de equipos y uno de organización | 11 generados en simulación | 11 mensajes documentados en una cuenta controlada; [Gmail](evidencias/correos-recibidos.png), [Halcones](evidencias/correo-halcones.png), [Organizador](evidencias/correo-organizador.png). Modo PRUEBA. |
| T08 | RNF01 | Activadores autónomos | Ruta simulada | 14 ejecuciones completadas visibles; [historial](evidencias/ejecuciones-apps-script.png). Operación con laptop apagada reportada por el equipo; sin grabación independiente. |
| T09 | RNF02 | Sin duplicados, recuperación y control de fallos | Conforme en simulaciones | Concurrencia comprobada en P027: [acta única](evidencias/concurrencia-actas.png), [rechazo](evidencias/concurrencia-rechazos.png) y [dos ejecuciones simultáneas](evidencias/concurrencia-ejecuciones.png). Interrupción real no comprobada. |
| T10 | RNF03 | Rechazar árbitro no autorizado; proteger configuración | Validaciones locales conformes | Rechazo visible en [RECHAZOS](evidencias/validaciones.png); exclusiones configuradas. |

## Prueba de concurrencia en Google

El 12/12/2026 se observan dos ejecuciones de `alEnviarFormulario` iniciadas a las 15:41:15, completadas en 13.449 s y 8.302 s. La hoja ACTAS muestra un registro P027 con marcador 0–0 y RECHAZOS registra «Partido ya registrado». Resultado conforme para el escenario de duplicidad simultánea. [ACTAS](evidencias/concurrencia-actas.png) · [RECHAZOS](evidencias/concurrencia-rechazos.png) · [Ejecuciones](evidencias/concurrencia-ejecuciones.png).

## Recepción de notificaciones

[Tigres](evidencias/mensaje-tigres.png) · [Leones](evidencias/mensaje-leones.png) · [Aguilas](evidencias/mensaje-aguilas.png) · [Lobos](evidencias/mensaje-lobos.png) · [Pumas](evidencias/mensaje-pumas.png) · [Toros](evidencias/mensaje-toros.png) · [Panteras](evidencias/mensaje-panteras.png) · [Jaguares](evidencias/mensaje-jaguares.png) · [Condores](evidencias/mensaje-condores.png) · [Halcones](evidencias/correo-halcones.png) · [Organizador](evidencias/correo-organizador.png)

Los once mensajes corresponden al modo PRUEBA en una cuenta controlada.

## Revisión cruzada

Fecha reportada: 11 de diciembre de 2026. Rama: `main`. Commit indicado por el equipo: `ef9cb594506569622dfb3ddc3de686deefe1e650`. Brauni Alexander Soto Cordova revisa Motor y Repositorio; Amaury Alí Tristán Córdova revisa Main, Notificaciones e Instalacion. Ambos revisan configuración. La siguiente síntesis corrige la nomenclatura del informe aportado mediante inspección del código del paquete local; los enlaces apuntan al commit indicado por el equipo. Los rangos se verificaron en el paquete local, no se cotejaron byte por byte con el commit remoto en esta actualización.

| ID | Revisor | Archivo y referencia | Hallazgo | Resultado |
|---|---|---|---|---|
| RC-01 | Brauni | [Motor.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Motor.js#L48-L100) | calcular(): puntuación, diferencia de goles y clasificación centralizadas. | Conforme en el alcance inspeccionado |
| RC-02 | Brauni | [Motor.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Motor.js#L31-L100) | validarActa() y calcular(): acumulación y control de suspensiones. | Conforme en el alcance inspeccionado |
| RC-03 | Brauni | [Motor.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Motor.js#L31-L47) | validarActa(): validaciones de partido e incidencias. | Conforme en el alcance inspeccionado |
| RC-04 | Brauni | [Repositorio.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Repositorio.js#L40-L54) | guardarActa() y proyecciones(): separación entre almacenamiento y cálculo. | Conforme en el alcance inspeccionado |
| RC-05 | Amaury | [Main.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Main.js#L3-L14) | conBloqueo(): exclusión mutua. | Conforme en el alcance inspeccionado |
| RC-06 | Amaury | [Main.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Main.js#L25-L55) | revisionProgramada() y ejecutarCiclo(): recuperación y coordinación. | Conforme en el alcance inspeccionado |
| RC-07 | Amaury | [Notificaciones.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Notificaciones.js#L34-L68) | procesarAvisos(): captura individual de excepciones de MailApp y estado INCIERTO; no reenvía automáticamente. | Conforme en el alcance inspeccionado |
| RC-08 | Amaury | [Instalacion.js](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/flujo/Instalacion.js#L62-L82) | activarSistema(): control de propietario y renovación de activadores. | Conforme en el alcance inspeccionado |
| RC-09 | Ambos | [.gitignore](https://github.com/LINK0N1/integrador-caso-30/blob/ef9cb594506569622dfb3ddc3de686deefe1e650/.gitignore) | Exclusiones locales de configuración y dependencias. | Conforme |

### Lista de control de revisión

| Pregunta | Resultado de la inspección | Referencia |
|---|---|---|
| ¿Hay lógica repetida? | No se detectó duplicación de reglas principales | RC-01, RC-05 |
| ¿Hay código sin uso? | No se identificó la función auxiliar señalada en el informe inicial; no se afirma análisis exhaustivo de código muerto | RC-08 |
| ¿Coinciden versiones? | clasp 3.4.0 confirmado | [PowerShell](evidencias/version-clasp.png), M5 |
| ¿Hay interfaces propias? | No en los cinco archivos revisados | M6, flujo/ |
| ¿Hay secretos o datos fijos? | No se identificaron credenciales incrustadas en los archivos revisados; las constantes 3/1/0 y cinco amarillas son reglas de negocio | RC-09, RC-01, RC-02 |

Observaciones: la lectura de respuestas históricas puede optimizarse si crece el volumen; los estados INCIERTO requieren conciliación; la identidad verificada depende de la configuración administrativa de Forms. No se identificó una corrección obligatoria derivada de los hallazgos revisados. No se modificó código ni se generaron commits de corrección. El equipo confirma que ambos integrantes publicaron sus comentarios de revisión en el [commit revisado](https://github.com/LINK0N1/integrador-caso-30/commit/ef9cb594506569622dfb3ddc3de686deefe1e650).

## Conclusión

Los indicadores aportados muestran una reducción del 97.24% del tiempo, tres errores manuales frente a cero automáticos y una mejora de 20 puntos porcentuales de exactitud disciplinaria en los cinco registros comparados. Las 31 pruebas locales, la ejecución exitosa en GitHub Actions y las evidencias de integración y concurrencia respaldan el funcionamiento dentro del alcance observado. La recepción en modo REAL y la recuperación ante interrupciones en Google no se certifican con estas evidencias. Conservar los registros originales de las mediciones. La inspección no constituye certificación exhaustiva ni garantía de ausencia de defectos.
