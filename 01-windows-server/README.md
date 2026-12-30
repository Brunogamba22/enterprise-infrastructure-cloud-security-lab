# Windows Server — Enterprise Infrastructure Lab

## Descripción

Implementación de un entorno de infraestructura empresarial utilizando Windows Server 2025, Active Directory Domain Services, DNS, Group Policy Objects (GPO) y Windows 11 como equipo cliente.

El objetivo de este laboratorio es adquirir experiencia práctica en administración de servidores, gestión de identidades, seguridad, políticas centralizadas y administración de recursos de red.

## Objetivos

- Instalar y configurar Windows Server.
- Administrar el sistema mediante PowerShell.
- Implementar un dominio empresarial.
- Configurar Active Directory y DNS.
- Administrar usuarios, grupos y unidades organizativas.
- Implementar políticas de seguridad mediante GPO.
- Integrar equipos clientes al dominio.
- Configurar recursos compartidos y permisos NTFS.
- Realizar pruebas de conectividad, autenticación y autorización.

## Arquitectura del laboratorio

| Equipo | Sistema operativo | Función | Dirección IP |
|---|---|---|---|
| SRV-DC01 | Windows Server 2025 | Controlador de dominio y DNS | 192.168.56.10 |
| PC-CLIENTE01 | Windows 11 Pro | Equipo cliente del dominio | 192.168.56.20 |

**Dominio:** corp.test

**Entorno de virtualización:** Oracle VirtualBox.

**Red privada:** Host-Only 192.168.56.0/24.

## Tecnologías utilizadas

- Windows Server 2025 Standard Evaluation.
- Windows 11 Pro.
- Active Directory Domain Services (AD DS).
- DNS Server.
- Group Policy Management.
- PowerShell.
- Server Message Block (SMB).
- NTFS Permissions.
- Oracle VirtualBox.

## Prácticas realizadas

### 1. Configuración inicial
- Instalación del sistema operativo.
- Configuración de red.
- Administración mediante PowerShell y SSH.

### 2. Active Directory
- Instalación de AD DS.
- Creación del dominio corp.test.
- Configuración del controlador de dominio.
- Creación de unidades organizativas.
- Administración de usuarios y grupos de seguridad.

### 3. DNS
- Configuración de zonas DNS.
- Registros A y SRV.
- Configuración de reenviadores DNS.
- Validación de resolución de nombres.

### 4. Seguridad y GPO
- Administración de contraseñas.
- Configuración de bloqueo de cuentas.
- Creación y vinculación de GPO.
- Restricción del acceso al Panel de control.
- Verificación de políticas aplicadas.

### 5. Integración de equipos
- Instalación de Windows 11 Pro.
- Configuración de conectividad entre máquinas.
- Unión del equipo cliente al dominio.
- Autenticación con usuarios de Active Directory.

### 6. Recursos compartidos
- Creación de carpetas compartidas.
- Configuración de permisos NTFS.
- Administración de permisos SMB.
- Pruebas de acceso autorizado y denegado según grupos de seguridad.

## Validaciones realizadas

- Resolución DNS del dominio.
- Localización del controlador de dominio mediante registros SRV.
- Comunicación entre servidor y cliente.
- Inicio de sesión con usuarios del dominio.
- Aplicación efectiva de políticas GPO.
- Acceso a recursos compartidos según permisos asignados.

## Documentación y evidencias

La documentación técnica, los comandos utilizados y las capturas de las pruebas se encuentran organizados en las carpetas `configuraciones`, `documentacion` y `evidencias`.

## Estado

Laboratorio práctico de Windows Server y Active Directory implementado. Documentación técnica y evidencias en proceso de organización.