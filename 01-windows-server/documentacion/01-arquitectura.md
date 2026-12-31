# Arquitectura de infraestructura — Windows Server

## 1. Descripción general

Se implementó un laboratorio de infraestructura empresarial virtualizado utilizando Oracle VirtualBox.

El entorno está compuesto por un servidor Windows Server 2025 y una estación de trabajo Windows 11 Pro, integrados dentro de un dominio de Active Directory.

El objetivo de la arquitectura es simular una infraestructura corporativa básica que permita administrar centralizadamente usuarios, equipos, políticas de seguridad, servicios DNS y recursos compartidos.

## 2. Infraestructura implementada

| Equipo | Sistema operativo | Función |
|---|---|---|
| SRV-DC01 | Windows Server 2025 Standard Evaluation | Controlador de dominio y servidor DNS |
| PC-CLIENTE01 | Windows 11 Pro | Estación de trabajo cliente |

### Características del servidor

- Nombre: SRV-DC01
- Dominio: corp.test
- Rol: Domain Controller
- Servicios: Active Directory Domain Services y DNS Server.
- Dirección Host-Only: 192.168.56.10
- Dirección NAT: 10.0.2.10

### Características del cliente

- Nombre: PC-CLIENTE01
- Sistema operativo: Windows 11 Pro
- Dominio: corp.test
- Dirección Host-Only: 192.168.56.20
- Función: estación de trabajo integrada al dominio.

## 3. Arquitectura de red

Se utilizaron dos adaptadores de red virtuales en cada máquina:

**Adaptador NAT:**
Proporciona conectividad hacia redes externas e Internet.

**Adaptador Host-Only:**
Permite la comunicación privada entre el equipo físico y las máquinas virtuales.

### Direccionamiento IP

| Equipo | Dirección IP | Máscara | Función |
|---|---|---|---|
| PC física | 192.168.56.1 | 255.255.255.0 | Host de VirtualBox |
| SRV-DC01 | 192.168.56.10 | 255.255.255.0 | Servidor y DNS |
| PC-CLIENTE01 | 192.168.56.20 | 255.255.255.0 | Cliente del dominio |

La interfaz Host-Only del servidor utiliza el servicio DNS local mediante loopback. La interfaz Host-Only del cliente utiliza como DNS preferido la dirección 192.168.56.10.

No se configuró una puerta de enlace en las interfaces Host-Only.

## 4. Dominio y Active Directory

Se creó un nuevo bosque de Active Directory con el dominio:

`corp.test`

El controlador de dominio principal es:

`SRV-DC01.corp.test`

Active Directory permite administrar centralizadamente las identidades, grupos, equipos y políticas de la organización.

### Estructura organizativa

```text
corp.test
└── Empresa
    ├── Usuarios
    │   ├── Sistemas
    │   ├── Administracion
    │   └── RRHH
    ├── Equipos
    └── Grupos
```

### Usuarios creados

| Usuario | Departamento |
|---|---|
| Bruno Gamba | Sistemas |
| Jonathan Garcia | Sistemas |
| Ana Lopez | Administración |
| Laura Martinez | RRHH |

### Grupos de seguridad

| Grupo | Integrantes |
|---|---|
| GG_Sistemas | Bruno y Jonathan |
| GG_Administracion | Ana |
| GG_RRHH | Laura |

Los grupos permiten administrar permisos de manera centralizada sin tener que configurar individualmente cada usuario.

## 5. Servicios implementados

### Active Directory Domain Services (AD DS)

Servicio encargado de administrar el dominio, las cuentas de usuario, los equipos y los grupos de seguridad.

### DNS Server

Servicio encargado de resolver nombres y permitir que los clientes localicen los servicios del dominio.

Se configuraron zonas DNS integradas con Active Directory y reenviadores externos.

### Group Policy Objects (GPO)

Se creó la política:

`GPO_Restringir_Panel_Control`

La política se vinculó a la OU:

`OU=Usuarios,OU=Empresa,DC=corp,DC=test`

Su objetivo es restringir el acceso al Panel de control para los usuarios alcanzados por esa política.

También se configuró la política predeterminada de contraseñas y bloqueo de cuentas del dominio.

## 6. Integración del equipo cliente

Se incorporó Windows 11 Pro al dominio `corp.test`.

La autenticación se comprobó mediante el usuario:

`CORP\bruno`

Se verificó la aplicación de políticas mediante:

`gpresult /r`

También se comprobó el funcionamiento de la restricción del Panel de control.

## 7. Recursos compartidos y permisos

Se creó el directorio:

`C:\Empresa\Sistemas`

Se publicó como recurso compartido SMB con el nombre:

`Sistemas`

Ruta de acceso:

`\\SRV-DC01\Sistemas`

Los permisos se administraron mediante el grupo de seguridad `GG_Sistemas`.

Se realizaron pruebas de acceso:

- Bruno: acceso permitido.
- Ana: acceso denegado.

Estas pruebas permitieron comprobar la aplicación de permisos NTFS y permisos del recurso compartido.

## 8. Resultado

Se implementó una infraestructura empresarial básica con administración centralizada de identidades, resolución DNS, políticas de seguridad, integración de equipos y administración de recursos compartidos.

El laboratorio permitió practicar tareas habituales de administración de sistemas Windows en un entorno virtualizado.