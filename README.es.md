<p align="right"><a href="README.md">English</a></p>

<h1 align="center">RemoteApp, IIS, NPS/RADIUS y AAA de Cisco con Windows Server 2025</h1>

[Video](https://youtu.be/Ss2mVlgVoF8) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuraciones](configs/)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación. Los archivos de configuración contienen marcadores en los campos privados. Úsalos como referencia.

Windows Server 2025 publica un sitio de IIS a través de RemoteApp. En el mismo entorno, NPS actúa como servidor RADIUS de R1. Las dos sesiones SSH muestran cómo el grupo de Active Directory determina el nivel de privilegio en Cisco.

## Índice

1. [Objetivo](#objetivo)
2. [Topología y direccionamiento](#topología-y-direccionamiento)
3. [Estructura del repositorio](#estructura-del-repositorio)
4. [Servicios configurados](#servicios-configurados)
5. [IIS y página personalizada](#iis-y-página-personalizada)
6. [RD Web Access clásico](#rd-web-access-clásico)
7. [Prueba de RemoteApp con xfreerdp3](#prueba-de-remoteapp-con-xfreerdp3)
8. [RD Web Client HTML5](#rd-web-client-html5)
9. [NPS/RADIUS en Windows Server](#npsradius-en-windows-server)
10. [Políticas NPS para privilegio Cisco](#políticas-nps-para-privilegio-cisco)
11. [AAA/RADIUS en R1](#aaaradius-en-r1)
12. [Configuración AAA principal en R1](#configuración-aaa-principal-en-r1)
13. [Configuración SSH y líneas VTY](#configuración-ssh-y-líneas-vty)
14. [Usuario local de respaldo](#usuario-local-de-respaldo)
15. [Validación con usuario local](#validación-con-usuario-local)
16. [Validación SSH por RADIUS desde Kali](#validación-ssh-por-radius-desde-kali)
17. [Verificación de privilegios asignados](#verificación-de-privilegios-asignados)
18. [Verificación de servidores RADIUS en R1](#verificación-de-servidores-radius-en-r1)
19. [Verificación de sesiones AAA](#verificación-de-sesiones-aaa)
20. [Debug AAA y RADIUS](#debug-aaa-y-radius)
21. [Comandos útiles](#comandos-útiles)
22. [Resumen de validación](#resumen-de-validación)
23. [Resultado](#resultado)
24. [Conclusión](#conclusión)

## Objetivo

El objetivo de este laboratorio es implementar una infraestructura de acceso remoto usando Windows Server 2025, Remote Desktop Services, RemoteApp, IIS, RD Web Access clásico, RD Web Client HTML5 y RD Gateway.

También configuré NPS como servidor RADIUS de un router Cisco IOSv. Al abrir una sesión SSH, R1 consulta al servidor NPS. La directiva que coincide con el grupo de Active Directory determina el privilegio de la sesión.

La práctica consta de dos pruebas.

1. La publicación de una página IIS personalizada mediante RemoteApp.
2. La autenticación SSH del router R1 usando RADIUS/NPS con privilegio 15 y privilegio 1.

## Topología y direccionamiento

La topología se diseñó con un router central R1, dos switches, un cliente Kali Linux y un Windows Server 2025. R1 funciona como punto de enrutamiento entre la red del cliente y la red del servidor.

Del lado izquierdo se encuentra Kali Linux, que se utiliza para probar el acceso web, RemoteApp y SSH hacia el router. Del lado derecho se encuentra el Windows Server, donde se configuraron IIS, RDS, RD Web Access, RD Web Client HTML5, RD Gateway, Active Directory, DNS y NPS/RADIUS.

![Topología del laboratorio](images/01-topologia.png)

| Dispositivo | Interfaz | Dirección IP | Descripción |
|---|---|---:|---|
| R1 | Gi0/0 | `10.8.45.1/25` | Red cliente hacia SW1/Kali |
| R1 | Gi0/1 | `10.8.45.129/25` | Red servidor hacia SW2/Windows |
| SW1 | VLAN 20 | `10.8.45.2/25` | Administración de SW1 |
| SW2 | VLAN 10 | `10.8.45.131/25` | Administración de SW2 |
| Kali Linux | eth0 | `10.8.45.10/25` | Cliente de pruebas |
| Windows Server | Ethernet0 2 | `10.8.45.130/25` | IIS, RDS, RD Gateway y NPS |

La red `10.8.45.0/25` corresponde al segmento del cliente Kali. La red `10.8.45.128/25` corresponde al segmento del Windows Server. R1 permite la comunicación entre ambos segmentos y también actúa como cliente RADIUS frente al servidor NPS.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`configs/`](configs/) | Configuración de AAA y RADIUS en R1 y archivos de los dos switches. |
| [`images/`](images/) | Topología y evidencias de la práctica. La guía enlaza 23 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

### Archivos por equipo

- **R1** · [`R1.cfg`](configs/R1.cfg)
- **SW1** · [`SW1.cfg`](configs/SW1.cfg)
- **SW2** · [`SW2.cfg`](configs/SW2.cfg)

## Servicios configurados

En Windows Server 2025 se configuraron los siguientes servicios:

- Active Directory Domain Services.
- DNS.
- IIS con página personalizada.
- Remote Desktop Services.
- RemoteApp.
- RD Web Access clásico.
- RD Web Client HTML5.
- RD Gateway.
- NPS como servidor RADIUS.

En el router R1 se configuró:

- Usuario local de respaldo.
- SSH para administración remota.
- AAA.
- Autenticación por RADIUS.
- Autorización por RADIUS.
- Accounting hacia RADIUS.
- Verificación con `show aaa servers`.
- Verificación con `show aaa sessions`.
- Debug de AAA y RADIUS.

## IIS y página personalizada

IIS funciona como servidor web del laboratorio. La página personalizada identifica el entorno de seguridad de redes y contiene accesos hacia los servicios RDP publicados.

![Página personalizada de IIS](images/02-iis-pagina-personalizada.png)

En la captura se observa que la página web personalizada responde correctamente desde el cliente. La página muestra información del laboratorio y enlaces hacia los accesos de RemoteApp y RD Web Client HTML5.

La página IIS se encuentra publicada en:

```text
http://10.8.45.130/
```

## RD Web Access clásico

RD Web Access clásico es el portal tradicional de Remote Desktop Services. Desde este portal el usuario inicia sesión y visualiza los recursos publicados en la colección de RemoteApps.

![Inicio de sesión en RD Web Access clásico](images/03-rdweb-access-login.png)

En esta captura se muestra el inicio de sesión al portal clásico usando el usuario `LAB\admin15`. Este usuario pertenece al dominio del laboratorio y tiene permiso para abrir los recursos publicados.

![Recurso publicado en RD Web Access](images/04-rdweb-access-work-resources.png)

Aquí se observa el recurso **Laboratorio IIS RDS NPS AAA**. La RemoteApp ejecuta Microsoft Edge y abre la página personalizada de IIS. El usuario solo recibe la ventana de esa aplicación.

## Prueba de RemoteApp con xfreerdp3

Desde Kali Linux se utilizó `xfreerdp3` para abrir el archivo `.rdp` generado desde RD Web Access clásico.

![Ejecución del archivo RDP con xfreerdp3](images/remoteapp-client.png)

Toca la captura para ampliar la línea original. Para leerla en el móvil, aquí tienes un ejemplo en varias líneas. La barra invertida continúa el comando en Bash.

```bash
xfreerdp3 \
  cpub-LabIIS-LabRemoteApps-CmsRdsh.rdp \
  /u:admin15 /d:LAB \
  /size:1366x768 \
  /log-level:ERROR
```

Abrí el recurso publicado desde Kali con la cuenta de laboratorio del grupo de administración. La captura histórica muestra una excepción de certificado. El ejemplo de arriba omite esa excepción y la contraseña. Antes de abrir la sesión, valida el certificado del servidor. Sustituye el dominio de ejemplo `LAB` por el que corresponda.

![Inicio de sesión RDP](images/06-rdp-sesion-iniciando.png)

Esta imagen muestra la sesión remota iniciándose. El cliente RDP autentica al usuario contra el entorno de Windows Server y carga la RemoteApp publicada.

![Página IIS abierta desde RemoteApp](images/07-remoteapp-iis-desde-rdp.png)

Después de autenticarse, la RemoteApp abre Microsoft Edge y carga la página de IIS del laboratorio. Esto confirma que la página personalizada fue publicada correctamente mediante RemoteApp.

## RD Web Client HTML5

RD Web Client HTML5 es el cliente moderno de Remote Desktop Services. Permite abrir los recursos publicados directamente desde el navegador, sin depender de descargar manualmente un archivo `.rdp`.

![Inicio de sesión en RD Web Client HTML5](images/08-rdwebclient-html5-login.png)

La captura muestra el inicio de sesión en el cliente HTML5 usando el mismo dominio y usuario del laboratorio.

![Recurso publicado en RD Web Client HTML5](images/09-rdwebclient-html5-work-resources.png)

Aquí se observa el recurso disponible dentro del Web Client HTML5. Esto confirma que el feed de RemoteApps se entrega correctamente al usuario autenticado.

![RemoteApp abierta desde Web Client HTML5](images/10-rdwebclient-html5-recurso-abierto.png)

Al abrir el recurso desde el Web Client, el navegador remoto carga directamente la página de IIS. Esta prueba valida el funcionamiento de RD Web Client HTML5, RD Gateway y la RemoteApp publicada.

## NPS/RADIUS en Windows Server

NPS funciona como el servidor RADIUS del laboratorio. Su función es recibir solicitudes de autenticación enviadas por el router R1, validar los usuarios contra Active Directory y devolver una autorización de privilegio según la política correspondiente.

El flujo real de autenticación es el siguiente:

```text
Kali Linux 10.8.45.10
        |
        | SSH
        v
R1 10.8.45.1
        |
        | RADIUS
        v
Windows Server NPS 10.8.45.130
```

Kali no se autentica directamente contra NPS. Kali se conecta por SSH al router R1. Luego R1 consulta al servidor NPS usando RADIUS para validar el usuario y recibir el nivel de privilegio.

![Cliente RADIUS R1 en NPS](images/11-nps-radius-clients.png)

En la captura se observa el cliente RADIUS **R1**, configurado con la IP `10.8.45.129`. Esta IP corresponde a la interfaz de R1 del lado del Windows Server. Es importante porque NPS identifica al router por esa dirección cuando recibe las solicitudes RADIUS.

Datos principales del cliente RADIUS:

```text
Nombre: R1
Dirección IP: 10.8.45.129
Vendor: Cisco
Shared secret: <LAB_KEY>
Estado: Enabled
```

## Políticas NPS para privilegio Cisco

En NPS se configuraron dos políticas de red para separar los niveles de acceso al router.

![Políticas de red NPS](images/12-nps-network-policies.png)

En la captura se observan las políticas **Cisco AAA Privilege 15** y **Cisco AAA Privilege 1**. Estas políticas son las que permiten que NPS no solo autentique el usuario, sino que también devuelva el nivel de privilegio que R1 debe asignar.

### Política Cisco AAA Privilege 15

![Política Cisco AAA Privilege 15](images/13-nps-policy-privilege-15.png)

La política de privilegio 15 aplica al grupo:

```text
LAB\RADIUS_PRIV15
```

El usuario asociado a este grupo es:

```text
admin15
```

La política devuelve al router el atributo Cisco:

```text
Cisco-AV-Pair = shell:priv-lvl=15
```

Esto significa que, cuando `admin15` se conecta por SSH, NPS valida sus credenciales y le indica al router que debe entrar con privilegio 15. En Cisco IOS, el privilegio 15 representa acceso administrativo completo.

### Política Cisco AAA Privilege 1

![Política Cisco AAA Privilege 1](images/14-nps-policy-privilege-1.png)

La política de privilegio 1 aplica al grupo:

```text
LAB\RADIUS_PRIV1
```

El usuario asociado a este grupo es:

```text
operador1
```

La política devuelve al router el atributo Cisco:

```text
Cisco-AV-Pair = shell:priv-lvl=1
```

Esto significa que `operador1` puede autenticarse correctamente, pero entra con permisos básicos. Esta diferencia demuestra que RADIUS no solo permite o niega acceso, sino que también puede autorizar distintos niveles de privilegio.

## AAA/RADIUS en R1

AAA significa:

```text
Authentication
Authorization
Accounting
```

En R1

- **Authentication** valida el usuario y la contraseña.
- **Authorization** define qué nivel de privilegio tendrá el usuario después de autenticarse.
- **Accounting** registra eventos de inicio y cierre de sesión en el servidor RADIUS.

La configuración relevante del router se encuentra en:

```text
configs/R1.cfg
```

## Configuración AAA principal en R1

### Activación del modelo AAA

```cisco
aaa new-model
```

Este comando habilita el modelo AAA en Cisco IOS. Sin `aaa new-model`, el router no usaría listas de autenticación, autorización ni accounting definidas para consultar un servidor externo como RADIUS.

### Grupo de servidores RADIUS

```cisco
aaa group server radius NPS-GROUP
 server name NPS-SERVER
```

Este bloque crea el grupo `NPS-GROUP`, que representa al servidor RADIUS/NPS configurado en Windows Server. La idea es que las líneas de autenticación y autorización no apunten directamente a una IP, sino a un grupo de servidores RADIUS.

Servidor RADIUS configurado en R1

```text
10.8.45.130
```

### Servidor RADIUS

```cisco
radius server NPS-SERVER
 address ipv4 10.8.45.130 auth-port 1812 acct-port 1813
 key <LAB_KEY>
```

Este bloque define el servidor NPS como servidor RADIUS para R1.

- `10.8.45.130` es la IP del Windows Server.
- `auth-port 1812` se usa para autenticación RADIUS.
- `acct-port 1813` se usa para accounting RADIUS.
- `key <LAB_KEY>` es el secreto compartido entre R1 y NPS.

El secreto compartido debe coincidir en ambos lados. Si el secreto configurado en R1 no coincide con el de NPS, el servidor puede rechazar o ignorar las solicitudes del router.

### Interfaz origen para RADIUS

```cisco
ip radius source-interface GigabitEthernet0/1
```

Este comando hace que R1 envíe las solicitudes RADIUS usando como origen la IP de `GigabitEthernet0/1`, que en este laboratorio es:

```text
10.8.45.129
```

Esto es importante porque en NPS el cliente RADIUS R1 fue registrado con la IP `10.8.45.129`. Si el router enviara las solicitudes desde otra IP, NPS podría no reconocerlo como cliente autorizado.

### Autenticación de login

```cisco
aaa authentication login default group NPS-GROUP local
```

Esta línea define cómo se autentican los usuarios cuando intentan entrar al router.

El orden es:

```text
1. Primero consultar RADIUS mediante NPS-GROUP.
2. Si RADIUS no responde, usar la base local del router.
```

Por eso existe el usuario local `localadmin`. Ese usuario funciona como respaldo administrativo si el servidor RADIUS no está disponible.

### Autorización EXEC

```cisco
aaa authorization exec default group NPS-GROUP local if-authenticated
```

La autenticación solo valida si el usuario y la contraseña son correctos. La autorización EXEC define qué permisos recibirá el usuario al entrar.

En este caso, R1 consulta a NPS y espera recibir un atributo Cisco como:

```text
shell:priv-lvl=15
```

o

```text
shell:priv-lvl=1
```

Gracias a esta parte, `admin15` entra con privilegio 15 y `operador1` entra con privilegio 1. Sin esta configuración, el router podría autenticar el usuario, pero no aplicar correctamente el nivel de privilegio enviado por NPS.

### Accounting de sesiones

```cisco
aaa accounting exec default start-stop group NPS-GROUP
aaa accounting system default start-stop group NPS-GROUP
```

El accounting registra eventos relacionados con las sesiones. Con `start-stop`, el router envía información cuando una sesión inicia y cuando termina.

Esto permite que el servidor RADIUS registre los accesos. El resultado se valida con los contadores que aparecen en `show aaa servers`.

### Identificador común de sesión AAA

```cisco
aaa session-id common
```

Este comando permite que los registros AAA usen un identificador común de sesión. Ayuda a correlacionar eventos de autenticación, autorización y accounting dentro del router.

## Configuración SSH y líneas VTY

Para que Kali pueda conectarse remotamente al router, R1 fue configurado para aceptar SSH en las líneas VTY.

```cisco
ip ssh version 2
ip ssh time-out 60
line vty 0 4
 transport input ssh
 login authentication default
 authorization exec default
 accounting exec default
```

Esta configuración hace lo siguiente:

- `ip ssh version 2` habilita SSH versión 2.
- `transport input ssh` permite únicamente SSH en las líneas VTY.
- `login authentication default` aplica la lista AAA de autenticación.
- `authorization exec default` aplica la autorización AAA para asignar privilegios.
- `accounting exec default` registra la sesión mediante accounting.

En otras palabras, cuando Kali se conecta por SSH a R1, la línea VTY usa AAA. R1 recibe el intento de acceso, consulta a NPS por RADIUS y luego asigna el nivel de privilegio correspondiente.

## Usuario local de respaldo

```cisco
username localadmin privilege 15 secret <LAB_PASSWORD>
enable secret <LAB_PASSWORD>
```

El usuario `localadmin` se configuró como respaldo local. Esto es importante porque, si RADIUS falla o el Windows Server no responde, el router todavía puede ser administrado localmente.

El `enable secret` protege el acceso al modo privilegiado del router.

## Validación con usuario local

![Inicio de sesión local en R1](images/15-r1-login-local.png)

La captura muestra el acceso al router con el usuario local `localadmin`. Esta prueba valida que existe una cuenta de respaldo en R1 y que el equipo no depende únicamente del servidor RADIUS para administración.

Esta parte se relaciona con la configuración:

```cisco
username localadmin privilege 15 secret <LAB_PASSWORD>
aaa authentication login default group NPS-GROUP local
```

El `local` al final de la línea AAA indica que la base local del router puede usarse como respaldo si RADIUS no responde.

## Validación SSH por RADIUS desde Kali

Para conectarse desde Kali fue necesario usar opciones SSH heredadas porque Cisco IOSv utiliza algoritmos antiguos que OpenSSH moderno bloquea por defecto.

### Prueba SSH con admin15

![SSH desde Kali con admin15](images/16-kali-ssh-admin15.png)

Kali se conecta por SSH hacia R1 usando el usuario `admin15`.

Sesión registrada en el laboratorio. La imagen de IOS requería opciones de compatibilidad antiguas. Para repetir la comprobación, utiliza una imagen actual y los algoritmos predeterminados del cliente.

```bash
ssh admin15@10.8.45.1
```

Esta prueba se relaciona directamente con estas configuraciones del router:

```cisco
line vty 0 4
 transport input ssh
 login authentication default
 authorization exec default
 accounting exec default
```

Cuando `admin15` intenta entrar, R1 recibe la conexión SSH y usa la lista AAA `default`. Luego consulta al servidor NPS mediante RADIUS. Como `admin15` pertenece al grupo `RADIUS_PRIV15`, NPS devuelve:

```text
shell:priv-lvl=15
```

Por eso el usuario entra con permisos administrativos.

### Prueba SSH con operador1

![SSH desde Kali con operador1](images/17-kali-ssh-operador1.png)

Kali se conecta por SSH hacia R1 usando el usuario `operador1`.

Sesión registrada en el laboratorio. La imagen de IOS requería opciones de compatibilidad antiguas. Para repetir la comprobación, utiliza una imagen actual y los algoritmos predeterminados del cliente.

```bash
ssh operador1@10.8.45.1
```

`operador1` también se autentica mediante RADIUS, pero pertenece al grupo `RADIUS_PRIV1`. Por eso NPS devuelve:

```text
shell:priv-lvl=1
```

Esto permite que el usuario entre al router, pero con privilegios limitados. La prueba demuestra que el acceso no es igual para todos los usuarios y que la autorización se controla desde NPS.

## Verificación de privilegios asignados

### Privilegio de operador1

![show privilege operador1](images/18-r1-show-privilege-operador1.png)

Con `show privilege` se confirma que `operador1` quedó en nivel 1.

Esto valida que la política **Cisco AAA Privilege 1** funcionó correctamente y que R1 aplicó el atributo enviado por NPS:

```text
shell:priv-lvl=1
```

El nivel 1 representa acceso básico. El usuario puede entrar al router, pero no tiene permisos administrativos completos.

### Privilegio de admin15

![show privilege admin15](images/19-r1-show-privilege-admin15.png)

Con `show privilege` se confirma que `admin15` quedó en nivel 15.

Esto valida que la política **Cisco AAA Privilege 15** funcionó correctamente y que R1 aplicó el atributo enviado por NPS:

```text
shell:priv-lvl=15
```

El nivel 15 representa acceso administrativo completo en Cisco IOS.

## Verificación de servidores RADIUS en R1

![show aaa servers parte 1](images/20-r1-show-aaa-servers-1.png)

El comando `show aaa servers` confirma que R1 tiene comunicación con el servidor RADIUS `10.8.45.130`.

La salida confirma la parte de configuración:

```cisco
radius server NPS-SERVER
 address ipv4 10.8.45.130 auth-port 1812 acct-port 1813
 key <LAB_KEY>
```

En la salida se observa que el servidor se encuentra en estado operativo y que se han procesado solicitudes de autenticación.

![show aaa servers parte 2](images/21-r1-show-aaa-servers-2.png)

La continuación del comando muestra contadores relacionados con autenticación y accounting. Estos contadores demuestran que R1 no solo tiene configurado el servidor RADIUS, sino que realmente lo utilizó durante las pruebas.

Los contadores más importantes son:

- Solicitudes de autenticación.
- Respuestas aceptadas.
- Respuestas rechazadas.
- Transacciones exitosas.
- Solicitudes de accounting.
- Registros de inicio y cierre de sesión.

Esto se relaciona con:

```cisco
aaa accounting exec default start-stop group NPS-GROUP
aaa accounting system default start-stop group NPS-GROUP
```

## Verificación de sesiones AAA

![show aaa sessions](images/22-r1-show-aaa-sessions.png)

El comando `show aaa sessions` muestra sesiones AAA activas o recientes dentro del router. En la captura se observan usuarios como `localadmin`, `admin15` y `operador1`.

Esta prueba confirma que las sesiones de acceso fueron procesadas por el sistema AAA del router. También demuestra que las pruebas SSH desde Kali quedaron registradas dentro del estado AAA de R1.

## Debug AAA y RADIUS

```cisco
debug aaa authentication
debug aaa authorization
debug aaa accounting
debug radius
```

Estos comandos permiten observar en tiempo real el proceso AAA y la comunicación RADIUS del router.

![Activación de debug AAA y RADIUS en R1](images/23-debug-aaa-radius-activo.png)

La captura muestra la activación de los comandos de depuración para el proceso AAA y RADIUS en R1. Se ejecutan `debug aaa authentication`, `debug aaa authorization` y `debug radius`.

Estos debug permiten validar que R1 estaba preparado para mostrar eventos relacionados con:

- Intentos de autenticación.
- Respuestas del servidor NPS.
- Asignación de autorización.
- Comunicación RADIUS.
- Procesamiento AAA del router.

Para apagar los debug:

```cisco
undebug all
show debugging
```

## Comandos útiles

### Verificación en R1

```cisco
show ip interface brief
show running-config | section aaa
show running-config | section radius
show running-config | section line vty
show aaa servers
show aaa sessions
show users
show privilege
```

### Eventos de depuración

```cisco
terminal monitor
debug aaa authentication
debug aaa authorization
debug aaa accounting
debug radius
```

### Apagar debug

```cisco
undebug all
show debugging
```

## Resumen de validación

| Requisito | Comprobación de la sesión original |
| --- | --- |
| Página IIS personalizada | La página está disponible en el servidor web. |
| Publicación mediante RemoteApp | Al abrir la aplicación publicada se muestra el sitio de IIS. |
| RD Web Access clásico | El portal muestra el recurso asignado. |
| Cliente RDP | La sesión de `xfreerdp3` abre la aplicación. |
| RD Web Client HTML5 y RD Gateway | El cliente web abre la página a través de la sesión remota. |
| Servidor NPS | R1 figura como cliente RADIUS. |
| Directiva de administración | La sesión de SSH devuelve el nivel `15` con `show privilege`. |
| Directiva de operación | La segunda sesión devuelve el nivel `1`. |
| Respaldo local | La sección de validación local recoge la prueba de acceso de respaldo. |
| Servidor RADIUS en R1 | `show aaa servers` recoge el estado y los intercambios. |
| Sesiones | `show aaa sessions` permite identificar las sesiones registradas. |
| Diagnóstico | Los eventos de AAA y RADIUS permiten relacionar las solicitudes con el resultado de autorización. |

## Resultado

La aplicación publicada abrió la página de IIS. Desde Kali, `show privilege` devolvió `15` para `admin15` y `1` para `operador1`. El router registró las sesiones e intercambió mensajes RADIUS con NPS.

### Separar la publicación de la autorización

Si el recurso aparece en el portal pero la ventana no abre, verifica la asignación de la colección y la sesión del host. Para comprobar los privilegios en IOS, inicia una sesión nueva con cada cuenta del laboratorio y guarda por separado su resultado de `show privilege`. Relaciona cada sesión con la directiva de NPS que coincidió. Ver la página de IIS solo comprueba el recorrido de RemoteApp.

## Conclusión

También se implementó NPS como servidor RADIUS para centralizar la autenticación del router Cisco IOSv. R1 fue configurado con AAA para autenticar usuarios por RADIUS, autorizar niveles de privilegio mediante `Cisco-AV-Pair` y registrar sesiones mediante accounting.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
