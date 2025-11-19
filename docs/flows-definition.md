# Documento de Flujos Funcionales – PuntoHack MVP Pro

## 0. Introducción

Este documento describe, de forma narrativa y detallada, los **flujos funcionales** de los principales actores del sistema PuntoHack en su MVP Pro:

- Participante (Hacker)
- Juez
- Organizador / Admin
- Sponsor / Empresa

Cada flujo está alineado con:

- El **modelo de dominio** (Hackathon, Team, Submission, Criterion, Score, Organization, Sponsorship, Challenge, etc.).
- La **arquitectura técnica** basada en Next.js (App Router, RSC-first), Prisma + PostgreSQL (Supabase), Clerk, Supabase Realtime, Zod, RBAC y Sentry.
- Los **diagramas de flujo visuales** que se han definido previamente.

El objetivo es que este documento sirva como:

- Guía funcional para diseño de UI/UX.
- Referencia clara para backend y frontend.
- Base para QA / pruebas E2E.

---

## 1. Flujo de Participante (Hacker)

### 1.1 Autenticación y carga de perfil

1. El usuario accede a la aplicación y se inicia el flujo “Inicio participante”.
2. El sistema evalúa `¿Está autenticado?`:
    - Si **no**:
        - Es redirigido a la pantalla de login (Clerk).
        - Introduce sus credenciales (email/password, social login, etc.).
        - En caso de error (credenciales inválidas, cuenta bloqueada, etc.), se muestra un mensaje de error y se le permite reintentar.
    - Si **sí**:
        - Se continúa con la carga de datos internos.
3. Una vez Clerk confirma la sesión, el backend intenta **cargar o crear un `Profile`** interno asociado al `userId` de Clerk:
    - Si no existe `Profile`, se crea con rol por defecto `PARTICIPANT`.
    - Si ocurre un error de DB, se notifica un error de perfil y se impide continuar.
4. Tras obtener un `Profile` válido, el sistema pide al usuario **completar su perfil** (si faltan datos clave):
    - Campos típicos: nombre, stack tecnológico, rol preferido (frontend, backend, data, etc.).
    - La validación se realiza con Zod, y los datos se persisten con Prisma.
    - Los errores de validación se muestran al usuario; errores de DB se registran y se devuelven como mensaje genérico.
5. Cuando el perfil está correcto, el participante es redirigido al **dashboard** (/dashboard).

### 1.2 Dashboard y exploración de hackathones

1. En `/dashboard`, se consulta a la base de datos la lista de **hackathones disponibles**, típicamente:
    - Hackathones en estado `REGISTRATION`, `RUNNING` o aquellos en los que ya participa o ha participado.
2. Si ocurre un error al cargar hackathones, se muestra un mensaje de error y se puede reintentar la operación.
3. En la UI se muestra una **lista de hackathones** con información clave:
    - Nombre, descripción breve.
    - Fechas clave.
    - Estado actual (registro, corriendo, en evaluación, finalizado).
    - Posibles etiquetas de sponsors destacados, challenges, etc.
4. El usuario puede:
    - No seleccionar ningún hackathon (pantalla idle, espera interacción).
    - Seleccionar un hackathon concreto para ver el detalle.

### 1.3 Detalle de hackathon y validación de estado

1. Al seleccionar un hackathon, el usuario es llevado a `/hackathons/:id`.
2. El backend carga:
    - Datos del hackathon (nombre, descripción, fechas, estado).
    - Información básica de sponsors asociados (logos, nombres).
    - Challenges relevantes asociados a sponsors.
3. Si ocurre un error de carga, se muestra un mensaje y se puede volver a la lista de hackathones.
4. Una vez cargados los datos, se renderiza la vista con:
    - Regla del juego, fechas, estado.
    - Sponsors y sus tiers.
    - Challenges disponibles para los participantes.
5. El sistema evalúa si el **estado permite participación activa**:
    - Si el estado es, por ejemplo, `DRAFT`, `FINISHED` o la ventana de registro ha cerrado:
        - El usuario no puede registrarse ni crear equipos.
        - Se le presenta una opción para ir directamente al **leaderboard en modo solo lectura**.
    - Si el estado está en `REGISTRATION` o `RUNNING`:
        - Se habilitan las acciones de registro y gestión de equipo.

