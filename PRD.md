# PRD — CONGREGACION WEB

**Version:** 0.1
**Estado:** Alcance inicial aprobado
**Tipo de producto:** Web responsive + PWA
**Entorno de desarrollo:** Atlas / MS-01

---

## 1. Vision del producto

Desarrollar una plataforma digital profesional para una
congregacion dedicada al estudio de las raices hebreas.

La plataforma reunira informacion, calendario, recursos
biblicos, contenidos audiovisuales, noticias, participacion
comunitaria y espacios privados para miembros.

Debera ser intuitiva, accesible, segura, adaptable a moviles
y sencilla de mantener y actualizar.

## 2. Objetivos

- Presentar la identidad de la congregacion.
- Facilitar informacion y comunicacion.
- Difundir enseñanzas y contenidos audiovisuales.
- Integrar calendario gregoriano y hebreo.
- Facilitar el estudio y comparacion de fuentes biblicas.
- Conectar con Logos mediante enlaces compatibles.
- Permitir publicaciones y participacion comunitaria.
- Ofrecer recursos educativos infantiles.
- Facilitar servicios privados para miembros.
- Proporcionar administracion sencilla de contenidos.

## 3. Usuarios y perfiles

### Visitante

Puede consultar la informacion y los contenidos publicos.

### Usuario registrado

Puede participar en la comunidad y publicar contenidos
sujetos a las reglas y mecanismos de moderacion.

### Miembro

Dispone de las funciones reservadas a miembros autorizados.

### Miembro suscrito

Puede acceder a los contenidos privados asociados
a su suscripcion activa.

### Moderador

Gestiona publicaciones, comentarios e incidencias.

### Editor

Gestiona noticias, enseñanzas, eventos y materiales.

### Administrador

Gestiona usuarios, permisos, configuracion y contenidos
del sistema.

Los roles, la condicion de miembro y el estado de suscripcion
seran conceptos independientes.

## 4. Zona publica

### 4.1 Inicio e informacion

- Presentacion de la congregacion.
- Historia, identidad y objetivos.
- Horarios y actividades.
- Ubicacion y medios de contacto.
- Noticias destacadas.
- Acceso a las secciones principales.

### 4.2 Calendario

- Calendario gregoriano.
- Calendario hebreo.
- Vista mensual, semanal y diaria.
- Shabat resaltado cada semana.
- Fiestas hebreas.
- Eventos y actividades.
- Detalle y explicacion de las celebraciones.
- Informacion horaria cuando corresponda.

La integracion utilizara Hebcal.

El criterio Israel o Diaspora queda pendiente de confirmacion
por parte de la congregacion. Diaspora es la opcion inicial
de referencia, no una configuracion definitiva.

### 4.3 Biblioteca biblica y estudio

La biblioteca incluira referencias y accesos externos
a los siguientes recursos:

- Reina-Valera 1960.
- Biblia de las Americas.
- Biblia del Oso / Reina-Valera 1909.
- Septuaginta griega.

Los textos protegidos no se copiaran ni alojaran sin
autorizacion o licencia adecuada.

Se permitiran referencias a otras traducciones y
denominaciones mediante recursos externos autorizados.

### 4.4 Integracion con Logos

El area de estudio contemplara dos paneles:

- Panel de lectura biblica o fuente seleccionada.
- Panel de consulta y comparacion en Logos.

Se investigara la posibilidad de abrir ambos recursos
en ventanas o paneles simultaneos.

Si Logos no permite incrustacion, se utilizara la apertura
mediante enlace externo o nueva pestaña.

La seleccion de un pasaje debera facilitar su apertura
en Logos cuando exista un enlace compatible.

No se asumira una API o integracion directa sin verificar
la documentacion y condiciones oficiales.

### 4.5 Videoteca y retransmisiones

- Biblioteca de videos.
- Clasificacion por temas y fechas.
- Busqueda de enseñanzas.
- Informacion del contenido.
- Retransmisiones en directo mediante YouTube.
- Reproduccion integrada en la web.

Los videos se alojaran en YouTube, no en el MS-01.

### 4.6 Noticias y publicaciones comunitarias

Existiran dos espacios diferenciados.

**Noticias oficiales:**

Publicadas por administradores o editores.

**Comunidad:**

Los usuarios registrados podran publicar:

- Estudios biblicos.
- Reflexiones e ideas.
- Propuestas.
- Fotografias e imagenes.
- Aportaciones y comentarios.

Las publicaciones estaran sujetas a moderacion,
normas comunitarias y controles de seguridad.

Los permisos para publicar y la visibilidad publica
o restringida se configuraran de forma diferenciada.

### 4.7 Biblioteca infantil

Incluira:

- Videos educativos infantiles.
- Material biblico.
- Fichas descargables.
- Dibujos para imprimir.
- Actividades para colorear.

No se crearan cuentas infantiles ni chat infantil
en la primera version.

### 4.8 Contacto y comunicacion

- Formulario de contacto.
- Correo electronico.
- Informacion de contacto.
- Chat para usuarios autorizados.

El chat tendra controles de acceso, moderacion
y proteccion frente al abuso.

## 5. Zona privada

Se habilitara un espacio reservado para miembros
y usuarios con autorizacion.

Funciones previstas:

- Inicio de sesion.
- Perfil y preferencias.
- Materiales privados.
- Estudios y recursos restringidos.
- Comunicacion autorizada.
- Acceso a contenidos asociados a suscripcion.

La condicion de miembro no implicara automaticamente
una suscripcion de pago.

## 6. Suscripciones

La finalidad principal de las suscripciones sera gestionar
el acceso opcional a contenidos especiales.

Los contenidos publicos continuaran siendo gratuitos.

La suscripcion sera independiente de la condicion
de miembro de la congregacion.

