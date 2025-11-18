## Descripción

La Cuentoneta tiene como [misión](https://github.com/cuentoneta/cuentoneta?tab=readme-ov-file#misi%C3%B3n-visi%C3%B3n-y-valores) la construcción colectiva de una plataforma accesible que sea útil para fomentar, compartir y disfrutar de la lectura digital. Obedeciendo a esta naturaleza colectiva se evalúa necesario el poder ofrecer, dentro de las funcionalidades de la plataforma, la infraestructura digital para crear subespacios digitales que permitan y faciliten el agregado, difusión, visualización y de curaduría de contenido literario generado por otras personas y organizaciones que se encuentran alineadas en sus objetivos con los que persigue nuestro proyecto.

Existen organizaciones con las que hemos tomado contacto a lo largo de la existencia del proyecto de La Cuentoneta que han manifestado interés en poder contar con una sección con contenido de su interés en nuestra plataforma. Algunas de ellas son la comunidad digital **Tertulia Literaria**, el club de lectura **Book & Morfi**, la cofradía literaria **La conspiración de los fuleros** y la **Asociacien de Escritores de Santa Fe (ASDE)**; institución que nuclea a escritoras y escritores de la Provincia de Santa Fe, Argentina.

Mediante el agregado de contenido generado, sugerido o en posesión de estas y otras organizaciones, estimamos que La Cuentoneta podría lograr un mejor alcance en la difusión del material alojado en la plataforma y mejorar la diversidad de ese contenido -- esto a raíz de los criterios que estas comunidades fijen de su interés para el aporte de material literario según sus objetivos e intereses en el tiempo.

A los fines de brindar soporte para el agregado, la visualización y la curaduría de contenido literario y derivados generado por comunidades, organizaciones y colectivos dados, se requiere el análisis, diseño e implementación de un conjunto de funcionalidades que permitan soportar estas acciones en la plataforma. Se define, para ello, una lista de conceptos para lograr identificar elementos de dominio y, a partir de ellls, generar una inicial de requerimientos a abordar.

### Conceptos
- Se define como `comunidad`, en inglés `community`, a una organización de personas que comparten elementos en común y persiguen un fin determinado. Estas personas orientan esfuerzos individuales de manera sinérgica para lograr ese fin común a sus intereses. En el dominio literario, las comunidades de interés son aquellas que generan, difunden, consumen y/o comparten contenido literario en todas sus formas.
- Una comunidad puede tener uno o varios `miembros`, en inglés `members`; término con el que se describen a las diversas personas que forman parte de ella.
- Determinadas personas, de manera temporal o indefinida, cumplen un rol, ejercen una función u ocupan un cargo determinado en la comunidad de la que son miembros.

### Cualidades de los elementos identificados
- Es útil, a los fines de identificar puestos, roles y/o posiciones dentro de una `comunidad` determinar quiénes los ocupan, razón por la cual es de utilidad poder identificar y listar a los miembros más relevantes de una comunidad determinada y saber cuáles son sus funciones dentro de la misma; tanto por fines informativos como institucionales y de contacto.
- Una comunidad puede tener una organización específica, con jerarquías e incluso un organigrama determinado. Se desprende a partir de aquí que es de utilidad a los fines de definir una comunidad el poder  detallar esa jerarquía.
- Una comunidad, de manera casi segura, posee canales digitales de contacto, comunicación, participación y difusión de sus actividades. Estos canales deben de ser incluidos dentro de la información de cada comunidad a la hora de agregarla a la plataforma. De aquí se desprende que una `comunidad` debe poder tener asociada una lista de `recursos` en la plataforma.
- Una comunidad puede tener asociada una lista de autores, por ejemplo en el caso de una cofradía, o bien una lista de autores que hayan participado en certámenes determinados organizados por la comunidad.

### Nuevos elementos de dominio identificados
- Comunidad -> `community`
- Miembro -> `member`
- Rol -> `role` | `memberRole`

### Elementos preexistentes relacionados
- Autor -> `author`
- Recurso -> `resource`
- Storylist -> `storylist`
- Story -> `story`

### Requerimientos de las entidades para la plataforma
- Las comunidades deben tener un perfil (por ejemplo TL, Book & Morfi Club, tal vez La conspiración de los fuleros, etc.), a manera de landing page propia de la comunidad. Allí puede exponerse contenido relacionado a sus miembros, sus autores y sus intereses particulares.
- Las comunidades pueden tener autores particulares asociados a ellas
- Las comunidades pueden tener asociadas storylists e historias sueltas
- Las comunidades pueden tener eventos en sus páginas
- Las comunidades pueden tener entradas de blog en sus páginas
- Las comunidades debe tener una plantilla de contenido para visualizar su material
- Las comunidades pueden tener asociados certámenes de escritura (los cuales son un tipo de evento)

### Requerimientos previos
A partir de la lista de requerimientos preliminar se evidencia que existen una serie de requerimientos aún no implementados que resulta necesario implementar antes de poder implementar la iniciativa de comunidades.

Se requiere:

#### Issues existentes
- Resolver el soporte para la generación de certámenes de escritura: #475

#### Issues por especificar
- Implementar las partes faltantes del parser de PortableText para incluir estilos de formato faltantes (headings/highlights/subrayados/etc.) e imágenes.
- Implementar la funcionalidad "eventos", la cual permite especificar un nombre, descripción, lugar, fecha de inicio y fecha de finalización para eventos desarrollados por una comunidad.
- Implementar la funcionalidad "blogs", la cual requiere el parser completo de PortableText y la posibilidad de generar contenido desde la misma plataforma sin recurrir al uso de Sanity.
- Implementar funcionalidad para configurar dinámicamente la plantilla de contenido de las secciones de la página de una comunidad

## Tareas
Se especifica una lista inicial de tareas, con la sugerencia de posteriormente proceder a la generación de sub-issues donde cada una de estas piezas de trabajo pueda ser detallada con mayor nivel de detalle

### Dominio
- [ ] Definir relaciones del schema `community` con los schemas
  - [ ] `author`
  - [ ] `story`
  - [ ] `storylist`
  - [ ] `events` (pendiente de implementar)
  - [ ] `contest` (pendiente de implementar)
  - [ ] `blogEntry` (pendiente de implementar)
- [ ] Definir características propias relacionadas al SEO para destacar las comunidades en motores de búsqueda.
- [ ] Agregar objetos de dominio para representar a una comunidad, incluyendo propiedades para referenciar:
  - Nombre
  - Descripción
  - Imagen alusiva + banner
  - Lista de autores
  - Lista de historias
  - Lista de storylists
  - Lista de eventos futuros y pasados
  - Lista de certámenes de literatura
  - Entradas de blog 

### Frontend
- [ ] Generar una nueva page "Community", con la ruta `/community/:slug` para navegar hacia la página de una comunidad.

### Backend
- [ ] Agregar ruta `/community` en rutas de backend
- [ ] Implementar endpoint en backend para obtener una comunidad y una lista de comunidades, generando tipos de respuesta y objetos de dominio aggregated para el detalle y la lista de comunidades.
  - [ ] Implementar endpoint `GET /community` para obtener la lista de las comunidades que tienen su espacio en la plataforma.
  - [ ] Implementar endpoint `GET /community/:slug` para obtener los detalles particulares de una comunidad.
  - [ ] Generar tríadas de controller/service/repository para el módulo de backend `community`

### Orígenes de datos
- [ ] Agregar schema `community` en Sanity.

## Recursos
- Ver web de Tertulia Literaria https://web.archive.org/web/20240922164412/https://www.tertulia-literaria.com/
- Ver formulario para agregar escritos en short-stories.co
- Buscar consultas en otras comunidades literarias: https://gabriellaliteraria.com/comunidades-de-escritores/