### 1.4 Registro del participante en el hackathon

1. El sistema verifica si el `Profile` del usuario ya tiene una relación de participación con ese hackathon:
    - Si **no** está registrado:
        - Se ejecuta la acción de “Registrar participante en hackathon”.
        - Esto crea una relación en DB (por ejemplo, `HackathonParticipant` o similar).
        - En caso de error (constraint, problemas de DB), se muestra un mensaje de error y se permite reintentar.
    - Si **sí** está registrado:
        - Se continúa a la siguiente etapa.

### 1.5 Gestión de equipos

1. Una vez registrado en el hackathon, el sistema comprueba si el participante **ya pertenece a un equipo** en ese hackathon:
    - Esto se resuelve por DB con algo tipo `TeamMember` + `Team.hackathonId`.
2. Si el usuario **no tiene equipo**:
    - Se le muestra una decisión: **crear equipo o unirse a uno existente**.
    - **Crear equipo**:
        - El usuario ve un formulario donde define nombre y descripción del equipo.
        - Se validan los datos con Zod (por ejemplo, nombre mínimo de caracteres).
        - Si es válido, se crea el `Team` y un `TeamMember` con el usuario como miembro.
        - En caso de error de DB, se muestra mensaje y se permite reintentar.
    - **Unirse a equipo**:
        - El usuario introduce un **código de invitación** de equipo.
        - Se valida: que el equipo exista, que pertenezca al mismo hackathon, que el estado del hackathon permita unirse, que no se haya superado el límite de miembros.
        - Si es válido, se crea un `TeamMember`.
        - Si falla (código inválido, equipo lleno, etc.), se muestra el error e invita a reintentar.
3. Si el usuario **ya tiene equipo**:
    - Es redirigido directamente a la página del equipo `/teams/:id`.
4. En la página de equipo, el participante puede:
    - Ver la información del equipo y la lista de miembros.
    - Copiar el código de invitación para compartirlo con otros participantes.

### 1.6 Ventanas de tiempo y estado para submissions

1. Desde la página de equipo, el sistema revisa el **estado del hackathon**:
    - Si el hackathon **no está en RUNNING**, el participante solo puede ver la información de su submission (si existe) en modo **solo lectura**.
    - Si el hackathon está en `RUNNING`, se habilita el flujo de creación/edición de submissions.
2. El sistema también verifica si el equipo **ya tiene un submission** asociado a ese hackathon:
    - Si no hay submission:
        - Se le muestra la opción de crear un nuevo submission.
    - Si ya existe submission:
        - Se le permite ir a editar el submission existente (si el diseño del MVP lo permite) mientras la ventana de envío esté abierta.

### 1.7 Creación y edición de Submission

1. Al crear o editar un submission, el participante accede a un formulario con:
    - Título del proyecto.
    - Descripción corta o extendida.
    - URL de repositorio (GitHub, GitLab, etc.).
    - URL de demo (si aplica).
    - Links adicionales (documentación, video, etc.).
    - Selección de un **challenge** (opcional o requerido, según configuración del hackathon).
2. Los datos enviados se validan con Zod:
    - Formato de URLs.
    - Longitud mínima de título/descripcion.
    - Pertenencia del usuario al equipo propietario del submission.
3. Una vez superada la validación de datos, el sistema comprueba si el envío está **dentro de la ventana permitida**:
    - Se compara la fecha/hora actual con la configuración del hackathon (p.ej. `hackathon.endsAt` o una ventana específica de submissions).
    - Si el plazo ha expirado, se muestra un mensaje de “Plazo de envío expirado” y se redirige al usuario al equipo o a la vista de hackathon.
4. Si el plazo es válido:
    - Si el equipo **no tiene submission previo**, se crea un nuevo `Submission` en la base de datos.
    - Si el equipo **ya tenía submission**, se actualiza el existente (según el diseño del MVP).
    - Cualquier error de DB se comunica al usuario y se le permite reintentar.
