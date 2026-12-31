# Windows Server 2025 — Infrastructure Lab

## 1. Descripción del proyecto

Implementación de una infraestructura empresarial de laboratorio utilizando **Windows Server 2025**, **Windows 11 Pro** y **Oracle VirtualBox**.

El proyecto tiene como finalidad poner en práctica tareas de administración de sistemas e infraestructura IT, mediante la instalación, configuración e integración de servicios fundamentales para una red corporativa.

Se implementó un dominio empresarial con Active Directory, resolución de nombres mediante DNS, administración centralizada de usuarios y grupos, políticas de seguridad mediante Group Policy y recursos compartidos a través de SMB.

Además, se integró un equipo cliente Windows 11 al dominio para comprobar el funcionamiento de los servicios desde la perspectiva de los usuarios de la organización.

Este laboratorio forma parte de un proyecto personal de aprendizaje práctico orientado a **Infrastructure IT, System Administration, Cloud Computing y Cybersecurity**.

---

## 2. Objetivos

- Instalar y configurar Windows Server 2025.
- Implementar un dominio empresarial mediante Active Directory Domain Services.
- Administrar usuarios, grupos y unidades organizativas.
- Configurar y administrar el servicio DNS.
- Implementar políticas de grupo (GPO).
- Establecer políticas de contraseñas y bloqueo de cuentas.
- Configurar recursos compartidos mediante SMB.
- Administrar permisos NTFS y permisos de acceso SMB.
- Integrar equipos Windows al dominio.
- Realizar pruebas de conectividad, autenticación y acceso a recursos.
- Documentar las configuraciones y evidencias técnicas.

---

## 3. Tecnologías y herramientas utilizadas

| Tecnología / Herramienta | Aplicación |
|---|---|
| Windows Server 2025 | Sistema operativo del servidor. |
| Windows 11 Pro | Sistema operativo del cliente. |
| Oracle VirtualBox | Plataforma de virtualización. |
| Active Directory Domain Services | Administración centralizada de identidades. |
| DNS Server | Resolución de nombres y localización de servicios. |
| Group Policy (GPO) | Administración de políticas y restricciones. |
| SMB | Compartición de archivos y carpetas. |
| PowerShell | Administración y automatización del servidor. |
| OpenSSH | Administración remota mediante SSH. |
| Git | Control de versiones. |
| GitHub | Almacenamiento y documentación del proyecto. |

---

## 4. Arquitectura de infraestructura

Se implementó una arquitectura de red compuesta por un servidor Windows Server 2025 y un cliente Windows 11 Pro, conectados mediante una red Host-Only de VirtualBox.

### 4.1 Componentes de la infraestructura

| Equipo | Nombre | Dirección IP | Función |
|---|---|---|---|
| Equipo físico | DESKTOP-E7B9E3V | 192.168.56.1 | Host de virtualización. |
| Servidor | SRV-DC01 | 192.168.56.10 | Controlador de dominio y servidor DNS. |
| Cliente | PC-CLIENTE01 | 192.168.56.20 | Equipo cliente del dominio. |

**Parámetros de red:**

- Red: `192.168.56.0/24`
- Máscara: `255.255.255.0`
- Dominio: `corp.test`
- Nombre NetBIOS: `CORP`
- Servidor DNS: `192.168.56.10`

Las máquinas virtuales utilizan dos adaptadores de red:

- **Host-Only:** comunicación entre el servidor, el cliente y el equipo físico.
- **NAT:** conectividad hacia Internet.

### 4.2 Esquema lógico

```text
                    INTERNET
                       |
                 VIRTUALBOX NAT
                       |
              +------------------+
              |    VIRTUALBOX    |
              |                  |
              |    HOST-ONLY     |
              |  192.168.56.0/24 |
              +------------------+
                    /       \
                   /         \
       +----------------+  +----------------+
       |   SRV-DC01     |  | PC-CLIENTE01   |
       | Windows Server |  | Windows 11 Pro |
       |                |  |                |
       | 192.168.56.10  |  | 192.168.56.20  |
       |                |  |                |
       | Active         |  | Cliente del    |
       | Directory      |  | dominio        |
       | DNS            |  |                |
       | SMB            |  |                |
       +----------------+  +----------------+
                |
             DOMINIO
             corp.test
```

---

## 5. Implementaciones realizadas

### 5.1 Instalación y configuración de Windows Server

- Instalación de Windows Server 2025 Standard Evaluation.
- Configuración del nombre del servidor.
- Configuración de adaptadores de red.
- Asignación de dirección IP estática.
- Instalación de roles y herramientas administrativas.
- Verificación de servicios principales.

### 5.2 Active Directory Domain Services

- Instalación del rol AD DS.
- Creación del bosque y dominio `corp.test`.
- Promoción del servidor como controlador de dominio.
- Creación de unidades organizativas (OU).
- Creación y administración de usuarios.
- Creación de grupos globales de seguridad.
- Asignación de usuarios a grupos.
- Administración de cuentas y contraseñas.
- Configuración de la política predeterminada de contraseñas del dominio.

### 5.3 DNS Server

- Instalación y configuración del servicio DNS.
- Creación y verificación de zonas DNS.
- Configuración de reenviadores.
- Consulta de registros DNS.
- Verificación de registros SRV de Active Directory.
- Pruebas de resolución de nombres internos y externos.

