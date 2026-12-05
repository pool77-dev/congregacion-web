# Congregacion Web

## Plataforma digital de la congregación

Proyecto para desarrollar una plataforma web moderna, adaptable
a dispositivos móviles e instalable como Progressive Web App (PWA).

La plataforma proporcionará información, recursos de estudio,
calendario, contenidos audiovisuales y espacios de participación
para la comunidad de la congregación.

## 1. Objetivos

- Presentar la identidad, actividades e información de la congregación.
- Facilitar el acceso público a enseñanzas, noticias y vídeos.
- Integrar el calendario gregoriano y hebreo.
- Destacar las fiestas hebreas y el Shabat.
- Facilitar el estudio bíblico y la consulta de fuentes externas.
- Conectar con Logos mediante referencias y enlaces compatibles.
- Ofrecer retransmisiones mediante YouTube.
- Facilitar la participación y colaboración de los usuarios.
- Proporcionar una biblioteca de recursos infantiles.
- Ofrecer una zona privada para miembros.
- Incorporar un panel de administración sencillo.

## 2. Arquitectura tecnológica aprobada

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Progressive Web App (PWA)

### Backend y datos
- Supabase
- PostgreSQL
- Supabase Auth
- Supabase Storage

### Servicios externos
- Hebcal API
- YouTube
- Logos y recursos bíblicos externos
- Servicio de correo electrónico

## 3. Funcionalidades previstas

### Zona pública
- Inicio e información de la congregación.
- Calendario hebreo y gregoriano.
- Fiestas hebreas y Shabat.
- Biblioteca de referencias bíblicas.
- Área de estudio y acceso a Logos.
- Videoteca y retransmisiones.
- Noticias y publicaciones oficiales.
- Contacto y comunicación.
- Biblioteca infantil.

### Comunidad
- Publicaciones de estudios e ideas.
- Propuestas y aportaciones.
- Compartir imágenes.
- Comentarios e interacción.
- Moderación de contenidos.

### Zona privada
- Cuentas de usuario.
- Perfiles y permisos.
- Espacio reservado para miembros.
- Contenidos sujetos a suscripción.
- Chat y comunicación autorizada.

### Administración
- Gestión de usuarios y permisos.
- Publicación de noticias.
- Gestión del calendario.
- Administración de vídeos y documentos.
- Moderación de publicaciones.
- Gestión de recursos y contenidos.

## 4. Seguridad y privacidad

Principios obligatorios:

- Mínimo privilegio.
- Supabase RLS correctamente configurado.
- Claves secretas fuera del frontend.
- Protección de datos personales.
- Autorizaciones y permisos diferenciados.
- Moderación de publicaciones e imágenes.
- Protección específica de menores.
- Copias de seguridad.
- Auditoría de operaciones sensibles.

La base jurídica y las condiciones de tratamiento de datos
se documentarán antes de la puesta en producción.

## 5. Bibliografía y estudio

Recursos de referencia previstos:

- Reina-Valera 1960.
- Biblia de las Américas.
- Biblia del Oso / Reina-Valera 1909.
- Septuaginta griega.

Los textos y recursos se consultarán mediante enlaces y
servicios autorizados, respetando sus respectivas licencias.

## 6. Entorno de desarrollo

Atlas / MS-01 será el entorno de construcción y pruebas.

El alojamiento definitivo será decidido con la congregación.

El proyecto tendrá su propio repositorio Git, documentación,
dependencias, pruebas y ciclo de despliegue.

## 7. Documentación técnica

Documentos previstos:

- PRD.md
- TRD.md
- DESIGN.md
- ARCHITECTURE.md
- DATABASE.md
- API.md
- FEATURES.md
- USER-FLOWS.md
- SECURITY.md
- PRIVACY.md
- INTEGRATIONS.md
- TESTING.md
- DEBUGGING.md
- DEPLOYMENT.md
- BACKUP-RESTORE.md
- PLAN.md
- SETUP.md
- AGENTS.md

## 8. Estado del proyecto

**Estado: PREPARACIÓN INICIAL**

- Arquitectura tecnológica: aprobada.
- Alcance funcional inicial: aprobado.
- Entorno Atlas: disponible.
- Repositorio local: creado.
- Repositorio GitHub: pendiente.
- Documentación técnica: pendiente de elaboración.
- Desarrollo: pendiente de inicio.

---

Proyecto independiente de Atlas.
Desarrollo y cambios sujetos a revisión y control de versiones.
