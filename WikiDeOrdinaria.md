# Manual de Usuario para CityReport

¡Bienvenido a CityReport! Esta aplicación está diseñada para facilitar la denuncia de problemas urbanos, como baches, alumbrado público defectuoso y actos de vandalismo. Este manual te guiará a través de las diversas funciones de la aplicación, desde el registro inicial hasta la gestión de denuncias.

## Índice
1. [Introducción](#introducción)
2. [Registro de Usuario](#registro-de-usuario)
3. [Recuperación de Contraseña](#recuperación-de-contraseña)
4. [Pantalla de Denuncia para Usuarios y Administradores](#pantalla-de-denuncia-para-usuarios-y-administradores)
5. [Pantalla de Alerta de Denuncia](#pantalla-de-alerta-de-denuncia)
6. [Pantalla de Estado de Denuncia](#pantalla-de-estado-de-denuncia)
7. [Pantalla de Denuncias Favoritas](#pantalla-de-denuncias-favoritas)
8. [Pantalla de Administración](#pantalla-de-administración)
9. [Ajustes de Usuario y Administrador](#ajustes-de-usuario-y-administrador)
10. [Cambio de Contraseña](#cambio-de-contraseña)

## Introducción
CityReport es una herramienta que permite a los ciudadanos reportar problemas en su ciudad. La aplicación ofrece una interfaz amigable para registrar nuevos usuarios y gestionar denuncias de manera eficiente.

## Registro de Usuario

### Acceso a la Pantalla de Registro
Para registrarte, abre la aplicación CityReport y selecciona la opción de registro en la pantalla de inicio.

### Campos del Registro
La pantalla de registro solicita la siguiente información:
- **Nombre**: Introduce tu nombre.
- **Apellidos**: Introduce tus apellidos.
- **Nickname**: Introduce un apodo único.
- **Tipo de Usuario**: Selecciona el tipo de usuario (Administrador o Usuario).
- **Pregunta de Seguridad**: Selecciona una pregunta de seguridad de la lista.
- **Respuesta**: Introduce la respuesta a la pregunta de seguridad seleccionada.
- **Contraseña**: Introduce una contraseña segura.
- **Repetir Contraseña**: Vuelve a introducir la contraseña para confirmarla.

### Pasos para Registrarse
1. Completa todos los campos con la información solicitada.
2. Acepta los términos y condiciones, verifica que eres mayor de 14 años y confirma que no eres un robot marcando las casillas correspondientes.
3. Haz clic en el botón **Enviar** para completar el registro.

### Validaciones
- Todos los campos deben estar llenos.
- Las contraseñas deben coincidir.
- El nickname debe ser único; si ya está en uso, se te pedirá que elijas otro.
- Si alguno de los campos no cumple con las validaciones, se mostrará un mensaje de error específico.

## Recuperación de Contraseña

### Acceso a la Pantalla de Recuperación de Contraseña
Si has olvidado tu contraseña, selecciona la opción **He olvidado mi contraseña** en la pantalla de inicio.

### Campos de Recuperación
La pantalla de recuperación de contraseña solicita la siguiente información:
- **Pregunta de Seguridad**: Selecciona la pregunta de seguridad que elegiste al registrarte.
- **Respuesta**: Introduce la respuesta a la pregunta de seguridad seleccionada.

### Pasos para Recuperar la Contraseña
1. Selecciona la pregunta de seguridad de la lista desplegable.
2. Introduce la respuesta correspondiente.
3. Haz clic en el botón **Aceptar**.

Si la respuesta es correcta, podrás restablecer tu contraseña. De lo contrario, se te notificará que la respuesta es incorrecta y tendrás que intentarlo nuevamente.

### Validaciones
- La respuesta debe coincidir con la respuesta proporcionada durante el registro.

## Pantalla de Denuncia para Usuarios y Administradores

### Acceso a la Pantalla de Denuncia
Para acceder a la pantalla de denuncia, inicia sesión en CityReport y selecciona la opción **Denunciar Problema** en el menú principal.

### Campos de la Denuncia
La pantalla de denuncia solicita la siguiente información:
- **Nombre del Problema**: Introduce un título descriptivo para el problema.
- **Foto del Problema**: Añade una foto que muestre el problema. *(Nota: actualmente, esto puede ser un campo de texto de demostración, pero la funcionalidad de cargar fotos puede ser implementada en el futuro)*.
- **Código Postal**: Introduce el código postal del área donde se encuentra el problema.
- **Categoría**: Selecciona la categoría del problema (Leve, Normal, Grave, Muy Grave).
- **Descripción del Problema**: Proporciona una descripción detallada del problema.

### Pasos para Enviar una Denuncia
1. Rellena todos los campos con la información solicitada.
2. Haz clic en el botón **Enviar Denuncia** para enviar tu reporte.

### Validaciones
- Todos los campos deben estar llenos antes de enviar la denuncia.
- Asegúrate de que la información proporcionada sea precisa y completa para facilitar la resolución del problema.

### Navegación Adicional en la Pantalla de Denuncia
Además de enviar denuncias, esta pantalla ofrece opciones adicionales:
- **Ajustes de Usuario**: Permite acceder a la configuración de tu cuenta de usuario.
- **Estado de Denuncias**: Muestra el estado actual de las denuncias que has enviado.
- **Denuncias Favoritas**: Accede a una lista de tus denuncias favoritas o más importantes.

### Interacción con los Botones
- **Enviar Denuncia**: Al hacer clic en este botón, tu denuncia será enviada al sistema. Si la denuncia se envía correctamente, se te redirigirá a una pantalla de confirmación.
- **Ajustes de Usuario**: Al hacer clic en este botón, se abrirá una nueva ventana con la configuración de tu cuenta.
- **Estado de Denuncias**: Al hacer clic en este botón, podrás ver el estado de todas tus denuncias en curso.
- **Denuncias Favoritas**: Al hacer clic en este botón, se abrirá una lista de tus denuncias favoritas.

### Ejemplo de Uso
Registro de una Denuncia
- **Nombre del Problema**: Escribe "Bache en la calle principal".
- **Foto del Problema**: Escribe una descripción como "Foto del bache".
- **Código Postal**: Introduce "08001".
- **Categoría**: Selecciona "Grave".
- **Descripción del Problema**: Escribe "Hay un gran bache en la calle principal que causa problemas de tráfico".

Una vez llenados todos los campos, haz clic en **Enviar Denuncia**. Si todos los campos están correctos, se te mostrará una confirmación de que la denuncia ha sido enviada correctamente.

## Pantalla de Alerta de Denuncia

### Acceso a la Pantalla de Alerta de Denuncia
La pantalla de Alerta de Denuncia se abre automáticamente si el sistema detecta que el problema que intentas denunciar ya ha sido registrado.

### Componentes de la Pantalla de Alerta de Denuncia
- **Mensaje de Alerta**: Indica que el problema ya ha sido denunciado.
- **Pregunta de Confirmación**: "¿Te refieres a esta denuncia?".
- **Foto del Problema**: Muestra una foto del problema denunciado.
- **Código Postal**: Muestra el código postal del problema denunciado.
- **Descripción de la Denuncia**: Proporciona una descripción detallada del problema ya denunciado.

### Botones de Confirmación
- **Sí**: Confirma que el problema que estás denunciando es el mismo y te redirige a la pantalla de Usuarios.
- **No**: Indica que el problema que estás denunciando es diferente y te redirige a la pantalla de Estado de Denuncias.

### Pasos para Confirmar o Rechazar la Denuncia
1. **Revisa la Información**: Verifica la foto, el código postal y la descripción del problema ya denunciado.
2. **Confirma o Rechaza**:
    - Si el problema es el mismo, haz clic en **Sí**.
    - Si el problema es diferente, haz clic en **No**.

## Pantalla de Estado de Denuncia

### Acceso a la Pantalla de Estado de Denuncia
Para acceder a esta pantalla, selecciona la opción **Estado de Denuncias** en el menú principal.

### Componentes de la Pantalla de Estado de Denuncia
- **Bienvenida**: Mensaje de bienvenida a la pantalla de Usuarios.
- **Ajustes de Usuario**: Botón que permite acceder a la configuración de la cuenta de usuario.
- **Estado de Denuncia**: Título de la sección.
- **Tabla de Estado de Denuncias**:
    - **Código Postal**: Código postal donde se encuentra el problema.
    - **Categoría**: Categoría del problema denunciado.
    - **Estado**: Estado actual de la denuncia (En proceso, Solucionada, etc.).
    - **Imagen**: Foto del problema.
    - **Favorita**: Indica si la denuncia es una de tus favoritas.
- **Denuncias Favoritas**: Botón para acceder a la lista de denuncias favoritas.
- **Denunciar Problema**: Botón para iniciar una nueva denuncia.

### Pasos para Ver el Estado de las Denuncias
1. **Revisa la Tabla**: La tabla muestra una lista de denuncias con su estado actual.
2. **Navega a Opciones Adicionales**:
    - **Denunc

ias Favoritas**: Haz clic en el botón para ver tus denuncias favoritas.
    - **Denunciar Problema**: Haz clic en el botón para reportar un nuevo problema.

## Pantalla de Denuncias Favoritas

### Acceso a la Pantalla de Denuncias Favoritas
Para acceder a esta pantalla, selecciona la opción **Denuncias Favoritas** en el menú principal.

### Componentes de la Pantalla de Denuncias Favoritas
- **Bienvenida**: Mensaje de bienvenida a la pantalla de Usuarios.
- **Ajustes de Usuario**: Botón que permite acceder a la configuración de la cuenta de usuario.
- **Denuncias Favoritas**: Título de la sección.
- **Tabla de Denuncias Favoritas**:
    - **Código Postal**: Código postal donde se encuentra el problema.
    - **Categoría**: Categoría del problema denunciado.
    - **Estado**: Estado actual de la denuncia (En proceso, Solucionada, etc.).
    - **Imagen**: Foto del problema.
- **Denunciar Problema**: Botón para iniciar una nueva denuncia.
- **Estado de Denuncias**: Botón para ver el estado actual de todas las denuncias.

### Pasos para Gestionar Denuncias Favoritas
1. **Revisa la Tabla**: La tabla muestra una lista de tus denuncias favoritas.
2. **Navega a Opciones Adicionales**:
    - **Denunciar Problema**: Haz clic en el botón para reportar un nuevo problema.
    - **Estado de Denuncias**: Haz clic en el botón para ver el estado de todas las denuncias.

## Pantalla de Administración

### Acceso a la Pantalla de Administración
Para acceder a esta pantalla, inicia sesión como administrador y selecciona la opción correspondiente en el menú principal.

### Componentes de la Pantalla de Administración
- **Bienvenida**: Mensaje de bienvenida a la pantalla de administradores.
- **Ajustes Administrador**: Botón que permite acceder a la configuración del administrador.
- **Denuncias pendientes de autorizar**:
    - **Categoría**: Selector de categoría de denuncias.
    - **Campo de búsqueda**: Permite buscar denuncias por código postal.
    - **Botón de búsqueda**: Ejecuta la búsqueda de denuncias.
- **Tabla de Denuncias Pendientes**:
    - **Código Postal**: Código postal donde se encuentra el problema denunciado.
    - **Categoría**: Categoría del problema.
    - **Descripción**: Descripción detallada del problema.
    - **Imagen**: Representación visual del problema.
    - **Favorita**: Indicador si la denuncia es marcada como favorita.
- **Botones de Acción**:
    - **Denegar**: Rechaza la denuncia seleccionada.
    - **Autorizar**: Aprueba la denuncia seleccionada.
- **Otras Funcionalidades**:
    - **Denuncias Favoritas**: Permite ver las denuncias marcadas como favoritas.
    - **Denunciar Problema**: Permite iniciar una nueva denuncia desde la perspectiva administrativa.

### Pasos para Gestionar Denuncias Pendientes
1. **Revisar Denuncias**: Consulta la tabla para ver las denuncias pendientes.
2. **Filtrar Denuncias**:
    - Selecciona una categoría o introduce un código postal en el campo de búsqueda.
    - Haz clic en el botón **Buscar** para aplicar el filtro.
3. **Acciones sobre Denuncias**:
    - **Denegar**: Haz clic en **Denegar** para rechazar la denuncia seleccionada.
    - **Autorizar**: Haz clic en **Autorizar** para aprobar la denuncia seleccionada.
4. **Acceder a Otras Funcionalidades**:
    - **Denuncias Favoritas**: Haz clic en **Denuncias Favoritas** para ver las denuncias marcadas como favoritas.
    - **Denunciar Problema**: Haz clic en **Denunciar Problema** para iniciar una nueva denuncia.

## Ajustes de Usuario y Administrador
La pantalla de Ajustes de Usuario y Administrador te permite modificar tus datos personales y configurar tu cuenta en CityReport.

### Componentes de Ajustes
- **Editar Foto**: Permite cambiar la foto de perfil.
- **Nombre**: Campo para modificar el nombre.
- **Apellidos**: Campo para modificar los apellidos.
- **Código Postal**: Campo para modificar el código postal.
- **Cambiar Contraseña**: Permite cambiar la contraseña de la cuenta.

## Cambio de Contraseña
La pantalla de Cambio de Contraseña permite actualizar la contraseña de tu cuenta en CityReport.

### Componentes de Cambio de Contraseña
- **Contraseña Antigua**: Ingresa tu contraseña actual.
- **Nueva Contraseña**: Define tu nueva contraseña.
- **Repetir Nueva Contraseña**: Confirma tu nueva contraseña.

### Pasos para Cambiar la Contraseña
1. Ingresa tu contraseña actual.
2. Define tu nueva contraseña.
3. Confirma tu nueva contraseña.
4. Haz clic en **Aceptar** para confirmar el cambio de contraseña. Si deseas volver atrás, presiona el botón **Atrás**.