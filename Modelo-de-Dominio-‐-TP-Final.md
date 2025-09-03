Aggregate Roots:

Usuario (AR)
Representa a la persona que utiliza la plataforma.Tiene identidad propia (idUsuario).

Destino (AR)
Representa un lugar turístico buscado o guardado. Se consulta directamente en búsquedas.

Notificacion (AR)
Representa los avisos que recibe un usuario.

Estas clases son AR ya que son elementos que se consultan y persisten directamente, por lo que requieren un repositorio especifico. Su ciclo de vida no depende de otro agregado, actuando como punto de acceso a otras entidades (como la lista de seguimiento).

Entities:

ListaDeSeguimiento (Entity)
Pertenece a un Usuario, mantiene la colección de destinos que sigue. Tiene identidad (idLista) y se consulta siempre desde Usuario.

Calificacion (Entity)
Representa la valoración que un Usuario hace sobre un Destino. Tiene identidad (idCalificacion) pero vive dentro del agregado Destino.

Estas clases son entidades porque se definen por su identidad unica. Viven y son gestionadas dentro de un agregado. No se consultan de manera inedpendiente, y no requieren repositorio propio.

Value Objects:

PreferenciaNotificacion (VO)
Define cómo un usuario recibe notificaciones (pantalla, email, frecuencia). No tiene identidad, es inmutable.

Coordenadas (VO)
Latitud y longitud de un destino. No tienen identidad por sí solas.

Estas clases son Value Objects porque se definen por sus atributos no por una identidad. Su uso está orientado a representar un concepto del dominio de manera inmutable y dependiente de los atributos que lo definen. Son datos que describen a una entidad.

Repositories:

UsuarioRepository (VO)
Permite recuperar y persistir agregados Usuario.

DestinoRepository (VO)
Permite recuperar y persistir agregados Destino.

NotificacionRepository (VO)
Permite recuperar y persistir agregados Notificacion.

Estas clases son Repositorios porque su unica responsabilidad es la persistencia ya que se encargan de guardar y recuperar unicamente Agreggate Roots.

Services:

BusquedaService (Service)
Orquesta la búsqueda de destinos en APIs externas y devuelve objetos Destino.

NotificacionService (Service)
Encargado de generar y enviar notificaciones a los usuarios según sus preferencias.

CalificacionService (Service)
Gestiona la creación, edición y eliminación de calificaciones asociadas a destinos y usuarios.

Estas clases son servicios dado que contienen comportamientos que no encajan naturalmente en un unico agregao, pudiendo involucrar a varios o interactuar con servicios externos.

Relacion entre clases: El sistema modela a los usuarios, que pueden tener un rol y configurar sus preferencias de notificación. Cada usuario puede seguir distintos destinos turísticos mediante su lista de seguimiento, calificarlos con puntajes, y recibir notificaciones cuando hay cambios relevantes o eventos asociados a esos destinos. Los repositorios se encargan de la persistencia de usuarios, destinos y notificaciones, mientras que los servicios de dominio gestionan la lógica de negocio, como generar notificaciones, administrar calificaciones, sincronizar datos de destinos y realizar búsquedas.