5. Tras crear o actualizar el submission, el usuario es redirigido a `/submission/:id`, donde:
    - Se vuelven a cargar los datos desde DB.
    - Se muestra el detalle del proyecto, su challenge asociado, y la información de equipo.

### 1.8 Leaderboard y Realtime

1. Tanto desde el detalle de hackathon como desde el submission o el equipo, el participante puede acceder al **leaderboard**: `/hackathons/:id/leaderboard`.
2. Al entrar:
    - El sistema consulta el estado actual del leaderboard para ese hackathon (query optimizada, posiblemente agregando Scores por submission).
    - En caso de error, se muestra un mensaje y se detiene el flujo.
3. El leaderboard muestra:
    - Ranking de equipos o submissions.
    - Puntajes totales agregados (según criterios).
    - Información del proyecto y del equipo.
4. En el cliente (navegador), se inicializa un **cliente de Supabase Realtime**:
    - Se suscribe a cambios en la tabla `Score` filtrando por `hackathonId`.
    - Cada vez que se detecta un cambio (insert/update/delete) relevante:
        - Se dispara un re-fetch del leaderboard a través de un endpoint API o acción de servidor.
        - La UI reemplaza los datos actuales con los nuevos, mostrando el cambio de posiciones casi en tiempo real.
5. El usuario puede permanecer en esta pantalla observando el ranking hasta que finalice el evento o decida salir.

---

## 2. Flujo de Juez

### 2.1 Autenticación y rol

1. El juez accede a la aplicación y se dispara el flujo de “Inicio juez”.
2. Se verifica si está autenticado vía Clerk:
    - Si no:
        - Se le redirige a la pantalla de login, donde ingresa sus credenciales.
        - Los errores de login se muestran y permiten reintento.
    - Si sí:
        - Se continúa con la carga de su `Profile`.
3. El backend carga el `Profile` desde la base de datos:
    - Si falla la carga, se muestra un error y el flujo termina.
    - Si carga correctamente, se verifica su **rol**:
        - Debe ser `JUDGE` (u otro rol que incluya capacidades de juez según RBAC).
        - Si el rol no es válido, se muestra un error de “sin permisos de juez” y el flujo termina para el actor juez.

### 2.2 Selección de hackathon a evaluar

1. Un juez con rol válido es enviado a `/judge` (panel de juez).
2. El sistema consulta los **hackathones donde el juez tiene asignación**:
    - Esto puede provenir de una tabla intermedia (p.ej. `HackathonJudge`) o de políticas definidas.
    - Si hay un error de DB, se notifica y se detiene el flujo.
3. El juez ve una lista de hackathones en los que tiene rol de evaluación.
4. Comportamiento:
    - Si no selecciona ninguno, permanece en la pantalla.
    - Si selecciona un hackathon, se activa la carga de submissions asignados.

### 2.3 Carga de submissions asignados

1. Al seleccionar un hackathon, el sistema:
    - Consulta en DB cuáles `Submission` están **asignados a ese juez**:
        - Puede ser “todos los submissions del hackathon” o un subset definido por `JudgeAssignment`.
    - Si ocurre un error, se muestra y se ofrece ir atrás o recargar.
2. Se muestra una **lista de submissions a evaluar** con información mínima:
    - Título del proyecto.
    - Equipo.
    - Challenge asociado.
    - Estado de evaluación (pendiente, parcial, completado).
3. El juez puede:
    - No seleccionar ninguno, permaneciendo en la lista.
    - Seleccionar un submission concreto para evaluarlo.

### 2.4 Detalle del submission a evaluar

1. Al seleccionar un submission, el juez es llevado a `/judge/submissions/:id`.
2. El backend carga:
    - El `Submission` (título, descripción, URLs).
    - El `Team` asociado y sus miembros.
    - El hackathon al que pertenece.
    - La lista de **criterios de evaluación** definidos para ese hackathon.
    - El challenge asociado al submission, si lo hay.
3. Si hay un error al cargar el detalle, se muestra un mensaje y se regresa a la lista de submissions asignados.
4. En la UI, el juez ve:
    - Todo el contexto del proyecto.
    - La lista de criterios (ej. Innovación, Impacto, Ejecución técnica), posiblemente con pesos.