### 5.4 Group Policy (GPO)

Se creó e implementó la política:

`GPO_Restringir_Panel_Control`

Configuraciones realizadas:

- Creación de una GPO.
- Configuración de valores del Registro.
- Vinculación de la política a una unidad organizativa.
- Actualización de políticas en el cliente.
- Verificación mediante `gpresult`.
- Comprobación de la restricción desde Windows 11.

### 5.5 Integración del cliente Windows 11

- Configuración de red y DNS.
- Unión del equipo al dominio `corp.test`.
- Inicio de sesión mediante cuentas de Active Directory.
- Verificación de identidad del usuario.
- Comprobación de aplicación de políticas de grupo.

### 5.6 Recursos compartidos SMB

Se creó el recurso compartido:

`\\SRV-DC01\Sistemas`

Configuraciones realizadas:

- Creación de directorio en el servidor.
- Configuración de permisos NTFS.
- Publicación mediante SMB.
- Asignación de permisos a grupos de seguridad.
- Pruebas de acceso desde Windows 11.
- Verificación de acceso permitido y denegado según los permisos configurados.

---

## 6. Resultados y verificaciones

Se realizaron pruebas para comprobar el funcionamiento de los servicios implementados.

| Verificación | Resultado |
|---|---|
| Servicios AD DS y DNS | Correcto |
| Resolución DNS del dominio | Correcto |
| Consulta de registros SRV | Correcto |
| Resolución DNS externa | Correcto |
| Administración de usuarios y grupos | Correcto |
| Cliente unido al dominio | Correcto |
| Inicio de sesión con cuenta de dominio | Correcto |
| Aplicación de GPO | Correcto |
| Restricción del Panel de Control | Correcto |
| Acceso SMB para GG_Sistemas | Permitido |
| Acceso SMB para CORP\ana | Denegado |

Las pruebas permitieron comprobar la integración entre el servidor, el directorio activo, el servicio DNS y el equipo cliente.

---

## 7. Documentación técnica

La documentación se encuentra organizada en dos categorías: documentación general de la infraestructura y configuraciones técnicas específicas.

### 7.1 Documentación general

| Documento | Descripción |
|---|---|
| [01 - Arquitectura](documentacion/01-arquitectura.md) | Diseño y estructura de la infraestructura. |
| [02 - Instalación Windows Server](documentacion/02-instalacion-windows-server.md) | Instalación y configuración inicial del servidor. |
| [03 - Administración Active Directory](documentacion/03-administracion-active-directory.md) | Dominio, OU, usuarios, grupos y políticas de contraseñas. |
| [04 - Laboratorio integrador](documentacion/04-laboratorio-integrador.md) | Descripción integral de la implementación y sus verificaciones. |

### 7.2 Configuraciones técnicas

| Documento | Descripción |
|---|---|
| [01 - Comandos PowerShell](configuraciones/01-comandos-powershell.md) | Catálogo de comandos utilizados durante el laboratorio. |
| [02 - DNS](configuraciones/02-dns.md) | Configuración y administración del servicio DNS. |
| [03 - GPO](configuraciones/03-gpo.md) | Configuración de políticas de grupo. |
| [04 - Recursos compartidos](configuraciones/04-recursos-compartidos.md) | Configuración de SMB y permisos NTFS. |

---

## 8. Evidencias

Se almacenan capturas de pantalla que respaldan las configuraciones y pruebas realizadas durante el laboratorio.

| Directorio | Contenido |
|---|---|
| [01 - Instalación](evidencias/01-instalacion/) | Información del servidor y configuración inicial. |
| [02 - Active Directory](evidencias/02-active-directory/) | Dominio, unidades organizativas, usuarios y grupos. |
| [03 - DNS](evidencias/03-dns/) | Zonas, reenviadores y consultas DNS. |
| [04 - GPO](evidencias/04-gpo/) | Políticas creadas, vinculadas y aplicadas. |
| [05 - Recursos compartidos](evidencias/05-recursos-compartidos/) | Carpetas, permisos y pruebas de acceso SMB. |

---

## 9. Alcance y limitaciones

El laboratorio representa una infraestructura empresarial básica con fines educativos.

Entre sus limitaciones se encuentran:

- Un único controlador de dominio.
- Ausencia de redundancia de servicios.
- Configuración manual de direcciones IP.
- No se implementó DHCP.
- No se configuró una infraestructura de certificados.
- No se implementó monitoreo centralizado.
- No se realizaron pruebas de recuperación ante desastres.

Estas limitaciones permiten identificar oportunidades de mejora y futuras implementaciones.

---

## 10. Conclusión

Este laboratorio permitió implementar y administrar una infraestructura básica de servicios empresariales utilizando Windows Server 2025.

Se trabajó con tecnologías fundamentales para la administración de sistemas y redes, integrando servicios de directorio, resolución de nombres, políticas de seguridad y compartición de recursos.

La integración de un equipo cliente Windows 11 permitió validar el funcionamiento de los servicios desde una perspectiva práctica, realizando pruebas de autenticación, aplicación de políticas y control de acceso.

Los conocimientos adquiridos constituyen una base para continuar profundizando en administración de infraestructura IT, Linux, virtualización, cloud computing, automatización y ciberseguridad.

---

**Estado del módulo:** Implementación y documentación completadas.

**Proyecto:** Enterprise Infrastructure, Cloud & Security Lab.