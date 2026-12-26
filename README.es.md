[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">RemoteApp, NPS y AAA de Cisco</h1>

<p align="center"><a href="https://youtu.be/Ss2mVlgVoF8">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./configs/">Archivos de configuración</a></p>

El laboratorio de Windows Server 2025 sigue dos decisiones de acceso. Primero, el usuario abre una herramienta de IIS publicada. Luego, una sesión de Cisco recibe un nivel de privilegio mediante RADIUS.

![Topología original · RemoteApp, NPS y AAA de Cisco](images/01-topologia.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Recursos RD Web](images/04-rdweb-access-work-resources.png) | Imagen 04 |
| 2 | [Inicio de RemoteApp](images/07-remoteapp-iis-desde-rdp.png) | Imagen 07 |
| 3 | [Clientes RADIUS](images/11-nps-radius-clients.png) | Imagen 11 |
| 4 | [Políticas de NPS](images/12-nps-network-policies.png) | Imagen 12 |
| 5 | [Rol de operador](images/18-r1-show-privilege-operador1.png) | Imagen 18 |
| 6 | [Rol de administrador](images/19-r1-show-privilege-admin15.png) | Imagen 19 |

Anota el recurso que pudo abrir la identidad y el nivel que le asignó el router. El éxito de la autenticación por sí solo no da esas respuestas.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md) · [Microsoft NPS](https://learn.microsoft.com/windows-server/networking/technologies/nps/nps-plan-server)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