### 2.5 Ingreso de calificaciones

1. El juez inicia un ciclo de evaluación sobre los criterios:
    - Para cada criterio define un valor (ej. entero 0–10) y opcionalmente comentarios adicionales.
2. Los datos introducidos se validan con Zod:
    - Rango de valor permitido.
    - IDs de submission, criterio, juez.
3. Si hay algún error de formato o validación:
    - Se retornan mensajes amigables en el formulario.
    - El juez puede corregir y reenviar.

### 2.6 Verificación de estado del hackathon y permisos

1. Antes de persistir las calificaciones, el backend verifica que el hackathon esté en estado **`JUDGING`**:
    - Si el hackathon ya pasó a `FINISHED` o no está en la ventana de evaluación:
        - Se muestra un mensaje “Ventana de evaluación cerrada”.
        - Se devuelve al juez a la lista de submissions o se bloquean nuevos cambios.
2. Se comprueba también que el juez tenga **permiso para calificar ese submission**:
    - Según las reglas de negocio: el juez debe estar asignado a ese hackathon y, si se modela explícitamente, a ese submission.
    - Si no tiene permisos, se muestra un mensaje “Juez no asignado a este submission” y se retira del flujo de guardado.

### 2.7 Persistencia de Scores y efecto en leaderboard

1. Si el formato de los datos es correcto, el hackathon está en estado de evaluación y el juez tiene permisos:
    - Se ejecuta una operación de **upsert** sobre la tabla `Score`:
        - Si ya existen scores previos de este juez sobre este submission y criterio, se actualizan.
        - Si no existen, se crean nuevas filas.
    - Cualquier error de DB se registra como error al guardar calificaciones y se muestra un mensaje de fallo, permitiendo reintentar.
2. Si el guardado es exitoso:
    - Se muestra una confirmación de “Calificaciones guardadas correctamente”.
    - Se dispara una invalidación de caché o recálculo de leaderboard en backend.
    - A través de Supabase Realtime (Postgres changes en `Score`), las vistas de leaderboard conectadas reciben eventos de actualización y recargan datos.
3. El juez ve una opción de:
    - Volver a la lista de submissions.
    - Finalizar su sesión de evaluación.

---

## 3. Flujo de Organizador / Admin

### 3.1 Autenticación y rol

1. El usuario entra en el flujo de “Inicio organizador”.
2. Se verifica autenticación vía Clerk:
    - En caso de no estar logueado, se envía a login.
    - En caso de error de login, se notifica y se puede reintentar.
3. El backend carga el `Profile`:
    - Si falla, se muestra error y finaliza el flujo.
4. Se revisa el **rol**:
    - Debe ser `ORGANIZER` o `ADMIN`.
    - Si no cumple, el usuario ve un mensaje “No tiene permisos de organizador” y se bloquea el acceso al área de /admin.

### 3.2 Panel de administración y listado de hackathones

1. Un organizador válido es llevado a `/admin`.
2. El sistema consulta la lista de **hackathones existentes**:
    - Puede ser filtrada por permisos o contexto (ej. solo hackathones que administra).
    - Si hay un error de DB, se muestra y el flujo se detiene.
3. La UI muestra una lista con:
    - Nombre del hackathon.
    - Estado (DRAFT, REGISTRATION, RUNNING, JUDGING, FINISHED).
    - Fechas clave.
4. El organizador puede:
    - Crear un nuevo hackathon.
    - Seleccionar uno existente para gestionarlo.

### 3.3 Creación de hackathon

1. Si el organizador selecciona “Crear nuevo”, se dirige a `/admin/hackathons/create`.
2. Se muestra el formulario de creación de hackathon:
    - Nombre, slug.
    - Descripción.
    - Fechas de inicio/fin del evento.
    - Fechas de apertura y cierre de registro.
    - Fechas de inicio y fin de evaluación.
3. Los datos del formulario se validan con Zod:
    - Formato de slug.
    - Consistencia de fechas (por ejemplo, registro abre antes de cerrar, el evento empieza después del cierre de registro, etc.).
4. Si hay errores de validación:
    - Se muestran en el formulario.
