# Reto Profesional 1 · The Secure Stack

Despliegue de aplicaciones web (0614) · 2.º DAW · Curso 2026-2027
Luis Gabriel Estarlich Olivera

Infraestructura web montada desde cero sobre Ubuntu Server: un servidor que aloja
dos sitios de clientes en una sola dirección IP, con las comunicaciones cifradas y
una vía segura para que los desarrolladores suban sus archivos.

## Qué incluye

| Carpeta | Contenido |
|---|---|
| `config/nginx/` | Virtual Hosts de los dos sitios: redirección en el puerto 80 y servicio cifrado en el 443 |
| `config/ssh/` | Bloque `Match Group` que confina a los usuarios de transferencia |
| `config/netplan/` | Configuración de red con dirección estática |
| `sitios/` | Páginas de prueba, cuya única función es distinguir un Virtual Host del otro |
| `evidencias/` | 22 capturas numeradas en el orden en que se realizaron las comprobaciones |
| `docs/` | Memoria técnica de instalación y manual de administración segura |

## Entorno

- Ubuntu Server 26.04.1 LTS sobre VirtualBox, red en modo puente
- Nginx 1.28.3
- Dominios de prueba `vastaya.test` y `tienda.test`, resueltos por fichero de equipos
- Dirección estática `192.168.1.210/24`

## Qué se verifica

1. **Aislamiento entre Virtual Hosts.** Ambos dominios resuelven a la misma IP y son
   atendidos por el mismo proceso, pero cada uno entrega su propio contenido.
2. **Cifrado.** Certificado propio por dominio y servicio activo en el puerto 443.
3. **Redirección forzada.** El puerto 80 devuelve `301` con destino en HTTPS.
4. **Endurecimiento.** Versión del servidor oculta, cuatro cabeceras de seguridad y
   cortafuegos limitado a los puertos 22, 80 y 443.
5. **Transferencia segura.** Usuario sin intérprete de comandos, confinado a su
   directorio, con permisos acotados y cuota de disco cuyo cumplimiento se comprueba.

El detalle de cada paso, las incidencias encontradas durante el despliegue y las
limitaciones conocidas están en la memoria técnica.

## Nota sobre el material criptográfico

Este repositorio no contiene certificados ni claves privadas. Las claves residen en
`/etc/ssl/private` en el servidor y no deben salir de ahí. El procedimiento para
generarlas y renovarlas está documentado en el manual de administración.