Ser miembro no obligara a contratar una suscripcion.
La suscripcion tampoco concedera automaticamente
la condicion de miembro.

Quedan pendientes de definicion y aprobacion:

- Catalogo de contenidos especiales.
- Tipos de suscripcion.
- Periodicidad.
- Precios y condiciones economicas.
- Metodos y proveedor de pago.
- Renovaciones, cancelaciones y reembolsos.
- Condiciones legales aplicables.

No implementar cobros ni activar suscripciones de pago
hasta aprobar expresamente estas condiciones.

## 7. Donaciones · Tzedaká

Se habilitara una seccion publica e independiente
para informar y facilitar las aportaciones voluntarias
a la congregacion.

Modalidades aprobadas:

- Transferencia bancaria.
- Bizum.

No se integraran pasarelas de pago ni pagos con tarjeta
para esta funcionalidad.

Funciones previstas:

- Explicar el proposito de las donaciones.
- Permitir aportaciones puntuales.
- Valorar aportaciones periodicas, previa confirmacion
  de la congregacion.
- Apoyar campañas o necesidades concretas.
- Informar de forma transparente sobre el destino
  de los fondos.
- Facilitar un contacto para solicitar justificantes
  de donacion.

Los datos bancarios oficiales se incorporaran cuando
sean facilitados y verificados por la congregacion.

Las donaciones seran independientes de las cuotas
de miembros y de las suscripciones.

Donar no concedera automaticamente privilegios,
condicion de miembro ni acceso a contenidos privados.

La gestion de datos de donantes y justificantes debera
respetar los requisitos legales y de privacidad aplicables.

## 8. Panel de administracion

El panel permitira a usuarios autorizados:

- Gestionar usuarios y permisos.
- Publicar noticias.
- Administrar publicaciones oficiales.
- Gestionar eventos y calendario.
- Incorporar videos y enlaces.
- Subir documentos y materiales.
- Administrar recursos infantiles.
- Moderar comentarios y publicaciones.
- Gestionar contenidos privados.
- Consultar actividad administrativa.

La administracion habitual no requerira modificar codigo.

## 9. Arquitectura tecnologica aprobada

### Frontend

- Next.js.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- PWA.

### Backend

- Supabase.
- PostgreSQL.
- Supabase Auth.
- Supabase Storage.

### Integraciones

- Hebcal.
- YouTube.
- Logos y recursos biblicos externos.
- Servicio de correo.

## 10. Seguridad y privacidad

- Minimo privilegio.
- RLS correctamente configurado.
- Autenticacion y autorizacion por rol.
- Claves secretas fuera del frontend.
- Validacion de entradas y archivos.
- Rate limiting.
- Proteccion de formularios y endpoints.
- Moderacion comunitaria.
- Auditoria de operaciones sensibles.
- Backups y recuperacion.
- Proteccion especifica de menores.
- Cumplimiento del RGPD y normativa aplicable.

El tratamiento de datos que revelen convicciones religiosas
requiere determinar y documentar previamente su base juridica
y las garantias aplicables.

## 11. Experiencia y calidad

La plataforma debera:

- Adaptarse a ordenador, tablet y movil.
- Ser intuitiva para usuarios no tecnicos.
- Utilizar navegacion consistente.
- Tener tiempos de carga adecuados.
- Ofrecer estados de carga y mensajes de error claros.
- Cumplir criterios de accesibilidad.
- Facilitar el mantenimiento del contenido.
- Mantener una identidad visual coherente.

## 12. Entorno y despliegue

El MS-01 con Atlas sera el entorno de desarrollo y pruebas.

El alojamiento de produccion se decidira con la congregacion.

No se asumira que el MS-01 deba ser el servidor publico.

El proyecto tendra repositorio, dependencias, documentacion
y ciclo de despliegue independientes.

## 13. Fuera del alcance inicial

- Aplicacion nativa independiente para Android e iOS.
- Alojamiento propio de retransmisiones de video.
- Copia de textos biblicos protegidos sin licencia.
- Cuentas y chat para menores.
- Integracion no autorizada con Logos.
- Pagos antes de definir el modelo de suscripcion.
- Funciones autonomas de IA con acceso a datos de miembros.

La evolucion a aplicacion nativa se evaluara despues
de validar la PWA.

## 14. Criterios de aceptacion generales

La primera version se considerara preparada para pruebas
de usuarios cuando:

- La web funcione correctamente en ordenador y movil.
- La informacion publica sea accesible.
- El calendario muestre fechas y eventos correctamente.
- Los enlaces biblicos externos funcionen.
- Los videos y directos puedan visualizarse.
- Las noticias puedan administrarse.
- Las publicaciones comunitarias tengan permisos
  y moderacion.
- La biblioteca infantil permita consultar y descargar
  sus materiales.
- La autenticacion y los permisos hayan sido probados.
- Los datos privados no sean accesibles publicamente.
- El panel administrativo permita gestionar contenidos.
- Las pruebas de seguridad y accesibilidad definidas
  hayan sido superadas.

## 15. Decisiones pendientes

- Nombre oficial y dominio de la congregacion.
- Logotipo, colores y material de identidad visual.
- Calendario hebreo: Israel o Diaspora.
- Ubicacion geografica para horarios.
- Alcance exacto del chat.
- Reglas de publicacion comunitaria.
- Visibilidad publica o privada de cada tipo de aportacion.
- Modelo de suscripcion.
- Condiciones de acceso para miembros.
- Mecanismo de apertura de Logos.
- Licencias y enlaces de las cuatro referencias biblicas.
- Servicio de correo.
- Alojamiento definitivo.
- Documentacion juridica y base legal del tratamiento.

---

**Documento de requisitos del producto — Congregacion Web.**