5. Si los datos son válidos:
    - Se crea el registro `Hackathon` en DB con estado inicial `DRAFT`.
    - Si ocurre un error de DB, se muestra un mensaje y se permite reintentar.
6. Después de la creación exitosa, el organizador vuelve al listado de hackathones o directamente al detalle del nuevo hackathon según el diseño de UX.

### 3.4 Gestión de un hackathon existente

1. Si el organizador elige un hackathon existente desde la lista:
    - El sistema navega a `/admin/hackathons/:id`.
2. El backend carga:
    - Datos del hackathon.
    - Equipos.
    - Submissions.
    - Criterios.
    - Sponsors y sponsorships asociados.
3. En caso de error de carga, se muestra un mensaje y se regresa a la lista principal.
4. La interfaz presenta **pestañas** principales:
    - Configuración.
    - Criterios.
    - Jueces.
    - Sponsors.
    - Resultados.

### 3.5 Pestaña Configuración

1. En “Configuración”, el organizador puede:
    - Editar descripción y fechas (dependiendo del estado del hackathon).
    - Consultar y cambiar el **estado** del hackathon.
2. Cambio de estado:
    - Se presenta una opción de cambiar a estados válidos: `DRAFT`, `REGISTRATION`, `RUNNING`, `JUDGING`, `FINISHED`.
    - Se aplica una lógica de validación de transición:
        - Por ejemplo, no se puede pasar de `DRAFT` directamente a `JUDGING`.
        - Fechas deben ser coherentes con el nuevo estado (no poner `RUNNING` después de la fecha de fin, etc.).
    - Si la transición es inválida:
        - Se muestra un mensaje de error de transición.
    - Si la transición es válida:
        - Se actualiza el estado del hackathon en DB.

### 3.6 Pestaña Criterios

1. El organizador puede administrar los **criterios de evaluación** del hackathon.
2. El sistema carga la lista de criterios existentes:
    - En caso de error de DB, se muestra error y se devuelve al selector de pestañas.
3. La UI muestra cada criterio con:
    - Nombre.
    - Descripción.
    - Peso (ej. un entero que pueda sumar 100 con los demás).
4. Acciones posibles:
    - Agregar un nuevo criterio.
    - Editar un criterio existente.
    - Eliminar un criterio (si no rompe integridad o según reglas del sistema).
5. Al agregar o editar:
    - Se muestra un formulario con nombre, peso y descripción.
    - Zod valida los datos.
    - Al guardar, se actualiza o crea el registro en DB.
    - Si hay error de validación o DB, se notifica.
6. Al eliminar:
    - Se pide confirmación.
    - Si se confirma, se elimina el criterio siempre que no viole reglas de integridad.
    - Si hay error, se muestra mensaje.

### 3.7 Pestaña Jueces

1. La pestaña de “Jueces” permite:
    - Ver la lista de usuarios con rol `JUDGE`.
    - Asignar jueces al hackathon.
    - (Opcionalmente) Asignar jueces a submissions específicos.
2. El sistema carga la lista de jueces disponibles:
    - Si hay error, se muestra mensaje y se vuelve al menú de pestañas.
3. El organizador puede:
    - Asignar uno o varios jueces a este hackathon (p.ej. creando registros `HackathonJudge`).
    - Cargar la lista de submissions del hackathon para asignarles jueces específicos.
4. Para la asignación por submission:
    - Se cargan los submissions.
    - Se muestra una UI listando submissions y permitiendo asignar jueces.
    - Cualquier error al asignar se muestra como error de asignación.

### 3.8 Pestaña Sponsors

1. En esta pestaña, el organizador trabaja con **organizaciones tipo sponsor**.
2. El sistema consulta la lista de organizaciones marcadas como sponsor:
    - Si ocurre un error, se informa y se vuelve al selector de pestañas.
3. El organizador puede:
    - Ver sponsors disponibles.
    - Configurar o editar relaciones de Sponsorship para el hackathon:
        - Por ejemplo, asignar un sponsor como Gold, Silver, Partner, etc.
4. Se muestra un formulario de Sponsorship:
    - Organización, tier (categoría), notas, etc.
