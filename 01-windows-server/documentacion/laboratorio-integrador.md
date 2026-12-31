# Laboratorio integrador de infraestructura Windows Server

## 1. Introducción

Este laboratorio tiene como objetivo implementar una infraestructura empresarial básica utilizando Windows Server 2025 y Windows 11 Pro mediante máquinas virtuales administradas con VirtualBox.

Durante el desarrollo se configuraron servicios fundamentales para la administración centralizada de una organización, incluyendo Active Directory Domain Services, DNS, políticas de grupo y recursos compartidos mediante SMB.

También se integró un equipo cliente Windows 11 al dominio para comprobar el funcionamiento de los servicios desde la perspectiva de un usuario de la organización.

El laboratorio representa una infraestructura empresarial simplificada, diseñada con fines educativos y de práctica profesional.

---

## 2. Objetivos

Los objetivos principales fueron:

- Instalar y configurar Windows Server 2025.
- Implementar un dominio mediante Active Directory.
- Organizar usuarios, grupos y equipos utilizando unidades organizativas.
- Configurar el servicio DNS.
- Implementar políticas de grupo para administrar restricciones.
- Configurar recursos compartidos mediante SMB.
- Administrar permisos NTFS y permisos de acceso SMB.
- Integrar un cliente Windows 11 al dominio.
- Comprobar el funcionamiento de los servicios implementados.

---

## 3. Arquitectura de infraestructura

La infraestructura está compuesta por dos máquinas virtuales y el equipo físico que actúa como host.

### 3.1 Componentes

| Componente | Nombre | Dirección IP | Función |
|---|---|---|---|
| Equipo físico | DESKTOP-E7B9E3V | 192.168.56.1 | Host de VirtualBox |
| Windows Server 2025 | SRV-DC01 | 192.168.56.10 | Controlador de dominio y DNS |
| Windows 11 Pro | PC-CLIENTE01 | 192.168.56.20 | Equipo cliente del dominio |

La red Host-Only utilizada es:

- Red: 192.168.56.0/24
- Máscara: 255.255.255.0
- Servidor DNS: 192.168.56.10

Las máquinas virtuales también cuentan con conectividad mediante NAT para acceder a Internet.

### 3.2 Representación lógica

```text
                    INTERNET
                       |
                 VirtualBox NAT
                       |
              +------------------+
              |   VirtualBox     |
              |                  |
              |  Host-Only       |
              | 192.168.56.0/24  |
              +------------------+
                  /          \
                 /            \
       +----------------+  +----------------+
       |   SRV-DC01     |  | PC-CLIENTE01   |
       | Windows Server |  | Windows 11 Pro |
       |                |  |                |
       | 192.168.56.10  |  | 192.168.56.20  |
       |                |  |                |
       | AD DS          |  | Cliente        |
       | DNS            |  | del dominio    |
       | SMB            |  |                |
       +----------------+  +----------------+
                 |
              Dominio
              corp.test
```

### 3.3 Justificación de la arquitectura

Se utilizó una red Host-Only para establecer comunicación entre el servidor y el cliente dentro de un entorno controlado.

El adaptador NAT permite que las máquinas virtuales tengan acceso a Internet sin depender de la red Host-Only.

El servidor utiliza una dirección IP estática para garantizar que los clientes puedan localizar de manera consistente los servicios de Active Directory y DNS.

---

## 4. Configuración del servidor

El servidor principal fue instalado utilizando Windows Server 2025 Standard Evaluation.

Identificación:

- Nombre: SRV-DC01
- Sistema operativo: Windows Server 2025 Standard Evaluation
- Dominio: corp.test
- Nombre NetBIOS: CORP
- Dirección Host-Only: 192.168.56.10

Se instalaron los roles necesarios para proporcionar servicios de infraestructura a los equipos de la organización.

### Servicios principales

| Servicio | Función |
|---|---|
| Active Directory Domain Services | Administración centralizada de identidades y recursos del dominio. |
| DNS Server | Resolución de nombres y localización de servicios del dominio. |
| SMB | Compartición de carpetas y archivos en la red. |
| OpenSSH Server | Administración remota mediante SSH. |

