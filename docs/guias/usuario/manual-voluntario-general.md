---
title: Manual para Voluntario General
icon: lucide/heart-handshake
---

# Manual para Voluntario General

Este manual está dirigido a personas que participan en ABAQ Querétaro como **Voluntarios Generales**, es decir, colaboradores que apoyan en rescates, eventos, pláticas y campañas **sin requisito de horas escolares** («por amor al arte»). Describe, paso a paso y con capturas de pantalla, todas las pantallas disponibles para este perfil: acceso, registro, panel de inicio, gestión de participaciones, registro de vinculaciones, expediente de voluntario, notificaciones y uso desde dispositivos móviles.

!!! note "Convenciones utilizadas en este manual"

    - Los nombres de botones, pestañas y etiquetas aparecen entre comillas exactamente como se muestran en la interfaz.
    - Las cifras y folios que aparecen en las capturas pertenecen a una cuenta de demostración; en su cuenta verá sus propios datos.
    - El **folio de expediente** (formato `VG-AAMMDD-XXXXXX`) identifica de forma única su expediente y se utiliza en comunicaciones con la Coordinación. Las convocatorias y las vinculaciones tienen folios propios que comienzan con `OP-`. La sección 1.1, **Tus folios**, explica cada uno y para qué sirve.

## Índice de capturas de pantalla

Este manual incluye las siguientes capturas de pantalla, en el orden en que aparecen:

| N.º | Archivo | Pantalla | Sección |
|-----|---------|----------|---------|
| 1 | `login.png` | Inicio de sesión en ABAQ | [2.1 Iniciar sesión](#21-iniciar-sesion) |
| 2 | `ss-12-registro-modalidad.png` | Selección de modalidad de colaborador | [3.1 Selección de modalidad](#31-seleccion-de-modalidad) |
| 3 | `vg-01-home-bienvenida.png` | Panel de inicio: bienvenida y métricas | [4.1 Bienvenida y métricas](#41-bienvenida-y-metricas) |
| 4 | `vg-02-home-pendientes-historial.png` | Panel de inicio: actividades pendientes e historial | [4.2 Actividades pendientes e historial](#42-actividades-pendientes-e-historial) |
| 5 | `vg-03-home-graficas.png` | Panel de inicio: gráficas de participación | [4.3 Gráficas de participación](#43-graficas-de-participacion) |
| 6 | `vg-04-participaciones.png` | Mis participaciones: agenda y métricas | [5.1 Encabezado y agenda](#51-encabezado-y-agenda) |
| 7 | `vg-05-participaciones-tarjetas.png` | Mis participaciones: pestañas, búsqueda y filtros | [5.2 Búsqueda, filtros e inscripción](#52-busqueda-filtros-e-inscripcion) |
| 8 | `vg-06-participaciones-inscripcion.png` | Tarjetas de convocatoria e inscripción | [5.2 Búsqueda, filtros e inscripción](#52-busqueda-filtros-e-inscripcion) |
| 9 | `compartido-01-estado-inscrito.png` | Estados de una participación | [5.3 Estados de una participación](#53-estados-de-una-participacion) |
| 10 | `compartido-02-cancelar-asistencia.png` | Modal de cancelación de asistencia | [5.4 Cancelar asistencia](#54-cancelar-asistencia) |
| 11 | `vg-07-modal-vinculacion.png` | Formulario «Registrar vinculación» | [6.1 Formulario de registro](#61-formulario-de-registro) |
| 12 | `vg-08-modal-vinculacion-opcion.png` | Campos dinámicos según el tipo de vinculación | [6.2 Tipos de vinculación y campos dinámicos](#62-tipos-de-vinculacion-y-campos-dinamicos) |
| 13 | `compartido-03-detalle-vinculacion.png` | Seguimiento de una vinculación enviada | [6.4 Envío y seguimiento](#64-envio-y-seguimiento) |
| 14 | `vg-09-perfil.png` | Expediente de voluntario: datos generales | [7.1 Información personal y de contacto](#71-informacion-personal-y-de-contacto) |
| 15 | `vg-10-perfil-documentos.png` | Expediente: semblanza, intereses e inducción | [7.4 Semblanza y preferencias](#74-semblanza-y-preferencias) |
| 16 | `vg-11-perfil-consentimientos.png` | Expediente: consentimientos, canales oficiales e historial de folios | [7.6 Consentimientos y reglamento](#76-consentimientos-y-reglamento) · [7.8 Historial institucional](#78-historial-institucional) |
| 17 | `vg-12-notificaciones.png` | Centro de notificaciones | [8. Notificaciones](#8-notificaciones) |
| 18 | `movil-01-home.png` | Panel de inicio en dispositivo móvil | [9. Uso desde dispositivos móviles](#9-uso-desde-dispositivos-moviles) |
| 19 | `movil-02-menu.png` | Menú de navegación en dispositivo móvil | [9. Uso desde dispositivos móviles](#9-uso-desde-dispositivos-moviles) |

## 1. Acerca de la plataforma

ABAQ es la plataforma institucional de gestión de voluntariado de ABAQ Querétaro. Permite inscribirse a convocatorias de actividades, registrar vinculaciones (adopciones, pláticas, campañas, difusión, recaudaciones, entre otras) y dar seguimiento a cada participación.

Como **Voluntario General**, su participación no está sujeta a un conteo de horas curriculares: el sistema registra sus actividades y validaciones para reconocer su labor comunitaria y, cuando corresponda, emitir la acreditación de impacto correspondiente. Todas las participaciones requieren la validación de la Coordinación de Voluntariado.

### 1.1 Tus folios

Un **folio** es un código único que identifica un registro dentro de ABAQ. Es la referencia más segura para localizar información o para comunicarse con la Coordinación, porque evita confusiones entre personas o actividades con nombres parecidos. Como Voluntario General, estos son los folios que le incumben:

| Folio | Formato de ejemplo | Qué identifica | Dónde lo ve | Para qué lo usa |
|-------|--------------------|----------------|-------------|-----------------|
| **Folio de expediente** | `VG-AAMMDD-XXXXXX` | Su expediente de Voluntariado General. Se asigna al registrarse y no cambia. | Pantalla de expediente recibido al terminar el registro; encabezado de **Inicio** y de **Mi perfil**; campo **Folio de expediente** de **Mi perfil**; tarjeta de identificación del formulario **Registrar vinculación**; tabla **Historial** de **Mi perfil**. | Con su correo, la plataforma consulta el estatus de su solicitud mientras la Coordinación la revisa. Indíquelo en todo trámite o mensaje a la Coordinación. |
| **Folio de convocatoria** (apoyo) | `OP-EVE-AAMMDD-XXXXXX` | Una convocatoria publicada por ABAQ. Es **el mismo para todas las personas inscritas**. En una serie de fechas, cada fecha tiene su propio folio. | Tarjetas de **Mis participaciones** y de su agenda, pestaña **Mi historial** y tabla **Historial** de **Mi perfil**. | Identificar la convocatoria en la que se inscribió o participó, buscarla en **Mis participaciones** y referirla ante la Coordinación. |
| **Folio de vinculación** | `OP-` + tipo + `-AAMMDD-XXXXXX`; por ejemplo, `OP-ADO-…` | Una vinculación que usted registró. Cada vinculación tiene el suyo. | Tarjetas de **Mis participaciones**, pestaña **Mi historial**, tabla **Historial** de **Mi perfil** y notificaciones de validación. | Dar seguimiento a la vinculación y referirla ante la Coordinación, que la revisa con este folio. |

El segmento `AAMMDD` indica la fecha (año, mes y día con dos dígitos cada uno). En el folio de vinculación, las tres letras después de `OP-` indican el tipo de vinculación:

| Código | Tipo de vinculación |
|--------|---------------------|
| `IDE` | Placas de identificación |
| `STE` | Esterilización individual |
| `CAM` | Campaña de esterilización a bajo costo |
| `ADO` | Adopción de animal de compañía |
| `MOD` | Coordinar módulo de adopción |
| `TLK` | Plática de bienestar animal |
| `MED` | Difusión en medios |
| `SOC` | Publicación en redes sociales |
| `DON` | Recaudación de fondos o donación en especie |
| `ADM` | Apoyo administrativo |

!!! info "Folios de 6 y de 4 caracteres hexadecimales"

    Los folios nuevos terminan en un **código de 6 caracteres hexadecimales** (`0–9` y `A–F`). Los folios emitidos anteriormente terminan en **4 caracteres hexadecimales** y siguen siendo válidos: no necesita hacer ningún trámite para actualizarlos. Por eso, en las capturas de este manual puede ver ambos formatos.

!!! tip "Cómo usar los folios"

    - Use el botón de copia (⧉) que aparece junto al folio para llevarlo al portapapeles y evitar errores al transcribirlo.
    - En **Mis participaciones**, el buscador acepta el folio para localizar una convocatoria o una vinculación (sección 5.2); en el **Historial** de **Mi perfil** puede consultar todos los folios de su expediente (sección 7.8).
    - Al escribir a la Coordinación, indique primero su **folio de expediente** y, si el asunto se refiere a una convocatoria o vinculación concreta, agregue su folio `OP-…`.

### 1.2 Apoyos y vinculaciones

La plataforma distingue dos formas de colaborar con ABAQ. Conocer la diferencia le permite registrar cada actividad en el lugar correcto:

| | **Apoyo** | **Vinculación** |
|---|-----------|-----------------|
| **Qué es** | Poner su tiempo y sus manos en una **convocatoria publicada por ABAQ**. | **Conseguir para ABAQ una oportunidad** conforme al reglamento. |
| **Ejemplos** | Asistir a una limpieza de refugio, a un paseo, a una jornada de vacunación o a un módulo de adopción que ABAQ convocó. | Conseguir que alguien esterilice a su perro o gato con ABAQ; conseguir el lugar y el acuerdo para dar una plática; conseguir el médico y la campaña de esterilización a bajo costo dentro del presupuesto. |
| **Cómo se registra** | Inscribiéndose a la convocatoria con **Inscribirme** (sección 5.2). La Coordinación pasa lista y valida su asistencia. | Con el botón **Registrar vinculación**, adjuntando su comprobante en PDF (sección 6). La Coordinación revisa la evidencia y la valida. |

Como Voluntario General, ni los apoyos ni las vinculaciones acumulan horas: la plataforma registra cada participación validada para reconocer su labor comunitaria.

!!! note "Los apoyos no se registran como vinculación"

    Si solo asistió a una convocatoria publicada por ABAQ, no use **Registrar vinculación**: su participación ya queda registrada al inscribirse y se valida cuando la Coordinación pasa lista.

## 2. Acceso a la plataforma

### 2.1 Iniciar sesión

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** el formulario de acceso con correo, contraseña y la verificación anti-bot.

    **Cuándo cambia:**

    - Al iniciar sesión, la plataforma abre la pantalla que corresponde al estado de su expediente:
    - **En revisión** o **No aprobado**: la pantalla del expediente (sección 3.7). No puede entrar al resto de la plataforma.
    - **Aprobado**, la primera vez: la pantalla de expediente aprobado. Hasta que pulse **Ingresar a la Plataforma ABAQ**, cada inicio de sesión regresa ahí.
    - **Activo** (ya ingresó antes): el **Panel de inicio** (capítulo 4).
    - **Inactivo**: el **Panel de inicio** en modo de consulta. Puede revisar lo que ya hizo, pero no inscribirse a convocatorias ni registrar vinculaciones.

Para ingresar al portal, diríjase a la página de acceso de ABAQ y complete el formulario de inicio de sesión:

![Formulario de inicio de sesión de ABAQ con correo electrónico, contraseña y verificación de seguridad](attachments/login.png)

1. **Correo electrónico**: ingrese el correo personal con el que registró su cuenta de voluntariado.
2. **Contraseña**: escriba su clave de acceso. El ícono del ojo permite mostrar u ocultar el texto.
3. **Verificación de seguridad**: complete la casilla **Verify you are human** de Cloudflare Turnstile, que protege el portal contra accesos automatizados.
4. Pulse el botón **Iniciar sesión en ABAQ**.

Si aún no dispone de una cuenta, pulse el enlace **¿Nuevo voluntario? Crear cuenta en ABAQ** y continúe con la sección 3 de este manual.

Al iniciar sesión correctamente, el sistema lo dirige al panel de inicio del voluntario (sección 4). La barra de navegación superior muestra las secciones **Inicio**, **Mis participaciones** y **Mi perfil**, junto con la campana de notificaciones y el botón **Cerrar sesión**. La sesión permanece activa mediante cookie segura (`HttpOnly`) con expiración por inactividad de **8 horas** y vigencia máxima de **7 días**.

### 2.2 Recuperación de contraseña olvidada

Si olvidó su contraseña, en la pantalla de inicio de sesión (`/auth/login`) pulse el enlace **¿Olvidaste tu contraseña?**:

1. El sistema abre la pantalla **Recuperar contraseña** (`/auth/forgot-password`).
2. Ingrese su **Correo electrónico** registrado y complete la verificación **Verify you are human** (Cloudflare Turnstile).
3. Pulse **Enviar enlace de recuperación**. Si el correo corresponde a una cuenta activa, recibirá un mensaje con un enlace de restablecimiento válido por **30 minutos** (máximo 3 solicitudes por hora).
4. Al abrir el enlace recibido (`/auth/reset-password?token=...`), escriba y confirme su **Nueva contraseña** (mínimo 8 caracteres). Al guardar, el servidor actualiza la credencial y revoca las sesiones abiertas en otros dispositivos.

## 3. Registro de una nueva cuenta y onboarding

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** la selección de modalidad, la creación de credenciales y las cuatro fases del expediente (Perfil, Inducción, Sobre mí y Documentos y consentimientos), con su avance.

    **Cuándo cambia:**

    - Las fases solo se abren después de elegir la modalidad y capturar correo y contraseña; si intenta entrar directo a una fase, la plataforma lo regresa al registro.
    - Cada fase deja pasar a la siguiente cuando todos sus datos obligatorios son válidos.
    - Al enviar la fase 4 se abre la pantalla del expediente (sección 3.7).

El registro se realiza una sola vez y consta de una pantalla inicial de credenciales seguida de **cuatro fases** guiadas: perfil, inducción, «sobre mí» y documentos. Cada fase guarda en el almacenamiento local del navegador los datos del formulario a medida que avanza (etiqueta **Guardado**); sin embargo, **por seguridad la contraseña no se almacena en el navegador (`localStorage`)**, por lo que si recarga o cierra la pestaña durante las Fases 1 a 4 el guardián de seguridad (`OnboardingGuard`) lo redirigirá a `/auth/signup` para volver a ingresar su correo y contraseña antes de continuar con los datos ya capturados.

!!! note "Dos niveles de revisión"
    El **formulario** revisa sus datos mientras los escribe y le impide avanzar si falta un campo obligatorio o si un dato tiene un formato incorrecto. Al finalizar, el **servidor** vuelve a validar la información, la limpia y confirma la creación del expediente. El servidor es la autoridad final: por eso, aunque el formulario le permita continuar, un dato inválido detectado en el servidor puede impedir el alta. La sección 3.8 resume las reglas de captura.

### 3.1 Selección de modalidad

La primera pantalla del registro pregunta **¿Cómo te gustaría colaborar?**

![Selección de modalidad entre Estudiante de Universidad Servicio Social y Voluntario General](attachments/ss-12-registro-modalidad.png)

Seleccione la opción **Voluntario General (Por amor al arte)**, indicada para quienes participan en rescates, eventos, pláticas y campañas **sin requisito de horas escolares**. Si ya tiene una cuenta registrada, pulse **Iniciar sesión**.

### 3.2 Creación de credenciales

A continuación, la plataforma solicita las credenciales de acceso de la cuenta:

1. Verifique que la modalidad elegida sea **Voluntariado General**; si no lo es, pulse **Cambiar tipo** para regresar a la selección anterior.
2. **Correo electrónico personal** (obligatorio): registre el correo con el que desea recibir avisos y acceder al sistema.
3. **Contraseña** (obligatoria): mínimo 8 caracteres. El contador muestra el avance (por ejemplo, «0/8 caracteres mín.»). Use el botón **Mostrar** u **Ocultar** para revisar lo que escribe.
4. **Confirmar Contraseña**: repita la contraseña; debe coincidir exactamente con la anterior.
5. Pulse **Continuar a Fase 1**.

| Campo | Regla que aplica la pantalla | Qué ocurre si no cumple |
|-------|-----------------------------|--------------------------|
| **Correo electrónico** | Obligatorio, con formato `usuario@dominio` y máximo 254 caracteres. | Muestra un mensaje en rojo y no permite continuar. |
| **Contraseña** | Obligatoria, mínimo 8 caracteres. | Indica cuántos caracteres faltan. |
| **Confirmar Contraseña** | Obligatoria e idéntica a la contraseña. | Indica que no coincide con la contraseña. |

Al pulsar **Continuar a Fase 1**, el servidor comprueba el correo y la contraseña antes de abrir el formulario. Si el correo ya tiene una cuenta activa, un expediente con historial o un bloqueo temporal, la plataforma muestra un mensaje genérico: «No es posible continuar el registro con este correo. Si ya tienes cuenta, inicia sesión o comunícate con la Coordinación.». Por seguridad, el sistema no revela cuál de esos casos ocurrió.

!!! note "Correo y contraseña en la Fase 1"
    La Fase 1 vuelve a mostrar el correo y la contraseña para que confirme que son correctos. Si los modifica ahí, esos serán los datos definitivos de la cuenta. El correo personal es el de acceso y el de avisos; si más adelante necesita cambiarlo, comuníquese con la Coordinación.

### 3.3 Fase 1 · Perfil

La Fase 1, titulada **Perfil y Formación**, se organiza en cuatro subsecciones: **01 Creación de cuenta**, **02 Datos personales**, **03 Formación y Nivel de Estudios** y **04 Presencia en redes sociales (Opcional)**. La barra superior muestra el avance de las cuatro fases del registro, y el menú lateral izquierdo permite desplazarse entre subsecciones. En cada subsección, la etiqueta **Guardando** cambia a **Guardado** cuando la información se conserva.

#### 01 · Creación de cuenta

Confirme el **correo electrónico personal** y la **contraseña**. El correo debe tener un formato válido y no superar los 254 caracteres; la contraseña, al menos 8. La pantalla permite mostrar u ocultar la contraseña. Si cambia estos datos en esta fase, se usarán los que aquí queden registrados al crear la cuenta.

#### 02 · Datos personales

Capture los datos de identidad y contacto:

| Campo | Obligatorio | Regla |
|-------|-------------|-------|
| **Nombre(s)** | Sí | Entre 2 y 80 caracteres. Solo letras (con acentos y ñ), espacios, apóstrofos, guiones y puntos. |
| **Apellido Paterno** | Sí | Mismas reglas que el nombre. |
| **Apellido Materno** | No | Si se captura, se aplican las mismas reglas. |
| **Fecha de nacimiento** | Sí | Debe ser una fecha real entre 1900 y 2100. Puede escribir solo los números (DD/MM/AAAA) o elegirla en el calendario. |
| **Teléfono celular principal** | Sí | Exactamente 10 dígitos. La pantalla da formato mientras escribe y acepta el prefijo `+52`, que se descarta. |
| **Número con WhatsApp** | Condicional | Si no marca la casilla **Este número telefónico cuenta con WhatsApp activo**, debe capturar un número de WhatsApp de 10 dígitos. Si la marca, se usa el teléfono principal. |
| **Segundo número de contacto** | Condicional | Si marca la casilla **¿Deseas registrar un segundo número telefónico de contacto o emergencia?**, debe capturar 10 dígitos. |

A diferencia de Servicio Social, el onboarding de Voluntario General **no solicita CURP ni matrícula**: estos datos no forman parte de este perfil.

#### 03 · Formación y Nivel de Estudios

La plataforma invita a compartir su trayectoria educativa: «Puedes registrar tus estudios de preparatoria, universidad, maestrías o doctorados». La formación se captura por bloques, uno por cada estudio:

| Campo | Obligatorio | Regla |
|-------|-------------|-------|
| **Nivel de estudios** | No | Preparatoria / Bachillerato, Técnico / Carrera Técnica, Universidad / Licenciatura / Ingeniería, Especialidad, Maestría, Doctorado o Posdoctorado. |
| **Institución educativa** | Sí, en el formulario | Nombre de la escuela o universidad (por ejemplo, UAQ, ITQ, UNAM o Tec de Monterrey). |
| **Carrera, programa o especialidad** | Sí, en el formulario | Nombre del programa cursado (por ejemplo, Licenciatura en Administración). |
| **Estado de los estudios** | No | Graduado / Titulado / Concluido, En curso o Pasante / En proceso de titulación. |

El primer bloque aparece como **Estudio #1**. Con el botón **+ Agregar otra universidad, maestría o doctorado** puede añadir más bloques; el botón **Eliminar** desaparece cuando solo queda uno. Al final se solicita la **Ocupación o actividad actual** (opcional), por ejemplo «Profesionista independiente, Diseñador, Veterinario».

!!! note "Formación académica en el formulario"
    El formulario exige la institución y la carrera o programa de cada estudio, pero el servidor no vuelve a validar esos campos: los guarda tal como se envían. Revise que la información coincida con sus documentos antes de continuar. El expediente tampoco solicita una **fecha de inicio de voluntariado**: el servidor asigna la fecha del registro al crear la cuenta.

#### 04 · Redes sociales (opcional)

Puede registrar sus perfiles de **Facebook**, **Instagram**, **TikTok**, **X (Twitter)**, **YouTube** y **LinkedIn**. Cada campo admite hasta 100 caracteres y puede contener el nombre de usuario o la dirección del perfil. No se exige un formato especial; la Coordinación las consulta para tareas de difusión.

Al terminar, pulse **Guardar y continuar a Fase 02**. Si hay campos obligatorios vacíos o con formato incorrecto, el botón muestra **Faltan N requisitos** y la pantalla lo lleva al primer campo por corregir. El botón **Volver al registro** regresa a la pantalla de credenciales.

### 3.4 Fase 2 · Inducción

La Fase 2 comprende los **Módulos de Inducción ABAQ**: seis temas formativos de bienestar animal, cada uno con **tres reflexiones de aprendizaje** que se responden por escrito.

| Módulo | Material | Duración |
|--------|----------|----------|
| **1. Conociendo ABAQ** | Página web y seis redes oficiales | Sin temporizador |
| **2. Plática de Bienestar Animal ABAQ** | Presentación en Canva | Sin temporizador |
| **3. Arquetipos de marca** | Video en YouTube | 22:32 |
| **4. Entrenamiento DISC** | Video en YouTube | 2:32 |
| **5. Entrenamiento Generaciones** | Video en YouTube | 6:58 |
| **6. La neurociencia de las emociones (Marian Rojas Estapé)** | Video en YouTube | 8:00 (fragmento seleccionado con temporizador de 480 s que inicia en el minuto 9:44 del video completo de 54:55) |

En el **módulo 1** debe abrir los seis canales oficiales: **Página Web**, **Facebook**, **Instagram**, **LinkedIn**, **TikTok** y **Twitter / X**. Cada enlace se marca con **✓ Visitada**; después marque la casilla **He visitado la web y seguido las redes oficiales de ABAQ.**

En los **módulos 3 a 6**, el botón del video inicia un temporizador que muestra **Viendo video · faltan mm:ss**. La casilla de certificación no se puede marcar hasta que el contador llega a cero. El tiempo se conserva si cierra sesión y vuelve después.

Para validar cada módulo, marque la casilla **Certifico haber visto y comprendido este módulo** y responda las tres reflexiones de aprendizaje:

1. **¿Qué me gustó?**
2. **¿Qué considero lo más importante?**
3. **¿Qué puede mejorar?**

Son **18 respuestas en total**. Cada una debe ser propia, completa y redactada con sus palabras. El formulario no le permite avanzar si falta alguna casilla, algún video por completar o alguna reflexión.

!!! note "Validación de la Fase 2"
    Esta fase se valida en el formulario. El servidor guarda sus respuestas en el expediente, pero no las califica ni vuelve a exigir los videos: la evaluación del contenido corresponde a la Coordinación.

!!! warning "Declaración bajo protesta de comprensión"

    Marcar cada casilla certifica formalmente haber revisado el contenido del módulo de inicio a fin. La evaluación se realiza con base en el texto escrito de sus reflexiones: respuestas vagas, genéricas o redactadas con inteligencia artificial provocarán la **cancelación inmediata del registro**, debiendo registrarse nuevamente para rehacer el formulario desde el inicio.

### 3.5 Fase 3 · Sobre mí

En esta fase la plataforma recopila información complementaria para su expediente. El índice de navegación lateral divide la captura en cuatro apartados (**01 · Semblanza y Biografía**, **02 · Talentos y Experiencia**, **03 · Motivación Principal** y **04 · Prioridad de Actividades**), agrupados visualmente en el formulario en dos bloques (`<fieldset>`): **01 · Semblanza y Habilidades** y **02 · Prioridad de Actividades Institucionales**.

#### 01 · Semblanza y Habilidades

| Campo | Obligatorio | Regla |
|-------|-------------|-------|
| **Semblanza personal / Biografía** | Sí | Texto libre. El servidor admite hasta 2000 caracteres. |
| **Áreas de interés principal en ABAQ** | Sí | Texto libre. Los botones de **Sugerencias rápidas** agregan temas con un clic. |
| **Principales talentos y habilidades** | Sí | Texto libre. |
| **Experiencia previa con animales de compañía** | No | Lista de opciones: experiencia actual, experiencia pasada o sin experiencia. |
| **Talentos y conocimientos que deseas compartir con ABAQ** | Sí | Texto libre. |
| **Detalles de tu experiencia con animales de compañía / rescates** | No | Texto libre. |
| **Motivación principal para sumarse a ABAQ** | Sí | Texto libre. |

#### 02 · Prioridad de Actividades Institucionales

La plataforma muestra **11 actividades institucionales** precargadas. Puede cambiar su orden con las flechas de cada tarjeta para indicar cuáles prefiere. Esta priorización **no bloquea el avance** y se guarda junto con el resto de la fase.

!!! note "Validación de la Fase 3"
    El formulario exige la semblanza, las áreas de interés, los talentos, los aportes y la motivación. El servidor valida la semblanza (máximo 2000 caracteres) y guarda los demás textos tal como se envían; la valoración de su contenido corresponde a la Coordinación.

Al terminar, pulse **Guardar y continuar a Fase 04**. Si falta algún campo obligatorio, el botón muestra **Faltan N requisitos** y lo lleva al campo correspondiente.

### 3.6 Fase 4 · Documentos y consentimientos

La Fase 4 finaliza el expediente con la carga de documentos y la aceptación de la normativa institucional. Se organiza en **01 · Enlaces a Documentos en la Nube**, **02 · Consentimiento Legal y Firma Digital** y **03 · Confirmación**.

#### 01 · Enlaces a documentos en la nube

La plataforma solicita dos documentos en formato **PDF**:

| Documento | Obligatorio | Formato |
|-----------|-------------|---------|
| **Identificación oficial vigente (INE o escolar)** | Sí | PDF de máximo 10 MB. |
| **Currículum Vitae o Ficha de Presentación** | Sí | PDF de máximo 10 MB. |

Use el botón **Adjuntar .PDF** de cada documento. El modal permite arrastrar el archivo o seleccionarlo con **Examinar archivo .PDF**; solo acepta archivos PDF y rechaza los que superan los 10 MB con los mensajes **Solo se permiten documentos en formato .PDF.** o **El archivo supera el límite de 10 MB.** Cuando el archivo queda listo, la tarjeta muestra el nombre y los botones **Cambiar** y **Eliminar**.

!!! note "Enlaces de Google Drive o OneDrive"
    La sección recuerda que, si comparte enlaces de Google Drive o OneDrive, deben tener acceso de lectura público o institucional permanente. Antes de guardarlos, ábralos en una ventana de incógnito para confirmar que cualquier revisor de ABAQ puede verlos sin solicitar permisos. Los archivos cargados con **Adjuntar .PDF** quedan resguardados directamente en el bucket institucional.

#### 02 · Consentimiento legal y firma digital

Además de los documentos, debe cargar el **Reglamento Firmado a Mano (Obligatorio .PDF)**:

1. Descargue el reglamento con el enlace **Descargar Reglamento Oficial (.pdf)**.
2. Imprímalo y fírmelo autógrafamente.
3. Escanee o fotografíe el documento y guárdelo como PDF de máximo 10 MB.
4. Cárguelo con el botón **Cargar archivo .PDF**. También puede usar **Cambiar** o **Eliminar** mientras no envíe el expediente.
5. Marque las tres casillas obligatorias:
    - **He leído y acepto el Aviso de Privacidad y Manejo de Datos**.
    - **He leído y acepto el Reglamento**.
    - **He leído y acepto los Términos y Condiciones de la Plataforma**.

Los enlaces **Leer aviso ↗**, **Leer reglamento ↗** y **Leer términos ↗** abren cada documento antes de aceptarlo.

#### 03 · Confirmación y envío

Complete la verificación **Verify you are human** y pulse **Finalizar y crear cuenta en ABAQ**. El botón muestra **Creando expediente...** mientras se procesa y **¡Expediente enviado!** cuando termina.

Si falta algún requisito, el botón muestra **Faltan N requisitos** y la pantalla lo lleva al primer campo por corregir. Al enviar, la plataforma vuelve a revisar las Fases 1 a 3 y, si alguna quedó incompleta, lo regresa a esa fase. Si el servidor rechaza el alta, aparece un aviso en la parte superior; la causa más común es que el correo ya esté registrado.

!!! note "Validación de la Fase 4"
    El formulario exige los dos documentos, el reglamento firmado y las tres aceptaciones; el modal solo permite PDF de hasta 10 MB. El servidor **no vuelve a abrir los PDF ni revalida las casillas**: su función es resguardar los archivos y registrar las aceptaciones. La revisión documental la realiza la Coordinación. Si el reglamento firmado llega correctamente, el servidor lo marca como aceptado en el expediente.

### 3.7 Aprobación del expediente

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** el estado de su expediente con su folio institucional, sus datos de registro y, según el estado, los documentos disponibles o las observaciones de la Coordinación.

    **Cuándo cambia:**

    - **En revisión**: la pantalla se actualiza sola cada 30 segundos mientras la tenga abierta y a la vista; también puede pulsar el botón para comprobar cambios.
    - **Aprobado**: la pantalla cambia a «¡Felicidades! Tu cuenta ha sido activada», con su **Constancia de participación en plática** para descargar y el botón **Ingresar a la Plataforma ABAQ**. Al pulsarlo pasa al **Panel de inicio** y esta pantalla ya no vuelve a aparecer al iniciar sesión.
    - **No aprobado**: la pantalla cambia a «Solicitud no aprobada» con las observaciones; para corregir, regístrese de nuevo con el mismo correo y contraseña.

Al enviar el formulario, la plataforma muestra la pantalla **¡Felicidades! Expediente recibido con éxito**, con el estado **En revisión por la coordinación**. Ahí puede consultar y copiar su **folio institucional** (botón **Copiar**), el nombre y correo registrados, la fecha de emisión del expediente y el tiempo de llenado.

La Coordinación revisa los datos y documentos en **24 a 48 horas hábiles**, en estricto orden de registro. Cuando la solicitud se acepta, recibirá un correo y la pantalla se actualizará para permitir la descarga de la **Constancia de participación en plática** y el ingreso a la plataforma.

Una vez aprobado, podrá:

- Consultar y copiar su **folio institucional**, que lo identifica en todo el sistema.
- Descargar su **Constancia de participación en plática** con el botón **Constancia**.
- Leer el mensaje de bienvenida de la Coordinación.
- Ingresar con el botón **Ingresar a la Plataforma ABAQ**.

!!! note "Sin conteo de horas curriculares"
    El expediente de Voluntariado General no incluye horas requeridas, horas acreditadas ni constancia de término, porque su participación no está sujeta a un requisito escolar. La Coordinación reconoce su labor mediante las validaciones y acreditaciones de impacto que correspondan.

!!! warning "Si el expediente no se aprueba"
    La pantalla muestra **Solicitud no aprobada** y, cuando existen, las **Observaciones de la Coordinación para Corrección**. Para reingresar el expediente corregido, regístrese de nuevo con **el mismo correo y la misma contraseña**; puede elegir otra modalidad si se equivocó, pero el expediente anterior se reemplaza. Si el correo queda bloqueado por intentos fallidos o por historial, la plataforma muestra el mensaje genérico descrito en la sección 3.2.

### 3.8 Reglas de captura del formulario

El formulario revisa cada dato mientras lo escribe y no le permite avanzar mientras haya un error. Esta tabla resume las reglas principales de Voluntario General:

| Dato | Regla |
|------|-------|
| **Correo electrónico** | Formato `usuario@dominio`, máximo 254 caracteres; se guarda en minúsculas. |
| **Contraseña** | Mínimo 8 caracteres. |
| **Nombre(s) y apellidos** | Entre 2 y 80 caracteres por campo; solo letras, espacios, apóstrofos, guiones y puntos. |
| **Fecha de nacimiento** | Fecha real entre 1900 y 2100. |
| **Teléfonos** | Exactamente 10 dígitos; se acepta `+52` y se descarta. |
| **Institución y carrera por estudio** | Obligatorias en cada bloque de formación. |
| **Nivel y estado de estudios** | Opcionales; se eligen de una lista. |
| **Ocupación o actividad actual** | Hasta 150 caracteres. |
| **Fecha de inicio de voluntariado** | La plataforma la asigna al crear el expediente; no se pregunta. |
| **CURP y matrícula** | No forman parte del perfil de Voluntario General. |
| **Redes sociales** | Hasta 100 caracteres por red. |
| **Semblanza** | Obligatoria; hasta 2000 caracteres. |
| **Documentos** | PDF de máximo 10 MB. |
| **Consentimientos** | Tres aceptaciones obligatorias. |
| **Verificación anti-bot** | Debe completarse antes de enviar el registro. |

La Coordinación compara el expediente con sus documentos, por lo que debe capturar todos los datos completos y correctos.

Al guardar, la plataforma también **normaliza** lo que recibe: elimina espacios sobrantes, convierte el correo a minúsculas, descarta el prefijo `+52` de los teléfonos y recorta los textos. Si un dato no es válido, el alta se detiene y la plataforma muestra el motivo en la parte superior del formulario.

## 4. Panel de inicio

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** las métricas de su participación, sus datos de perfil, las **actividades pendientes**, el **historial de actividades** y las gráficas.

    **Cuándo cambia:**

    - Una actividad aparece en **Actividades pendientes** mientras está **Inscrito** o con **Asistencia** registrada.
    - Pasa a **Historial de actividades** cuando la Coordinación la **valida** o la marca como **No asistió**.

La sección **Inicio** concentra el resumen de su participación institucional: métricas de estado, actividades pendientes, historial y gráficas.

### 4.1 Bienvenida y métricas

![Panel de inicio del voluntario general con saludo, métricas de participaciones y estado de cuenta](attachments/vg-01-home-bienvenida.png)

El encabezado del panel, identificado como **PANEL DE VOLUNTARIO GENERAL**, muestra el saludo con su nombre y su folio institucional, y las siguientes métricas:

| Métrica | Descripción |
|---------|-------------|
| **Participaciones validadas** | Total de participaciones aprobadas y acreditadas. |
| **Participaciones en revisión** | Total de participaciones en proceso de validación por la Coordinación. |
| **Estatus de cuenta** | Estado de su cuenta en la plataforma (por ejemplo, **Activo**). |
| **Actividades registradas** | Total de actividades asignadas. |
| **Actividades pendientes** | Actividades por participar. |
| **Actividades concluidas** | Historial de participación. |

A diferencia del panel de Servicio Social, este panel no muestra conteo de horas: el seguimiento se basa en participaciones y estado de cuenta.

Debajo del encabezado, la tarjeta **Información del voluntario** resume sus datos de perfil: folio institucional, nombre completo, CURP (que muestra `N/A` por defecto dado que el onboarding de Voluntario General no la solicita, salvo que la Coordinación la capture manualmente en el expediente), ocupación o profesión, correo electrónico, teléfono de contacto, fecha de registro y fecha de nacimiento.

### 4.2 Actividades pendientes e historial

![Sección de seguimiento con actividades pendientes e historial de actividades](attachments/vg-02-home-pendientes-historial.png)

- **Actividades pendientes**: actividades en las que está registrado o marcó su asistencia para validación. Mientras no existan registros se muestra el aviso **No tienes actividades pendientes**.
- **Historial de actividades**: actividades finalizadas o registradas como no asistidas. Mientras no existan registros se muestra el aviso **Aún no tienes historial**.

### 4.3 Gráficas de participación

![Gráficas de participación en actividades: donut de actividades concluidas contra pendientes y línea de acumulación](attachments/vg-03-home-graficas.png)

Al final del panel se presentan dos gráficas:

- **Participación en actividades**: gráfica de dona que compara las actividades concluidas (azul) contra las pendientes (naranja).
- **Participación en el tiempo**: gráfica de línea con el histórico cronológico de actividades comunitarias acumuladas desde su registro.

## 5. Mis participaciones

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** su agenda de las próximas dos semanas y la lista de participaciones en dos pestañas: **Para inscribirme y recientes** y **Mi historial**.

    **Cuándo cambia:**

    - La agenda cambia cada lunes: siempre muestra la semana en curso y la siguiente.
    - Las participaciones pasan de una pestaña a otra según su fecha y su estado (sección 5.2).

La sección **Mis participaciones** es el centro de gestión de sus convocatorias y vinculaciones.

### 5.1 Encabezado y agenda

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** las convocatorias en las que está inscrito y sus vinculaciones (excepto las rechazadas) que caen en la semana en curso o en la siguiente, en los bloques **ESTA SEMANA** y **PRÓXIMA SEMANA**. La primera tarjeta lleva la marca **Tu siguiente actividad**.

    **Cuándo cambia:**

    - Cada lunes la ventana avanza una semana: lo de la semana anterior sale de la agenda y queda en la lista.
    - Si cancela su asistencia o la Coordinación rechaza una vinculación, deja de aparecer en la agenda.
    - Si no hay nada en esas dos semanas, la agenda muestra el mensaje de agenda vacía.

![Mis participaciones del voluntario general con métricas y agenda de próximas dos semanas](attachments/vg-04-participaciones.png)

El encabezado ofrece:

- Los botones **Ver actividades para inscribirme** y **Registrar vinculación**.
- Las píldoras de resumen: **participaciones en total**, **próximas en mi agenda**, **en revisión** y **validadas**. A diferencia del perfil de Servicio Social, no existe la píldora de horas acumuladas.
- **Tu agenda de participación**: muestra únicamente lo que ocurre en una ventana de **14 días**: desde el lunes a las 00:00 de la semana en curso hasta el domingo a las 23:59 de la semana siguiente, organizada en los bloques **ESTA SEMANA** y **PRÓXIMA SEMANA**. Incluye:
    - Convocatorias a las que se inscribió, ya sea **Inscrito**, con **Asistencia** o **Validada**.
    - Vinculaciones **En revisión** o **Validada** (las rechazadas no se muestran).

    Dentro de la ventana también aparecen los días de la semana en curso que ya pasaron, para conservar la visibilidad de lo realizado esta semana. Cada tarjeta indica la fecha, el horario, el botón **Agregar al calendario**, el folio `OP-…`, la categoría y las acciones **Ver detalles**, **Ver asistentes** y **Cancelar asistencia**.

    Si no tiene nada en esos 14 días, la agenda **no muestra registros antiguos**: aparece vacía con el mensaje **«No hay nada que hacer en tu agenda por ahora»** y el contador **0 en tu agenda**. Sus participaciones anteriores se consultan en **Mi historial**.

    ![Agenda de participación vacía con el mensaje No hay nada que hacer en tu agenda por ahora](attachments/ss-04b-agenda-vacia.png)

### 5.2 Búsqueda, filtros e inscripción

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** la lista de convocatorias y vinculaciones como tarjetas, con buscador, filtros (**Todas**, **Convocatorias**, **Vinculaciones**) y orden.

    **Cuándo cambia:**

    - **Para inscribirme y recientes** muestra las convocatorias abiertas, sus convocatorias de los últimos 7 días y las que aún esperan validación (estado **Inscrito** o **Asistencia**), además de sus vinculaciones en revisión o de los últimos 7 días.
    - Una participación pasa a **Mi historial** cuando han transcurrido **más de 7 días** desde su fecha. Si una convocatoria aún no se valida, se sigue mostrando también en **Para inscribirme y recientes** hasta que la Coordinación la valide.
    - Al inscribirse, la tarjeta cambia de **Convocatoria abierta** a **Inscrito** y aparece en su agenda si cae en las próximas dos semanas.
    - Con la cuenta **inactiva** ya no aparecen convocatorias abiertas: solo lo que usted ya realizó o registró.

![Lista de participaciones con pestañas, buscador y filtros por tipo](attachments/vg-05-participaciones-tarjetas.png)

Bajo la agenda se encuentran las dos pestañas de la lista de participaciones:

- **Para inscribirme y recientes**: convocatorias abiertas y vinculaciones recientes.
- **Mi historial**: participaciones de semanas anteriores.

La lista dispone de:

- **Buscador**: «Buscar por nombre de actividad, lugar, opción o folio…».
- **Filtros**: **Todas**, **Convocatorias** y **Vinculaciones**, con contador de resultados.
- **Ordenar por**: por ejemplo, **Más recientes primero**.

![Tarjetas de convocatorias abiertas con botón Inscribirme y vinculación validada](attachments/vg-06-participaciones-inscripcion.png)

Cada tarjeta de convocatoria abierta muestra el folio, la etiqueta de estado (por ejemplo, **Convocatoria abierta**), la forma de apoyo (por ejemplo, **APOYO EN LIMPIEZA DE REFUGIO**), la fecha, el horario, los inscritos y el cupo. El botón verde **Inscribirme** registra su participación de inmediato. A diferencia del perfil de Servicio Social, las tarjetas de convocatoria del Voluntario General no muestran el valor en horas de la actividad.

!!! note "Estados que impiden inscribirse"

    Si la convocatoria ya no admite registros, el sistema lo indica en el propio botón: **Cuenta inactiva** cuando su expediente no está activo, o **Lugares agotados** cuando el cupo se ha llenado. El botón **Volver a inscribirme** aparece en convocatorias en las que canceló su asistencia previamente y que aún admiten lugares.

### 5.3 Estados de una participación

![Tarjeta de una vinculación enviada con la barra de avance de enviada a validada](attachments/compartido-01-estado-inscrito.png)

Cada participación muestra una barra de avance con su etapa actual:

| Tipo | Pipeline de estados |
|------|---------------------|
| **Convocatorias** | 1. **Inscrito** → 2. **Asistencia** (o **No asistió**) → 3. **Validada** |
| **Vinculaciones** | 1. **Enviada** → 2. **En revisión** → 3. **Validada** (o **Rechazada**) |

Las vinculaciones muestran además la nota registrada para la Coordinación («Tu nota para la Coordinación: …») y el botón **Cancelar envío**, disponible mientras la solicitud no ha sido validada. En convocatorias inscritas, el botón **Cancelar asistencia** libera su lugar. La captura de esta sección ilustra una vinculación en revisión, con la etapa **2. En revisión** activa.

### 5.4 Cancelar asistencia

![Modal de confirmación ¿Cancelar asistencia? con botones Volver y Cancelar asistencia](attachments/compartido-02-cancelar-asistencia.png)

Al pulsar **Cancelar asistencia**, la plataforma solicita confirmación con el mensaje **¿Cancelar asistencia?**, advirtiendo que podrá volver a inscribirse más adelante si aún hay lugares disponibles. Pulse **Volver** para desistir o **Cancelar asistencia** para confirmar la operación.

### 5.5 Formas de apoyo de una convocatoria

Cada convocatoria pertenece a una de las **9 formas de apoyo** del reglamento, que aparece como etiqueta en su tarjeta (por ejemplo, **APOYO EN LIMPIEZA DE REFUGIO**):

- Apoyo en campaña de esterilización
- Apoyo en jornada de vacunación, desparasitación e identificación
- Apoyo en paseo de refugio
- Apoyo en limpieza de refugio
- Apoyo en módulo de adopción
- Apoyo en plática de bienestar animal
- Apoyo en difusión, marchas y redes sociales
- Apoyo administrativo, logística y acopio
- Otro apoyo en actividad ABAQ

La forma de apoyo le indica qué tipo de actividad realizará. Para los estudiantes de Servicio Social también define cuántas horas acredita la convocatoria; en su perfil de Voluntario General no se calculan horas.

!!! info "Cambios de fecha u horario"

    Si la Coordinación cambia la fecha o el horario de una convocatoria a la que usted está inscrito y su asistencia aún no se ha validado, su inscripción se ajusta automáticamente a la nueva fecha. Revise su agenda con regularidad.

La vista de tablero semanal (**Kanban**) es exclusiva de la Coordinación: en su cuenta, **Mis participaciones** se muestra siempre como lista.

## 6. Registro de vinculaciones

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** el formulario para registrar una vinculación: tipo, fecha, evidencia y nota para la Coordinación.

    **Cuándo cambia:**

    - Los campos cambian según el **tipo de vinculación** elegido (sección 6.2).
    - Al enviarla, la vinculación aparece en **Mis participaciones** como **Enviada** y después **En revisión**, hasta que la Coordinación la valida o la rechaza.
    - Con la cuenta inactiva no es posible registrar vinculaciones.

Una **vinculación** consiste en **conseguir para ABAQ una oportunidad** conforme al reglamento: por ejemplo, que alguien esterilice a su perro o gato, el lugar y el acuerdo para dar una plática, una adopción, la colocación de placas, la difusión en medios o una recaudación. Las vinculaciones se registran con su comprobante en formato `.PDF` y quedan acreditadas únicamente tras la revisión de la Coordinación. Los **apoyos** en convocatorias publicadas por ABAQ no se registran aquí (véase la sección 1.2).

### 6.1 Formulario de registro

![Modal Registrar vinculación del voluntario general con proceso de verificación institucional](attachments/vg-07-modal-vinculacion.png)

Abra el formulario con el botón **Registrar vinculación** (disponible en el encabezado de **Mis participaciones** y en el menú móvil). El formulario incluye:

1. **¿Vinculación o apoyo?**: recuadro que recuerda la diferencia entre ambos conceptos. Si lo que hizo fue asistir a una convocatoria, cierre el formulario e inscríbase a la convocatoria.
2. **Proceso de verificación institucional**: aviso de que el registro no se acredita de forma automática; al enviarlo, la Coordinación de Voluntariado revisará su evidencia para verificarla y emitir su acreditación oficial.
3. **Identificación del expediente**: la tarjeta verde confirma su expediente y su folio, con la leyenda «Voluntario General — Registro de labor social comunitaria».
4. **Tipo de vinculación conseguida**: lista de tipos de vinculación (sección 6.2).
5. Los campos propios del tipo elegido.
6. **Documento comprobante (.PDF)**: área para arrastrar y soltar el archivo. Debe ser un documento oficial en formato `.PDF` de máximo 10 MB que respalde la vinculación.
7. **Nota para la Coordinación (opcional)**: descripción breve de la oportunidad que consiguió.
8. Los botones **Cancelar** y **Enviar a revisión de Coordinación**.

!!! note "Sin cálculo de horas"

    A diferencia del formulario de Servicio Social, el formulario de Voluntario General **no muestra el recuadro «Cálculo Oficial de Horas»** ni las reglas de acreditación, ya que este perfil no acumula horas. La Coordinación registra la acreditación de su labor comunitaria al validar la evidencia.

!!! tip "Adjunte siempre su comprobante"

    El comprobante es la evidencia con la que la Coordinación valida su vinculación. Una vinculación sin comprobante, o con un comprobante ilegible, puede ser rechazada.

### 6.2 Tipos de vinculación y campos dinámicos

![Modal Registrar vinculación con la opción de apoyo administrativo y campo de fecha de la actividad](attachments/vg-08-modal-vinculacion-opcion.png)

El campo **Tipo de vinculación conseguida** ofrece las siguientes opciones. Su numeración sigue la del reglamento (el número 1 corresponde a los apoyos en convocatorias, que no se registran en este formulario):

- **2. Vinculación · Placas de identificación**
- **3. Vinculación · Esterilización (individual o campaña a bajo costo)**
- **4. Vinculación · Adopción de animal de compañía**
- **5. Vinculación · Coordinar módulo de adopción**
- **6. Vinculación · Plática de bienestar animal**
- **7. Vinculación · Difusión en medios**
- **8. Publicación en redes sociales**
- **9. Recaudación de fondos o donación en especie**
- **10. Apoyo administrativo**

Al elegir un tipo, el formulario despliega los campos que le corresponden. Por ejemplo, **10. Apoyo administrativo** solicita la **Fecha de la actividad**. La fecha no puede ser futura.

### 6.3 Vinculación de esterilización

Al elegir **3. Vinculación · Esterilización (individual o campaña a bajo costo)**, aparece el campo obligatorio **Modalidad de vinculación de esterilización** con dos opciones:

| Modalidad | Cuándo se usa | Campos |
|-----------|---------------|--------|
| **1. Esterilización individual de perro o gato (inscripción con ABAQ · 10 h por animal)** | Consiguió que alguien inscribiera con ABAQ a su perro o gato para esterilizarlo. | **Fecha de la esterilización** (obligatoria) y **Perros o gatos esterilizados** (opcional en su perfil). |
| **2. Campaña a bajo costo (mín. 60 perros/gatos + instalaciones · 100 h)** | Consiguió y coordinó una campaña a bajo costo en escuelas, empresas o colonias. | **Fecha de la campaña** (obligatoria) y **Perros y gatos inscritos**. |

Las horas que mencionan las opciones (10 h por animal y 100 h por campaña) aplican únicamente a los estudiantes de Servicio Social. En su perfil de Voluntario General, la vinculación de esterilización **no acumula horas**: queda registrada y validada como parte de su labor comunitaria.

### 6.4 Envío y seguimiento

![Detalle de una vinculación enviada con fecha registrada, horas solicitadas y comprobante descargable](attachments/compartido-03-detalle-vinculacion.png)

Al enviar el formulario, la vinculación recibe su folio `OP-…` y queda en el estado **1. Enviada**; pasa a **2. En revisión** mientras la Coordinación verifica la evidencia. Desde la tarjeta expandida (**Ocultar detalles**) podrá consultar:

- **Forma de participar**: tipo de vinculación registrada.
- **Fecha registrada**.
- **Comprobante adjunto**: botón **DESCARGAR DOCUMENTO (.PDF)** para recuperar su comprobante.

Cuando la Coordinación aprueba la vinculación, el estado pasa a **3. Validada** y la participación queda acreditada en su expediente; si la rechaza, verá el estado **Rechazada** con la posibilidad de corregir y volver a enviar.

## 7. Mi perfil

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** su expediente completo en este orden: información personal y de contacto (con contraseña y sesiones), formación académica, redes sociales, módulos de inducción, semblanza y preferencias, documentos del expediente, consentimientos y reglamento, e historial institucional.

    **Cuándo cambia:**

    - Las secciones editables cambian a modo de edición con el botón **Editar información** y regresan a la vista normal al pulsar **Guardar cambios** o **Cancelar**.
    - Los documentos institucionales aparecen en la sección de documentos en cuanto la Coordinación los emite.

La sección **Mi perfil** presenta el expediente institucional del voluntario. Se organiza en **nueve bloques**: información personal y de contacto, contraseña y sesiones, formación académica, documentos, semblanza y preferencias, módulos de inducción, consentimientos, canales oficiales e historial de folios.

### 7.1 Información personal y de contacto

![Expediente de voluntario general con estatus, métricas de registro e información personal](attachments/vg-09-perfil.png)

El encabezado del expediente, identificado como **MI EXPEDIENTE DE VOLUNTARIO · VOLUNTARIO GENERAL**, muestra:

- Su nombre y **folio institucional**.
- **Estatus** de la cuenta (por ejemplo, **Activo**) y el resultado de la última revisión (**Expediente aprobado «Documentación completa.»**).
- **Fecha de aceptación** con la validación oficial de ABAQ y, cuando corresponde, **fecha de término**.
- **Participaciones individuales**, **actividades grupales** y **total registrado**.

La tarjeta **Información personal y de contacto** reúne los datos del expediente:

| Dato | ¿Se puede editar? | Observaciones |
|------|-------------------|---------------|
| **Folio de expediente** | No | Identificador institucional (por ejemplo, `VG-260818-A1B2C3`; los registros históricos previos muestran 4 caracteres hexadecimales). |
| **Nombre completo** | No | Proviene del registro. |
| **Correo electrónico** | No | Es el correo de acceso y de avisos. |
| **Teléfono** | **Sí** | Debe tener exactamente 10 dígitos. |
| **¿Tiene WhatsApp?** y **número de WhatsApp** | No | Provienen del registro. |
| **CURP** | No | No se solicita en Voluntariado General; se muestra **No registrada**. |
| **Ocupación / profesión** | No | Capturada en la Fase 1. |
| **Fecha de nacimiento** | No | Proviene del registro. |
| **Fecha de inicio de voluntariado** | No | Se asigna automáticamente al crear el expediente. |
| **Fecha de término** | No | Aparece cuando corresponde. |
| **¿Cómo te enteraste de ABAQ?** | No | Valor predeterminado **Portal ABAQ**; no se pregunta en el onboarding. |
| **Contacto secundario** | No | Teléfono alterno registrado en la Fase 1. |

Para actualizar el teléfono, pulse **Modificar datos**. La tarjeta habilita el campo con validación en línea: si no tiene 10 dígitos, aparece un mensaje en rojo y **Guardar cambios** se deshabilita. **Cancelar** restaura el valor anterior. Al guardar, el servidor revalida el número y confirma **Información de contacto actualizada correctamente.**

!!! note "Datos que solo corrige la Coordinación"
    El nombre, el correo, la ocupación, la formación académica y las fechas del expediente no se editan desde **Mi perfil**. Si detecta un error, comuníquese con la Coordinación e indique su folio institucional.

### 7.1.1 Contraseña y sesiones

Debajo de la información de contacto se encuentra el bloque **Contraseña y sesiones**, que agrupa dos controles de seguridad de la cuenta:

1. **Cambiar contraseña** (`<app-change-password-form>`): permite actualizar su contraseña actual capturando la **Contraseña actual**, la **Nueva contraseña** (mínimo 8 caracteres) y **Confirmar nueva contraseña**. Al guardar (`PATCH /auth/change-password`), el servidor verifica la clave vigente, actualiza la credencial y revoca las demás sesiones activas.
2. **Cerrar sesión en todos los dispositivos** (`<app-logout-everywhere>`): botón que invalida de inmediato todas las sesiones activas de su cuenta en cualquier navegador o teléfono (`POST /auth/logout-all`) y lo redirige a la pantalla de inicio de sesión.

### 7.2 Formación académica

La sección **Formación — Historial académico** muestra los grados registrados en la Fase 1 en una tabla con las columnas **Nivel**, **Institución**, **Título / Carrera** y **Estatus** del estudio.

La información es de solo lectura. Si no hay grados registrados, aparece el aviso **No hay grados académicos adicionales registrados.** Para corregir un grado, acuda a la Coordinación.

### 7.3 Documentos del expediente

La sección **Expediente digital — Documentación Oficial** organiza los documentos del alta institucional:

- **Identificación oficial (INE)**: PDF cargado durante el registro. Si existe, muestra **✓ Documento PDF guardado** y el botón **Descargar PDF ↓**; si no, **Documento pendiente de carga**.
- **Currículum Vitae (CV) o semblanza**: PDF cargado durante el registro, con el mismo comportamiento.
- **Constancia de participación en plática**: se emite cuando la cuenta está activa y se descarga con **Ver y descargar constancia**. Mientras la Coordinación no acepta el expediente, muestra **Se emite cuando la coordinación acepta el expediente.**

El expediente de Voluntariado General **no incluye Constancia de Término** ni documentos de control de horas. Los archivos son de solo lectura; si detecta un error o falta un documento, comuníquese con la Coordinación.

### 7.4 Semblanza y preferencias

![Expediente con semblanza, intereses y actividades de interés seleccionadas](attachments/vg-10-perfil-documentos.png)

La sección **Sobre mí — Perfil y preferencias** muestra la información vocacional capturada en la Fase 3:

- **Semblanza / bio personal**: es el único campo editable de este bloque. Pulse **Modificar datos**, escriba el texto y guarde con **Guardar cambios**. El servidor admite hasta **2000 caracteres**; si supera el límite, muestra un error y no guarda.
- **Intereses**, **talentos y habilidades**, **aportes esperados a ABAQ**, **experiencia con animales de compañía** y **motivación institucional**: son de solo lectura y provienen del onboarding.
- **Actividades de interés seleccionadas**: lista numerada con el orden de prioridad que eligió en la Fase 3. No se edita desde aquí.

### 7.5 Módulos de inducción

La sección **Inducción — Módulos de inducción** muestra las respuestas de los seis módulos formativos, organizadas por módulo. Para cada uno se presentan las tres preguntas:

- **Lo que más llamó mi atención**.
- **Lo que considero más importante**.
- **Sugerencia de mejora / innovación**.

Si aún no hay respuestas, aparece el aviso **No hay reflexiones de inducción registradas en el expediente.** La información es de solo lectura.

### 7.6 Consentimientos y reglamento

![Consentimientos y reglamento con descarga del PDF, aviso de privacidad y términos y condiciones](attachments/vg-11-perfil-consentimientos.png)

La sección **Reglamento y normativa — Consentimientos y reglamento** reúne los documentos que formalizan su participación:

- **Reglamento**: abre el documento oficial y permite **Descargar PDF** de la versión firmada a mano.
- **Aviso de Privacidad y Manejo de Datos**: describe el tratamiento confidencial y la protección de sus datos.
- **Términos y Condiciones de la Plataforma**: formalizan el uso del sistema.

Cada tarjeta muestra una marca de validación. Los documentos son de solo lectura; si necesita una copia, descárguela desde aquí.

### 7.7 Canales oficiales y redes sociales

La sección **Comunidad y redes — Canales oficiales y difusión** muestra las cuentas de **Facebook**, **Instagram**, **TikTok**, **X (Twitter)**, **YouTube** y **LinkedIn** registradas en el onboarding. Si no hay cuenta, muestra **Sin cuenta**, **Sin canal** o **Sin perfil**, según la red.

Pulse **Modificar datos** para actualizar los usuarios. Cada campo admite hasta **100 caracteres**; si supera el límite, aparece un mensaje en rojo y **Guardar cambios** se deshabilita. **Cancelar** restaura los valores anteriores. Al guardar, el servidor revalida la longitud y confirma la actualización.

### 7.8 Historial institucional

La sección **Trazabilidad institucional — Historial** presenta la tabla de folios únicos asignados a su expediente, actividades grupales y participaciones individuales, con las columnas **Folio**, **Concepto**, **Detalle**, **Estado** y **Fecha**. El encabezado indica el número total de folios y la tabla se pagina.

Cada folio (por ejemplo, su folio de expediente `VG-…`, el folio `OP-EVE-…` de una convocatoria o el folio `OP-ADO-…` de una vinculación de adopción) puede copiarse para referencias ante la Coordinación. La sección 1.1 explica cada tipo de folio. Si no hay registros, se muestra **Sin registros en tu historial**.

## 8. Notificaciones

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** el contador de avisos no leídos en la campana y, al abrirla, la lista de avisos.

    **Cuándo cambia:**

    - Un aviso deja de contarse como no leído al abrirlo o al marcar todos como leídos.

![Centro de notificaciones con avisos de vinculación aprobada, inasistencia registrada y participación validada](attachments/vg-12-notificaciones.png)

El ícono de campana de la barra de navegación abre el **Centro de Notificaciones ABAQ**, que es el menú de notificaciones. Es un panel lateral con:

- El **contador de no leídas**, junto al título **Notificaciones**.
- Un **buscador** de notificaciones.
- Los **filtros** **Todas**, **No leídas**, **Convocatorias**, **Vinculaciones** y **Mi voluntariado**.
- La acción **Marcar todas como leídas**.

### Tipos de aviso

MiPortal le avisa por dos canales:

- **Sistema**: el aviso aparece en el **menú de notificaciones**, que se abre con el ícono de campana. Ahí se queda hasta que usted lo borre.
- **Correo**: el aviso llega a la dirección registrada en su cuenta. Ese correo no aparece en el menú de notificaciones.

Algunos avisos llegan por los dos canales.

### Avisos que recibe

| Aviso | Cuándo llega | Sistema (menú de notificaciones) | Correo | Filtro del menú |
|---|---|---|---|---|
| **¡Bienvenida(o) a ABAQ!** | La Coordinación aprueba su expediente. | Sí | Sí, con enlace a su constancia | Mi voluntariado |
| **Tu expediente requiere correcciones** | La Coordinación le devuelve el expediente con observaciones. | Sí | Sí | Mi voluntariado |
| **Tu participación en ABAQ fue dada de baja** | La Coordinación registra su baja. | Sí | Sí | Mi voluntariado |
| **Nueva convocatoria** | La Coordinación publica una convocatoria. | Sí | No | Convocatorias |
| **Nueva serie de convocatorias** | La Coordinación publica una convocatoria que se repite. Recibe un solo aviso por toda la serie. | Sí | No | Convocatorias |
| **Tu participación en … fue validada / Se registró tu inasistencia** | La Coordinación cierra una convocatoria en la que usted se inscribió. | Sí | No | Convocatorias |
| **Tu semana en ABAQ** | Resumen semanal, el domingo (o el lunes). | Sí | Sí, cuando hay cupo de envío; si no lo hay, solo aparece en el menú | Convocatorias |
| **La Coordinación registró una vinculación tuya** | La Coordinación registra una vinculación a su nombre. | Sí | No | Vinculaciones |
| **Tu vinculación fue aprobada / no fue aprobada** | La Coordinación revisa su vinculación. | Sí | No | Vinculaciones |
| **Restablece tu contraseña** | Usted solicita recuperar su contraseña. | No | Sí | — |
| **Tu contraseña de ABAQ cambió** | Su contraseña se modifica. | No | Sí | — |

!!! note "Solicitudes que usted envía"

    Cuando usted solicita una vinculación, el aviso le llega a la Coordinación, no a usted. Usted recibe un aviso cuando la Coordinación la aprueba o la rechaza.

!!! tip "Revise su carpeta de correo no deseado"

    Los correos llegan con el remitente **ABAQ Querétaro**. Si no los ve en su bandeja de entrada, revise la carpeta de correo no deseado y marque el remitente como seguro.

## 9. Uso desde dispositivos móviles

!!! abstract "Qué muestra esta vista"

    **Qué muestra:** las mismas pantallas, acomodadas para pantalla angosta.

    **Cuándo cambia:**

    - En pantallas de menos de 992 px de ancho, la barra superior se convierte en un menú de pantalla completa que se abre con el botón de menú.
    - Las tablas con muchas columnas se muestran como tarjetas en celular y tableta (1024 px o menos), con una línea «etiqueta: valor» por dato.

La plataforma es responsiva y adapta todas sus secciones a pantallas de teléfonos y tabletas.

![Panel de inicio del voluntario general en dispositivo móvil con tarjetas de métricas apiladas](attachments/movil-01-home.png)

En pantallas móviles, la barra de navegación se simplifica al logotipo de ABAQ, la campana de notificaciones y el botón de menú. El panel de inicio presenta las métricas (participaciones validadas, en revisión, estatus de cuenta, actividades registradas, pendientes y concluidas) en tarjetas apiladas.

![Menú de navegación móvil con acciones más requeridas, vistas más utilizadas y secciones del sistema](attachments/movil-02-menu.png)

El botón de menú despliega la navegación completa, organizada en:

- **Acciones más requeridas**: **Inscribirme a Actividades** (actividades abiertas) y **Registrar Vinculación** (solicitud con evidencia).
- **Vistas más utilizadas**: accesos directos al **Panel de Voluntario** y a las convocatorias disponibles.
- **Mi Voluntariado**: **Panel General de Participación**, **Mis participaciones** y **Mi Perfil y Registro**.
- El botón **Cerrar sesión**.

## 10. Diferencias respecto al Servicio Social

Como referencia rápida, estas son las características propias del perfil de **Voluntario General** en comparación con el Voluntario de Servicio Social:

| Funcionalidad | Voluntario General | Servicio Social |
|---------------|--------------------|-----------------|
| Horas reglamentarias | Sin conteo de horas | Meta de **480 h** con métricas de horas acreditadas, pendientes y progreso |
| Registro | Correo personal, formación académica modular y ocupación | Correo institucional obligatorio y datos académicos (escuela, carrera, semestre, matrícula, CURP) |
| Panel de inicio | Métricas de estado de cuenta y gráficas «Participación en actividades» | Métricas de horas y gráficas «Progreso de servicio social» |
| Convocatorias | Tarjetas sin valor en horas | Tarjetas con las horas que suma la actividad |
| Vinculación | Sin recuadro de cálculo de horas; la esterilización no acumula horas | Recuadro **Cálculo Oficial de Horas** con reglas de acreditación (10 h por animal; 100 h por campaña que cumple requisitos) |
| Folios | Expediente `VG-…`, convocatorias y vinculaciones | Además, folios de sus cartas de inicio y de término |
| Perfil editable | Teléfono, semblanza y redes sociales | Correo personal, teléfono, semblanza y redes sociales |
| Documentos | Constancia | Constancia, carta de inicio y **carta de término** al completar las 480 h |

## 11. Recomendaciones finales

1. **Mantenga sus datos de contacto actualizados**: el teléfono con WhatsApp y el correo registrado son los canales de comunicación de la Coordinación.
2. **Registre cada cosa en su lugar**: inscríbase a las convocatorias para sus apoyos y use **Registrar vinculación** solo cuando haya conseguido una oportunidad para ABAQ.
3. **Adjunte comprobantes claros**: una vinculación sin evidencia válida puede ser rechazada por la Coordinación; descargue siempre su comprobante desde el historial.
4. **Dé seguimiento a sus estados**: revise periódicamente la barra de avance de cada participación para detectar rechazos o solicitudes de corrección.
5. **Consulte el reglamento**: conserve a la mano el reglamento firmado y los términos aceptados, disponibles en **Mi perfil**.
6. **Participe en las convocatorias abiertas**: revise la agenda de **Mis participaciones** para no perder las actividades de las próximas dos semanas.

Para dudas sobre su expediente, utilice el canal **Soporte / Coordinación** disponible en la plataforma o comuníquese directamente con la Coordinación de Voluntariado ABAQ Querétaro.

## 12. Guía rápida: buscar, filtrar y ordenar

En las listas encontrará hasta tres herramientas para llegar rápido a lo que necesita. Funcionan como ordenar papeles sobre un escritorio:

| Herramienta | Para qué sirve | Cómo se usa |
|---|---|---|
| 🔎 **Buscar** | Encontrar algo que ya conoce. | Escriba una palabra, una parte de un nombre o un folio. La lista se reduce mientras escribe. No importan las mayúsculas. |
| 🏷️ **Filtrar** | Ver solo un grupo. | Pulse un botón, por ejemplo **Vinculaciones**. Lo demás no se borra, solo se oculta. El número junto a cada botón indica cuántos registros tiene ese grupo. |
| ↕️ **Ordenar** | Cambiar qué aparece primero. | Elija una opción en **Ordenar por**. No oculta nada; solo acomoda la lista. |

Las tres herramientas se combinan: puede buscar un nombre, filtrar un grupo y ordenar el resultado al mismo tiempo. Para volver a ver todo, borre el texto del buscador y pulse **Todas** o **Todos**.

!!! tip "¿No aparece lo que busca?"

    Casi siempre hay un filtro activo o texto en el buscador. Borre el buscador, pulse **Todas** o **Todos** y vuelva a intentarlo.

### Qué encontrará en cada pantalla

| Pantalla | Puede buscar por | Filtros: qué muestra cada uno | Ordenar por |
|---|---|---|---|
| **Mis participaciones** | Nombre de la actividad, lugar, opción o folio. | **Todas**: todo junto. **Convocatorias**: las actividades a las que se inscribe. **Vinculaciones**: las oportunidades que usted consiguió para ABAQ. | **Más recientes primero**. **Más antiguas primero**. **Por estado (por revisar primero)**: arriba lo que todavía espera la revisión de la Coordinación. |
| **Notificaciones (campana)** | El texto del aviso. | **Todas**. **No leídas**: solo lo nuevo. **Convocatorias**. **Vinculaciones**. **Mi voluntariado**: avisos sobre su expediente y su programa. | Siempre de lo más nuevo a lo más antiguo, agrupado por día. |

### Ejemplos de uso diario

- ¿Qué me falta que me aprueben? En **Mis participaciones**, elija **Ordenar por → Por estado (por revisar primero)**.
- ¿Dónde quedó mi vinculación? Pulse el filtro **Vinculaciones** o escriba su folio en el buscador.
- ¿Qué avisos no he visto? Abra la campana y pulse **No leídas**.
