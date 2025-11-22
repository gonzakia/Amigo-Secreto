# Amigo Secreto

Aplicación web para organizar y jugar Amigo Secreto en familia o con amigos.
La idea es que cada persona pueda:

* Crear sorteos con reglas y restricciones.
* Unirse a sorteos usando un código o enlace.
* Ver a su amigo secreto y gestionar listas de deseos

 <h2>Flujo general de la aplicación</h2>

1. <strong>Autenticación</strong>
    * Registro de usuario (correo/usuario + contraseña).
    * Inicio de sesión.

    Si un usuario entra a un sorteo sin haber iniciado sesión, se le redirige a login/registro y, al terminar, vuelve automáticamente a la pantalla del sorteo.

2. <strong>Menú principal</strong>

     Tras iniciar sesión, el usuario verá tres opciones principales:
    * Crear un sorteo nuevo
    * Unirme a un sorteo (mediante código o enlace)
    * Mis sorteos (lista de sorteos en los que participa)
  
<h3>Crear un sorteo</h3>

Cuando el usuario selecciona <strong>“Crear un sorteo”</strong>:
  1. Se piden los datos básicos del sorteo/evento:
     
      * Nombre del sorteo/evento.
      * Fecha del intercambio.
      * Presupuesto aproximado.
      * Nombre del organizador (por defecto, el nombre del usuario autenticado).
      * Opción tipo “switch” / checkbox: “El organizador también participa”.

  2. Se define la lista de participantes:
      
      * Lista de nombres de todos los jugadores.
      * Posibilidad de añadir restricciones:
        * Por ejemplo: “A X no le puede salir Y (ni Z, etc.)”.

  3. Confirmación:

      * Resumen de todos los datos: nombre del evento, fecha, presupuesto, lista de jugadores, restricciones.
      * Al confirmar, la aplicación:
        * Guarda el sorteo.
        * Genera un código y/o enlace para invitar a otros jugadores.

  4. Permisos del organizador:

      * El sorteo aparece en la sección “Mis sorteos”.
      * El organizador puede:
        * Editar detalles como fecha, presupuesto, nombre del evento.
        * Ver el estado del sorteo (quién ya se unió, qué nombres quedan por vincular, etc.).
       
<h3>Unirse a un sorteo</h3>

Los jugadores pueden unirse de dos formas:

  1. Ingresando un código de sorteo en la opción “Unirme a un sorteo”.
  2. Entrando por un enlace directo que los lleve a la página del sorteo.

Si el usuario no ha iniciado sesión:

  * Se le redirige al flujo de login/registro.
  * Al completar, vuelve automáticamente al sorteo correspondiente.

<h4>Primera vez que un usuario entra a un sorteo</h4>

  * Se muestra la lista de nombres disponibles (los que definió el organizador, menos aquellos que ya estén vinculados a cuentas de otros usuarios).
  * El usuario escoge su nombre en el sorteo.
  * Ese nombre queda vinculado permanentemente a su cuenta.
  * A partir de ese momento:
    * El usuario puede ver quién es su amigo secreto.
    * Puede ver los detalles del sorteo (fecha, presupuesto, etc.).
    * No puede editar los datos del sorteo (eso solo lo hace el organizador).
   
<h3>Listas de deseos</h3>

Cada jugador tiene su propia “pantalla” dentro de un sorteo, donde puede gestionar sus deseos.

Hay dos tipos de lista:

  1. Lista pública

      * Cualquier jugador del sorteo la puede ver.
      * Los ítems aparecen sin mostrar quién los añadió (lista colectiva anónima).

  2. Lista privada

      * Solo la puede ver la persona a la que le tocó ese jugador como amigo secreto.

Reglas:

  * Todo ítem que se añada a la lista pública también se añade automáticamente a la privada del mismo jugador.
  * Los jugadores pueden:
    * Ver la lista pública completa (sin nombres).
    * Ver la lista privada solo de su amigo secreto.

<h3>Mis sorteos</h3>

En la opción “Mis sorteos” (nombre tentativo, también podría ser “Mis eventos” o “Mis intercambios”):

  * Se muestra una lista de todos los sorteos en los que el usuario participa:
    * Como organizador.
    * Como jugador.

Al hacer clic en un sorteo:

  * Si es organizador:
    * Ve todos los detalles del sorteo.
    * Puede editar datos (fecha, presupuesto, etc.).
    * Tiene además todas las capacidades de un jugador (ver su propio amigo secreto, gestionar sus listas de deseos, etc.).

  * Si es solo jugador:
    * Ve los detalles del sorteo (solo lectura).
    * Ve quién es su amigo secreto.
    * Gestiona sus listas de deseos (pública y privada).
    * Ve la lista pública y la lista privada de su amigo secreto.
   
<h2>Funcionalidades para el MVP</h2>

El MVP mínimo debería incluir:

  * Registro e inicio de sesión de usuarios.
  * Creación de sorteos con:
    * Nombre del evento.
    * Fecha.
    * Presupuesto.
    * Nombre del organizador.
    * Opción de si el organizador juega o no.
    * Lista de jugadores.
    * Restricciones básicas entre jugadores.
  * Generación de código (y/o enlace) para un sorteo.
  * Unión a un sorteo mediante código/enlace.
  * Vinculación de cuenta a un nombre de jugador.
  * Asignación de amigo secreto respetando restricciones.
  * Sección “Mis sorteos” con:
    * Vista de detalle para organizador (con edición básica).
    * Vista de detalle para jugador (solo lectura).
    * Listas de deseos:
      * Lista pública.
      * Lista privada del amigo secreto.