---

## 5. Implementación de Active Directory

Se instaló el rol Active Directory Domain Services y posteriormente se promovió el servidor para crear un nuevo bosque y dominio.

Dominio implementado:

`corp.test`

Active Directory permite centralizar la administración de usuarios, grupos, equipos y políticas de seguridad.

### 5.1 Estructura organizativa

Se creó la siguiente estructura de unidades organizativas:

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

Esta estructura permite organizar los objetos del directorio según las áreas de la organización.

### 5.2 Usuarios creados

| Usuario | Nombre | Departamento |
|---|---|---|
| bruno | Bruno Gamba | Sistemas |
| jonathan | Jonathan Garcia | Sistemas |
| ana | Ana Lopez | Administración |
| laura | Laura Martinez | RRHH |

### 5.3 Grupos de seguridad

Se crearon grupos globales de seguridad para administrar los permisos de los usuarios según su departamento.

| Grupo | Integrantes |
|---|---|
| GG_Sistemas | bruno, jonathan |
| GG_Administracion | ana |
| GG_RRHH | laura |

La utilización de grupos permite asignar permisos de forma centralizada, evitando configurar individualmente cada usuario.

### 5.4 Política de contraseñas

Se configuró la política predeterminada de contraseñas del dominio con los siguientes parámetros:

| Parámetro | Configuración |
|---|---|
| Longitud mínima | 12 caracteres |
| Complejidad | Habilitada |
| Historial de contraseñas | 5 |
| Vigencia máxima | 90 días |
| Vigencia mínima | 1 día |
| Umbral de bloqueo | 5 intentos |
| Duración del bloqueo | 15 minutos |
| Ventana de observación | 15 minutos |
| Cifrado reversible | Deshabilitado |

Esta configuración establece requisitos de seguridad para las cuentas del dominio.

---

## 6. Implementación de DNS

Se instaló y configuró el servicio DNS en el controlador de dominio.

El DNS permite traducir nombres de dominio a direcciones IP y localizar servicios necesarios para el funcionamiento de Active Directory.

### Zonas configuradas

- corp.test
- _msdcs.corp.test

Ambas zonas se configuraron como zonas principales integradas en Active Directory.

### Reenviadores DNS

Se configuraron los siguientes reenviadores:

- 1.1.1.1
- 8.8.8.8

Estos servidores permiten resolver consultas correspondientes a dominios externos que no pertenecen a las zonas administradas localmente.

### Verificaciones realizadas

Se comprobó la resolución de nombres externos mediante consultas DNS.

También se verificaron registros SRV utilizados por Active Directory:

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.test -Type SRV
```

La consulta permitió comprobar la publicación del servicio LDAP y la localización del controlador de dominio.

---

## 7. Implementación de políticas de grupo (GPO)

Se creó una política de grupo denominada:

`GPO_Restringir_Panel_Control`

Su objetivo es restringir el acceso al Panel de Control de los usuarios alcanzados por la política.

### Configuración

Se utilizó la siguiente ubicación del Registro:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
```

Valor configurado:

```text
NoControlPanel = 1
```

La política fue vinculada a:

```text
OU=Usuarios,OU=Empresa,DC=corp,DC=test
```

### Verificación

Desde el equipo Windows 11 se ejecutó:

```powershell
gpupdate /force
```

Posteriormente:

```powershell
gpresult /r
```

Se comprobó que la GPO aparecía entre las políticas aplicadas al usuario.

Finalmente, se intentó acceder al Panel de Control y se verificó que Windows mostraba la restricción configurada.

---

## 8. Integración del cliente Windows 11

Se configuró una segunda máquina virtual con Windows 11 Pro para actuar como cliente del dominio.

Identificación:

- Nombre: PC-CLIENTE01
- Dirección IP: 192.168.56.20
- Servidor DNS: 192.168.56.10
- Dominio: corp.test

El equipo fue unido correctamente al dominio.

Posteriormente se inició sesión utilizando una cuenta de Active Directory:

```text
CORP\bruno
```

Se comprobó la identidad mediante:

```powershell
whoami
```

Resultado esperado:

```text
corp\bruno
```

Esta prueba confirmó que el cliente podía autenticarse utilizando una cuenta centralizada del dominio.

---

## 9. Implementación de recursos compartidos SMB

Se creó una carpeta en el servidor:

```text
C:\Empresa\Sistemas
```

Posteriormente se publicó como recurso compartido SMB con el nombre:

```text
Sistemas
```

Ruta de acceso desde los clientes:

```text
\\SRV-DC01\Sistemas
```

También se comprobó el acceso mediante la dirección IP:

```text
\\192.168.56.10\Sistemas
```

### 9.1 Permisos NTFS

Se configuraron permisos sobre la carpeta para permitir el acceso al grupo:

`CORP\GG_Sistemas`

El grupo recibió permisos de modificación.

También se conservaron permisos administrativos para SYSTEM y Administrators.

### 9.2 Permisos SMB

Se configuró el recurso compartido para otorgar:

- Acceso de modificación a GG_Sistemas.
- Acceso completo a Domain Admins.

### 9.3 Pruebas de acceso

Se realizaron pruebas desde Windows 11 utilizando diferentes cuentas.

| Usuario | Resultado |
|---|---|
| CORP\bruno | Acceso permitido |
| CORP\ana | Acceso denegado |

El resultado permitió comprobar la aplicación de los permisos configurados.

Es importante recordar que los permisos efectivos dependen tanto de los permisos SMB como de los permisos NTFS. En el acceso remoto se deben considerar ambas capas.

---

## 10. Pruebas de funcionamiento

Durante el laboratorio se realizaron las siguientes verificaciones:

| Prueba | Resultado |
|---|---|
| Servicios AD DS y DNS activos | Correcto |
| Resolución DNS del dominio | Correcto |
| Consulta de registros SRV | Correcto |
| Resolución DNS externa | Correcto |
| Creación y organización de usuarios | Correcto |
| Organización de grupos de seguridad | Correcto |
| Cliente unido al dominio | Correcto |
| Inicio de sesión con usuario de dominio | Correcto |
| Aplicación de GPO | Correcto |
| Restricción del Panel de Control | Correcto |
| Acceso SMB para GG_Sistemas | Correcto |
| Acceso SMB para usuario de Administración | Denegado |

---

## 11. Consideraciones de seguridad

Durante la implementación se aplicaron diferentes mecanismos de control:

- Administración centralizada de identidades.
- Organización de usuarios mediante unidades organizativas.
- Uso de grupos de seguridad para asignar permisos.
- Política de contraseñas del dominio.
- Restricciones mediante políticas de grupo.
- Separación de permisos NTFS y SMB.
- Restricción del acceso a recursos compartidos según grupos.

Estas configuraciones representan una base de administración de infraestructura empresarial.

El laboratorio es educativo y no debe considerarse una configuración de producción sin controles adicionales, como copias de seguridad, auditoría, alta disponibilidad, monitoreo y endurecimiento de los servicios.

---

## 12. Limitaciones del laboratorio

El entorno implementado tiene algunas limitaciones:

- Se utiliza un único controlador de dominio.
- No se implementó redundancia de Active Directory ni DNS.
- Las direcciones IP fueron configuradas manualmente.
- No se implementó un servidor DHCP.
- No se configuró una infraestructura de certificados.
- No se implementó monitoreo centralizado.
- No se realizaron pruebas de recuperación ante desastres.

Estas limitaciones forman parte del alcance educativo del laboratorio y permiten identificar posibles mejoras para futuras implementaciones.

---

## 13. Conclusión

La implementación permitió construir una infraestructura básica de dominio empresarial utilizando Windows Server 2025.

Se configuraron servicios fundamentales para centralizar la administración de identidades, resolver nombres, aplicar políticas de seguridad y compartir recursos dentro de una red.

La integración de Windows 11 permitió comprobar el funcionamiento de los servicios desde un equipo cliente, validando tanto la autenticación de usuarios como la aplicación de políticas y permisos.

Este laboratorio constituye una base práctica para continuar profundizando en administración de sistemas, virtualización, infraestructura IT, servicios de red y tecnologías cloud.