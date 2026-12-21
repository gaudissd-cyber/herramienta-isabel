# Control de cambios – ISABEL e IVC RIAMP

Secretaría de Salud Distrital de Santa Marta · Grupo de Inspección, Vigilancia y Control (IVC) – Ruta Integral de Atención en Salud Materno Perinatal (RIAMP).

Diseñado por Juan Pablo Rangel – Profesional Especializado IVC.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y la numeración sigue [Versionado Semántico](https://semver.org/lang/es/):

- **MAYOR**: cambia el formato de la semilla o del paquete cifrado, y las versiones anteriores dejan de abrirlos.
- **MENOR**: funciones nuevas que siguen siendo compatibles.
- **PARCHE**: correcciones.

Componentes:

- **Administrador** (`isabel-administrador`): crea la visita, carga la hoja de información previa, el REPS y el SIVIGILA, calcula la muestra, arma las rutas, genera la semilla cifrada, consolida los paquetes y produce los informes. Es solo para el equipo de la Secretaría: **no se publica en internet**.
- **Aplicador** (`isabel-aplicador`): lo usa cada auditor en sitio, sin internet. Abre la semilla con el PIN y devuelve un paquete cifrado.
- **Datos normativos** (`ivc_data.json`): ítems, puntos críticos, entrevistas, historias clínicas y normas.

---

## [Sin publicar]

### Por validar
- Periodo evaluado de la visita a Clínica La Ermita (01/04/2026 a 30/09/2026). Lo definió el líder de la visita, porque la hoja de información previa no lo trae.
- Las fechas de las versiones 1.9.0 a 1.12.x en este archivo son aproximadas: complételas con los registros de cada entrega.

---

## [1.14.0] – 2026-12-21

### Añadido
- **Más eventos del SIVIGILA en el administrador.** Además de 549 y 560, ahora se cargan:
  - 551 mortalidad materna;
  - 750 sífilis gestacional;
  - 740 sífilis congénita;
  - 875 violencias de género e intrafamiliar;
  - 850 VIH/sida;
  - 340 hepatitis B, C y coinfección B-D;
  - 110 bajo peso al nacer a término;
  - 215 defectos congénitos.
- En 875, 850 y 340 solo se guardan los casos en gestantes (variable `gp_gestan` o semanas de gestación).
- El estado de los datos avisa cuáles de los eventos recomendados (549, 560, 551, 750, 740 y 875) faltan por cargar o están desactualizados.
- El cruce por sede (en pantalla y en Excel) y el texto del informe incluyen los otros eventos.
- **La semilla lleva los casos de cada evento** de las sedes visitadas en el periodo, sin datos personales, y la lista de eventos que se cargaron. En el aplicador:
  - **VIG-03I:** muertes maternas (551) junto a las perinatales (560).
  - **DIF-03:** casos de violencia en gestantes (875), para escoger los 3 trazadores.
  - **TMI-01:** sífilis gestacional, sífilis congénita, VIH y hepatitis B.
  - **Evento que no se cargó:** la tarjeta lo dice y pide el listado a la IPS, en vez de mostrar cero.
- **Capacidad instalada del REPS:** camas, salas y otras capacidades por sede.
  - Se ve en el administrador y va en la semilla.
  - En SRV-01 el auditor compara lo registrado con lo que ve: camas TPR, salas de parto, incubadoras y cuidado intensivo.
  - El REPS incluido en la app ya trae la capacidad instalada (corte del 14/12/2026).
- **Apoyar otra ruta.** Un auditor que terminó puede pulsar «🤝 Apoyar otra ruta», escoger otra ruta y seguir; lo que registró se conserva.
  - Una barra indica en qué ruta está y permite volver a las anteriores.
  - El paquete sale uno solo, con todo separado por ruta. Su nombre dice, por ejemplo, «rutas 1 y 2».
  - El administrador lo reparte solo y combina cada parte con los demás evaluadores de esa ruta.

### Corregido
- En el cruce SIVIGILA–REPS, un caso de un evento distinto de 560 ya no se cuenta como morbilidad materna extrema.

### Por validar
- Los nombres de las variables de los eventos nuevos (`gp_gestan`, `sem_ges_`, `fec_def_`) en las bases que descargue: la app usa los de la ficha de datos básicos del SIVIGILA.

---

## [1.13.1] – 2026-12-21

### Corregido
- **Muestra de historias clínicas.** La lista de historias de cada grupo ahora sigue a la muestra recalculada:
  - si la muestra baja, salen de la lista las historias que no se han revisado;
  - las historias ya revisadas nunca se borran;
  - si la muestra sube y la hoja previa trajo el listado, aparece «Agregar las historias que faltan».
- **Quitar una persona de una entrevista** (usuaria, acompañante o personal). Ya no usa el diálogo del navegador, que el visor de artefactos bloqueaba. La confirmación sale dentro de la misma página y solo aparece si esa persona ya tiene respuestas. Aplica a la vista por ítem y a la vista por grupos.
- **Universo desconocido.** Si la hoja previa y la semilla no traen la cifra ni el listado, la app ya no muestra una «muestra provisional»:
  - **Aplicador:**
    - el apartado de historias clínicas empieza con un aviso en letra grande, «⚠ Primero pida el dato a la entidad»;
    - el aviso dice qué solicitar: cuántas hubo en el periodo por régimen, y el listado con N.º de HC, régimen, fecha y sede;
    - trae las casillas de contributivo y subsidiado y la opción de pegar el listado;
    - no hay filas de historias ni botón «Agregar HC» hasta tener el dato;
    - la elección de ruta dice «cantidad por definir en sitio».
  - **Administrador:** la tabla de muestra dice «Por definir».
  - **Excel «Solicitud de historias clínicas»:**
    - pone «Por informar» en el universo y «Por definir» en la cantidad;
    - pide a la entidad la cifra y el listado;
    - el total no suma ceros.
- Internamente, cada ruta sigue reservando tiempo para las historias de esos grupos, para no descuadrar el reparto entre auditores.

### Añadido
- Copia de pruebas «Aplicador (PRUEBAS sin universo)». Empieza sin avance guardado y trae la semilla de práctica de La Ermita sin cifras del universo.

---

## [1.13.0] – 2026-12-20

### Añadido
- **Entrevistas agrupadas por grupo de personas:** gestantes, puérperas, acompañantes, vigilantes, admisión, atención al usuario de la EAPB y personal asistencial por área.
  - Cada paquete reúne todas las preguntas para ese grupo y alimenta a la vez los ítems que le corresponden (encabezado «Alimenta: …»).
  - Así se evita volver donde la misma persona.
- **Muestra de historias clínicas en sitio:**
  - panel de cálculo con nivel de confianza, margen de error y tamaño;
  - modo según capacidad del equipo o estadístico;
  - opción de pegar el listado que entregue la entidad;
  - selección sistemática con arranque aleatorio por régimen;
  - número de HC editable.
- **Soporte complementario (capacitación o simulacro).** Se elige antes de evaluar:
  - «No aplicarlo»;
  - «Complemento»: con su propio Cumple / No cumple, que también cuenta;
  - «Reemplazar»: oculta las preguntas de entrevista y muestra solo los elementos de capacitación o simulacro que pide la norma.
- **Atajo «No se ofrece»** para servicios que la entidad no presta.
- **La semilla trae los servicios habilitados del REPS** (ítems IVS-01 y SRV-01) y los resúmenes de SIVIGILA de morbilidad materna extrema y mortalidad perinatal.
- **Dos puntos nuevos:**
  - PRE-01: tamizaje y remisión;
  - IVS-09: método definitivo.
- Todas las preguntas quedan ligadas a un punto, así que ninguna pregunta queda sin peso.
- **Preguntas opcionales** a usuarias y acompañantes. El nombre se registra solo con consentimiento.
- **Textos concretos en «¿Qué pedir?»:**
  - contenido de la dotación;
  - protocolos;
  - notas de «Dónde debe estar» y «Se acepta también».

### Cambiado
- VIG-01I actualizado al protocolo del INS versión 06 (2024): notificación inmediata dentro del primer día, con el ajuste 7 explicado.
- Se quitaron preguntas duplicadas. Una misma respuesta alimenta varios ítems (resultados cruzados).
- «No aplica» por punto, con condiciones. Las preguntas de un punto en «No aplica» se bloquean solas.
- Los ítems que se califican solo con entrevista no muestran botones manuales innecesarios. «No aplica» pasa a «¿Qué pedir?».

---

## [1.12.x] – 2026-12 (fecha por validar)

### Añadido
- **Varios auditores en la misma ruta.** El administrador une varios paquetes cifrados de una misma ruta:
  - panel de conflictos;
  - los informes se bloquean hasta resolverlos;
  - huella SHA-256 de cada paquete;
  - Excel de trazabilidad.
- Fotos obligatorias en DIF-01I y GES-08I (rampas, baños y señalización).
- Aviso de paquete incompleto al pulsar «Terminé: ir a enviar».
- Coordinación entre rutas: lista de tareas que se hacen en conjunto y notas de coordinación.

### Cambiado
- **Rutas secuenciales por áreas:**
  - partición que reduce al mínimo los cruces entre áreas;
  - historias clínicas concentradas en un auditor por grupo;
  - balance de tiempos entre rutas;
  - nota de balance en el administrador.
- Pestañas de vista (Recorrido / Entrevistas / HC / Documentos) y fichas de a quién preguntar.
- Colores ajustados al tema oscuro. Los botones de calificación seleccionados se distinguen con claridad.

---

## [1.9.0 – 1.11.x] – 2026-12 (fechas por validar)

### Añadido
- Integración de la Herramienta IVC RIAMP v8 como segundo apartado, junto a ISABEL, en el aplicador y en el administrador.
- **Modelo de entrevista:**
  - registro de personas;
  - motivo cuando no hubo a quién entrevistar;
  - cálculo automático del punto a partir de las respuestas.
- **Carga de la hoja de información previa,** con revisión de errores de diligenciamiento.
- **Semilla cifrada con PIN** (clave del administrador cifrada dentro de la app).
- **Paquete cifrado de regreso.**
- Versiones sin internet: aplicador instalable y administrador local.
- Filtros por área, por tipo de verificación y por pendientes.

---

## Cómo registrar un cambio

1. Anote el cambio en **[Sin publicar]**, bajo una de estas secciones:
   - Añadido
   - Cambiado
   - Corregido
   - Eliminado
   - Por validar
2. Al entregar, cambie el número de versión en `scripts/build_all.py` (`APPVER`) y pase lo anotado a una sección nueva con esa versión y la fecha.
3. Cree la etiqueta en git, por ejemplo:

   ```
   git tag -a v1.13.1 -m "ISABEL e IVC RIAMP 1.13.1"
   git push origin v1.13.1
   ```

4. No suba al repositorio:
   - semillas;
   - PIN;
   - paquetes de auditores;
   - hojas previas diligenciadas;
   - el administrador sin internet;
   - datos de usuarias.

   Agréguelos al `.gitignore`.
