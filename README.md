# EntrenamientoApp

Un entrenador necesita preparar rutinas y conocer lo que sus clientes han realizado en cada sesión. EntrenamientoApp conecta la revisión y publicación de planes semanales con el registro de pesos y repeticiones en una aplicación Android.

## Demostración

<img src="assets/cliente-registro-series.png" alt="Demo local: Alba registra dos series de press con mancuernas, con pesos y repeticiones independientes del ejercicio asignado" width="360">

*El cliente registra 12,5 kg por mancuerna y 8 y 7 repeticiones. La variante conserva el ejercicio original del plan.*

**[Ver el vídeo del recorrido · 52 segundos](assets/recorrido-demo.mp4)**

El vídeo empieza con el plan publicado del entrenador, pasa al plan y al entrenamiento en curso de Alba y termina con el resultado que consulta el entrenador. Es una grabación de la app en un emulador, sin audio. GitHub permite abrir o descargar el MP4 desde el enlace.

Todas las personas, fechas y cargas del recorrido son ficticias. La demo es local: cambiar de perfil permite recorrer ambos roles en un dispositivo y no representa autenticación entre cuentas reales.

### El entrenador prepara y publica

<img src="assets/entrenador-borradores.png" alt="Entrenador Sergio en la demo: planes de Alba y Diego como borradores privados pendientes de revisión" width="360">

*Los borradores aún no son visibles para el cliente. En el recorrido se editó el lunes de Alba a dos series de ocho repeticiones, se marcó como revisado y se publicó; Diego quedó pendiente.*

### El cliente consulta su plan

<img src="assets/cliente-plan-publicado.png" alt="Cliente Alba en la demo: plan semanal publicado con dos series de ocho repeticiones para el lunes" width="360">

*Alba puede consultar la semana publicada incluso el domingo anterior. La sesión de Hoy se habilita al avanzar al lunes simulado.*

### El entrenador consulta el resultado

<img src="assets/entrenador-resultados.png" alt="Entrenador en la demo: resultado finalizado de Alba con ejercicio asignado, variante realizada y series registradas" width="360">

*Tras finalizar, el entrenador ve la fecha, el ejercicio asignado con barra, la variante realizada con mancuernas y las cargas y repeticiones reales de la demo.*

## Qué he desarrollado

- Un flujo de revisión y publicación por cliente: editar un borrador invalida su revisión y el cliente solo consulta el plan publicado. La publicación individual permite dejar otros planes pendientes.
- El registro por series con una variante autorizada: cambiar de material vacía las cargas anteriores y el resultado conserva tanto el ejercicio asignado como el realizado.
- La continuidad de la sesión con persistencia local y un historial por cliente; la lógica de finalización evita crear resultados duplicados para una misma sesión.
- Una interfaz de datos compartida entre la demo y las cuentas con Supabase, con acceso por invitación y autorización en servidor. La integración remota está implementada y continúa en validación.

## Cómo está construida

**Android nativo con Java y XML**, desarrollado en Android Studio. Los scripts de compilación utilizan Kotlin DSL; el código de la app revisado está escrito en Java.

Las pantallas de acceso gestionan la entrada y los enlaces de activación o recuperación. El panel principal muestra las vistas de entrenador y cliente y usa una interfaz común de almacenamiento, `TrainingStore`:

- **Demo local:** `DemoStore` guarda planes, registros y selección de perfil/fecha como JSON en SharedPreferences. Está disponible en compilaciones de depuración y no necesita red ni cuentas de Supabase.
- **Cuentas reales:** `RemoteStore` obtiene los datos y realiza operaciones mediante peticiones HTTP a Supabase. La gestión de sesión y API se separa de las vistas; los tokens y borradores locales de cada cuenta se cifran con AES-GCM y Android Keystore.
- **Backend:** Supabase Auth para cuentas por invitación y PostgreSQL/SQL para perfiles, relaciones entrenador–cliente, planes, sesiones y resultados. El código incluye políticas RLS y funciones RPC para comprobar permisos. Una Edge Function realiza la invitación con la credencial administrativa en el servidor.

Las cuentas reales requieren configurar el proyecto remoto, migraciones, función de invitación, Auth, SMTP y enlaces de correo, además de compilar Android con la URL y clave pública correspondientes. Las vistas se actualizan al volver a primer plano o pulsar Actualizar; no se utiliza Realtime.

Esta ficha contiene únicamente documentación y material de demostración. El código de la app y la configuración del backend permanecen en el repositorio privado.

## Estado del proyecto

**Prototipo con demo local comprobada en emulador el 2 de diciembre de 2026.** El recorrido verificado incluye edición, revisión y publicación de Alba, consulta del plan como cliente, cambio a mancuernas, registro de series, salida y continuación, conservación de las series tras forzar el cierre y reabrir la app, finalización e historial, y consulta del resultado como entrenador. También se comprobó que Diego, cuyo plan quedó privado, no veía un plan publicado ni el historial de Alba.

La integración con Supabase está implementada en el código revisado. Se observó el panel de una cuenta de entrenador en el emulador y la documentación registra su activación; esto no acredita el recorrido remoto completo. Quedan por validar el inicio de sesión normal, la invitación y activación de clientes, recuperación por correo/SMTP, sincronización y aislamiento entre cuentas reales, así como las pruebas SQL y API preparadas.

También quedan pendientes una compilación limpia con Gradle, Lint y la suite instrumentada completa. Las verificaciones parciales anteriores documentadas en el proyecto no sustituyen esas comprobaciones. La demo usa una semana de ejemplo con sesiones de press; IA y retos son ideas futuras sin implementar.

## Contacto

Proyecto de **[Eduardo Beceiro Fernández](https://github.com/eduinformaticalab-droid)**, Técnico Superior en Desarrollo de Aplicaciones Multiplataforma.

Puedo compartir una demo o una muestra de código durante el proceso de selección.