5. Zod valida estos datos.
6. El resultado se guarda en DB:
    - Si hay error, se muestra una notificación.

### 3.9 Pestaña Resultados

1. En la pestaña “Resultados”, el organizador:
    - Consulta el leaderboard actual del hackathon.
    - Ve el ranking de equipos/submissions y sus puntajes agregados.
2. El sistema realiza una consulta especializada para construir el leaderboard:
    - Agregando las puntuaciones por submission y aplicando los pesos de criterios.
    - En caso de error, se muestra mensaje y se regresa a la selección de pestañas.
3. El organizador puede:
    - Ver el leaderboard en pantalla.
    - Opcionalmente, seleccionar opciones de exportación:
        - Por ejemplo, exportar a CSV o JSON.
    - En el MVP, la exportación avanzada puede marcarse como “fuera de alcance” y mostrarse como opción no implementada aún.

---

## 4. Flujo de Sponsor / Empresa

### 4.1 Autenticación y rol de sponsor

1. El sponsor inicia el flujo entrando como usuario a la plataforma.
2. Se verifica la autenticación:
    - Si no está logueado, se le pide iniciar sesión con Clerk.
    - Errores de login se muestran y permiten reintentar.
3. Se carga su `Profile` desde DB:
    - Si falla, se muestra un error y termina el flujo para este rol.
4. Se verifica el rol:
    - Debe tener un rol o vínculo que lo identifique como **SPONSOR** (según las reglas definidas en RBAC).
    - Si no cumple, se muestra un mensaje y se bloquea el acceso a las secciones de sponsor.
5. Una vez validado el rol, se consulta la lista de **organizaciones** de las que es miembro (OrganizationMember):
    - Si no hay ninguna, se indica que el sponsor no tiene organización asociada y normalmente no se le permite avanzar (caso a resolver administrativamente).
    - Si sí tiene una o más organizaciones, debe seleccionar cuál quiere gestionar.

### 4.2 Home de sponsor y overview

1. Al seleccionar una organización, el sponsor entra a `/sponsor`.
2. Aquí ve un overview:
    - Datos de la organización: nombre, logo, descripción, industria.
    - Lista resumida de hackathones en los que la organización es sponsor (Sponsorship).
3. Desde este overview, el sponsor puede navegar a:
    - La sección de hackathones patrocinados.
    - Eventualmente, formularios para editar ciertos datos de la organización (si se permite).

### 4.3 Hackathones patrocinados

1. En `/sponsor/hackathons`, el sistema:
    - Carga todos los hackathones en los que la organización tiene Sponsorship.
    - Muestra errores si no se puede acceder a DB o si ocurre algún fallo.
2. La UI muestra:
    - Nombre del hackathon.
    - Tier de Sponsorship (Gold, Silver, etc.).
    - Estado del hackathon.
3. El sponsor selecciona uno para ver su detalle como sponsor.

### 4.4 Detalle de hackathon como sponsor

1. Al seleccionar un hackathon, el sponsor es enviado a `/sponsor/hackathons/:id`.
2. El backend carga:
    - Datos del hackathon.
    - Información específica de la relación `Sponsorship` (tier, acuerdos).
    - Challenges asociados a esa organización dentro de ese hackathon.
3. En caso de error, se muestra mensaje y se vuelve al listado.
4. La interfaz presenta varias pestañas:
    - Overview.
    - Challenges.
    - Submissions.
    - Shortlist.
    - Leaderboard.

### 4.5 Pestaña Overview

1. La pestaña Overview muestra:
    - Resumen del hackathon.
    - Tier del sponsor.
    - Posibles métricas básicas de participación asociadas a sus challenges (en futuras iteraciones).
2. Es una vista principalmente informativa, sin acciones críticas.

### 4.6 Pestaña Challenges

1. Esta pestaña permite al sponsor **gestionar sus challenges** en el hackathon:
    - Crear nuevos challenges.
    - Editar challenges existentes.
    - Eliminar challenges que ya no aplican (bajo reglas de negocio).
2. El sistema carga la lista de challenges de la organización para ese hackathon:
    - Si hay error, se avisa y se regresa al selector de pestañas.
