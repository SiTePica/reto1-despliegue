# Ampliación pendiente: servidor FTPS

Trabajo no abordado en la entrega del Reto 1. Se documenta aquí para poder retomarlo.

## Por qué

El enunciado pide probar la conexión en modo pasivo y activo. Esos dos modos
pertenecen a FTP y no existen en SFTP, que multiplexa comandos y datos dentro de una
única conexión SSH por el puerto 22. La memoria técnica razona esa diferencia en su
capítulo 10 y justifica la elección de SFTP.

Montar un servidor FTPS en paralelo permitiría demostrar ambos modos de forma
literal, a costa de exponer un servicio adicional.

## Qué habría que hacer

1. Instalar `vsftpd` y habilitar TLS, reutilizando los certificados ya generados o
   emitiendo uno propio para el servicio.
2. Deshabilitar explícitamente el acceso anónimo. A diferencia de SFTP, donde no
   existe esa modalidad, en FTP la cuenta `anonymous` sí puede estar habilitada y su
   desactivación es una tarea de configuración.
3. Confinar a los usuarios a su directorio mediante `chroot_local_user`.
4. Definir un rango de puertos para el modo pasivo y abrirlo en el cortafuegos, que
   hoy solo admite los puertos 22, 80 y 443.
5. Probar ambos modos desde un cliente que permita alternarlos y documentar la
   diferencia observada en el tráfico.

## Qué hay que sopesar antes

Cada servicio adicional amplía la superficie expuesta. FTPS necesita un rango de
puertos abierto, mientras que SFTP se resuelve con uno solo, de modo que la
ampliación empeora la postura de seguridad del servidor. Tendría sentido únicamente
si algún cliente exigiera FTP por compatibilidad con herramientas antiguas.
