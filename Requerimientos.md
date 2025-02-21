<h1 align="center">Requerimientos</h1>

## Requerimientos funcionales

| Código | Descripción | Rol | Usuario Funcional |
| --- | --- | --- | --- |
| RF-01 | El sistema permitirá a los usuarios no registrados, pertenecientes a organizaciones/instituciones registradas, crear una cuenta. El usuario deberá proporcionar: un código de organización/institución válido (el sistema validará su existencia), un correo electrónico institucional (el sistema validará que el dominio coincida con el de la organización), una contraseña (que cumpla con: mínimo 8 caracteres, una mayúscula, una minúscula, un número y un carácter especial), una confirmación de contraseña (que debe coincidir), y seleccionar su tipo de perfil (Conductor, Pasajero, o Ambos). Opcionalmente, el usuario podrá subir una foto de perfil. | @JonathanSalcedo | Cliente |
| RF-02 | El sistema permitirá a los usuarios previamente registrados iniciar sesión en sus cuentas de la aplicación de carpooling. Para ello, el usuario deberá ingresar su correo electrónico institucional (previamente registrado y verificado) y su contraseña en los campos correspondientes de la pantalla de inicio de sesión. El sistema validará las credenciales ingresadas, y si son exitosas, el sistema permitirá el acceso al usuario, redirigiendolo a la pantalla principal de la aplicación. | @JonathanSalcedo | Cliente |
| RF-03 | Buscar ofertas de viaje | @JonathanSalcedo | Cliente |
| RF-04 | Ofertar un viaje | @JonathanSalcedo | Cliente |
| RF-05 | Aceptación o rechazo de gente por parte de quien oferta el viaje | @JonathanSalcedo | Cliente |
| RF-06 | Cancelar viaje | @JuanRomero | Cliente |
| RF-07 | Chat interno para hablar con las personas del viaje | @JuanRomero | Cliente |
| RF-08 | El sistema debe permitir a los usuarios que deseen prestar el servicio como conductores registrar uno o varios vehículos. Para el proceso, el usuario deberá registrar los siguientes datos correspondientes al vehículo: Placa (validar formato), Marca, Modelo, Año (validar número), Color, Tipo de vehículo y capacidad de pasajeros. Adicionalmente, se solicitarán los siguientes documentos: Licencia de transito (a nombre del usuario), Póliza de Seguro Obligatorio de Accidentes de Tránsito (SOAT) vigente y el certificado vigente de la Revisión técnico mecanica. | @JuanRomero | Conductor |
| RF-09 | El sistema debe permitir que tanto conductores como pasajeros califiquen su experiencia al final de cada viaje, proporcionando una puntuación de 1 a 5 estrellas y, opcionalmente, un comentario detallado, con el fin de mejorar la confianza y la calidad del servicio. Al final de cada servicio el sistema debe mostar una recordatorio para dejar la valoración correspondiente. | @JuanRomero | Cliente |
| RF-10 | El sistema debe permitir a los usuarios visualizar un historial de viajes con información detallada, incluyendo fecha, hora y trayecto recorrido. En el caso de los conductores, el historial debe mostrar los pasajeros transportados y el monto pagado por cada uno. Para los pasajeros, debe incluir el costo del viaje, el perfil del conductor y las valoraciones realizadas hacia el. | @JuanRomero | Cliente |
| RF-11 | Notificar usuarios con diferente informacion acerca de la reserva o el viaje | @JuanRomero | Cliente |