3. Cada challenge contiene:
    - Título.
    - Descripción.
    - Tags (áreas tecnológicas, industrias).
    - Información opcional sobre premios o criterios preferidos.
4. Acciones:
    - **Agregar challenge**:
        - Se muestra un formulario con los campos anteriores.
        - Se validan datos con Zod.
        - Se guarda en DB.
    - **Editar challenge**:
        - Carga datos actuales en el formulario.
        - Tras validación, actualiza el registro.
    - **Eliminar challenge**:
        - Requiere confirmación.
        - Si se confirma, se intenta eliminar (según reglas: si no tiene submissions asociados o según lo que se defina).
    - Errores de validación o DB se muestran como mensajes claros.

### 4.7 Pestaña Submissions

1. En esta pestaña, el sponsor **visualiza los submissions del hackathon**, con foco en aquellos que declaran trabajar sobre sus challenges.
2. El backend:
    - Carga la lista de submissions del hackathon.
    - Incluye información sobre qué challenge (y por ende qué sponsor) ha seleccionado cada submission.
3. La UI:
    - Permite filtrar por challenge de la organización.
    - Muestra el detalle básico de cada submission relevante.
4. El sponsor puede abrir la vista de detalle de un submission:
    - Ver título, descripción, links, equipo, etc.
    - Esto le da contexto para más tarde hacer shortlist o tomar decisiones de seguimiento.

### 4.8 Pestaña Shortlist

1. El sponsor puede marcar submissions como **favoritos** / shortlist para:
    - Seguirlos más de cerca durante el evento.
    - Usarlos como base para contactos posteriores, posibles premios extra, etc.
2. El sistema:
    - Carga la lista `SponsorShortlist` asociada al sponsor y al hackathon.
    - Si hay error, lo muestra y no carga la lista.
3. La UI muestra:
    - Qué submissions están ya marcados.
    - Botones de “añadir/quitar de shortlist”.
4. Al alternar el estado:
    - Se crea o elimina un registro en DB.
    - Si hay error, se notifica y se revierte el cambio en UI.

### 4.9 Pestaña Leaderboard (vista sponsor)

1. En esta pestaña, el sponsor ve el **leaderboard del hackathon**:
    - Ranking global, igual que el de participantes/organizadores.
2. Además, puede filtrar o destacar:
    - Submissions que participan en sus challenges.
3. El sistema:
    - Carga las posiciones actuales desde la misma lógica de leaderboard que se usa en otras vistas.
    - En caso de error, muestra mensaje y vuelve al selector de pestañas.
4. El sponsor no modifica el leaderboard (es solo lectura), pero:
    - Puede usar esta información para tomar decisiones sobre premios adicionales, networking, etc.

---

## 5. Consideraciones transversales

### 5.1 RBAC

- Los cuatro flujos se apoyan en un sistema de **control de acceso por rol**:
    - Participant: acciones sobre equipos y submissions de su equipo.
    - Judge: lectura de submissions asignados y creación/edición de Scores.
    - Organizer/Admin: gestión de hackathones, criterios, jueces, sponsors y resultados.
    - Sponsor: gestión de challenges y lectura de datos de hackathones patrocinados.

### 5.2 Validación con Zod

- Todos los formularios relevantes (crear hackathon, criterio, equipo, submission, challenge, sponsorship, etc.) pasan por esquemas Zod en el backend.
- Esto garantiza:
    - Tipos correctos.
    - Reglas de negocio básicas.
    - Coherencia entre front y back.

### 5.3 Observabilidad y errores

- Errores críticos se reportan a Sentry con contexto:
    - `hackathon_id`, `user_id`, `role`, etc.
- La UI siempre intenta:
    - Mostrar mensajes amigables.
    - Permitir reintentos cuando tiene sentido.
    - Evitar exponer detalles internos de la infraestructura.

### 5.4 Realtime

- El uso de Supabase Realtime está claramente integrado en:
    - Actualización de leaderboard cuando se modifican Scores.
- Cualquier cambio en la tabla `Score` para un hackathon dispara:
    - Notificaciones a los clientes suscritos.
    - Un refetch del leaderboard en la UI.