# Administración de Active Directory

## 1. Introducción

Active Directory Domain Services (AD DS) es un servicio de directorio de Microsoft que permite administrar centralizadamente usuarios, equipos, grupos y recursos dentro de una organización.

En este laboratorio se implementó un dominio empresarial utilizando Windows Server 2025 Standard Evaluation.

El objetivo fue construir una infraestructura que permita administrar identidades, organizar departamentos, centralizar políticas de seguridad e integrar estaciones de trabajo.

## 2. Infraestructura implementada

| Parámetro | Configuración |
|---|---|
| Servidor | SRV-DC01 |
| Sistema operativo | Windows Server 2025 |
| Dominio | corp.test |
| Nombre NetBIOS | CORP |
| Rol | Controlador de dominio |
| Dirección IP Host-Only | 192.168.56.10 |

## 3. Instalación de Active Directory Domain Services

Primero se instaló el rol AD DS junto con las herramientas de administración.

Comando utilizado:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Este comando instala el servicio necesario para convertir Windows Server en un controlador de dominio.

## 4. Creación del dominio

Se creó un bosque nuevo de Active Directory utilizando el dominio `corp.test`.

Comando utilizado:

```powershell
Install-ADDSForest -DomainName "corp.test" -DomainNetbiosName "CORP" -InstallDNS
```

Durante este procedimiento:

- Se creó un nuevo bosque.
- Se estableció el dominio raíz `corp.test`.
- Se configuró el nombre NetBIOS `CORP`.
- Se instaló el servicio DNS.
- El servidor fue promovido a controlador de dominio.

Después de la promoción, el servidor se reinició.

## 5. Verificación del dominio

Se utilizaron los siguientes comandos para comprobar la configuración.

### Consultar información del dominio

```powershell
Get-ADDomain
```

### Consultar información del bosque

```powershell
Get-ADForest
```

### Consultar servicios

```powershell
Get-Service NTDS, DNS
```

Los servicios NTDS y DNS se encontraron en estado Running.

## 6. Creación de unidades organizativas

Las unidades organizativas (OU) permiten organizar objetos dentro de Active Directory y establecer ámbitos de administración y aplicación de políticas GPO.

Se creó una estructura que representa tres departamentos de una empresa.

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

Las OU se crearon mediante PowerShell utilizando `New-ADOrganizationalUnit`.

Se habilitó la protección contra eliminación accidental mediante el parámetro:

`-ProtectedFromAccidentalDeletion $true`

## 7. Creación de usuarios

Se crearon cuatro cuentas de usuario ficticias para representar empleados de la organización.

| Usuario | Nombre completo | Departamento |
|---|---|---|
| bruno | Bruno Gamba | Sistemas |
| jonathan | Jonathan Garcia | Sistemas |
| ana | Ana Lopez | Administración |
| laura | Laura Martinez | RRHH |

Los usuarios fueron ubicados dentro de las OU correspondientes.

Para su creación se utilizó el comando `New-ADUser`.

Se configuraron contraseñas iniciales y se estableció la obligación de cambiarlas durante el primer inicio de sesión.

## 8. Creación de grupos de seguridad

Se crearon tres grupos de seguridad globales:

| Grupo | Departamento |
|---|---|
| GG_Sistemas | Sistemas |
| GG_Administracion | Administración |
| GG_RRHH | RRHH |

Se utilizó `New-ADGroup` para crear los grupos.

Posteriormente se incorporaron los usuarios correspondientes mediante `Add-ADGroupMember`.

La administración mediante grupos permite asignar permisos de forma centralizada y facilita el mantenimiento de la infraestructura.

## 9. Administración de cuentas de usuario

Se practicaron operaciones habituales de administración de identidades:

| Operación | Comando |
|---|---|
| Consultar usuario | Get-ADUser |
| Crear usuario | New-ADUser |
| Deshabilitar cuenta | Disable-ADAccount |
| Habilitar cuenta | Enable-ADAccount |
| Restablecer contraseña | Set-ADAccountPassword |
| Desbloquear cuenta | Unlock-ADAccount |
| Agregar usuario a grupo | Add-ADGroupMember |

Estas operaciones permiten administrar el ciclo de vida de las cuentas de los empleados.

## 10. Integración de equipos al dominio

Se incorporó una estación de trabajo Windows 11 Pro al dominio `corp.test`.

Equipo cliente:

`PC-CLIENTE01`

Dirección IP Host-Only:

`192.168.56.20`

La integración se realizó mediante el comando:

```powershell
Add-Computer -DomainName "corp.test" -Credential (Get-Credential) -Restart
```

Se verificó la pertenencia al dominio mediante:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

El resultado confirmó que el equipo pertenecía al dominio.

## 11. Validación de autenticación

Se inició sesión en Windows 11 utilizando una cuenta administrada por Active Directory.

Usuario:

`CORP\bruno`

La autenticación se comprobó mediante:

```powershell
whoami
```

Resultado esperado:

`corp\bruno`

Esto permitió verificar que la estación de trabajo podía autenticar usuarios del dominio.

## 12. Resultado

Se implementó una estructura básica de Active Directory que permite administrar centralizadamente usuarios, grupos y equipos.

También se integró una estación de trabajo Windows 11 al dominio y se verificó la autenticación utilizando una cuenta empresarial.

El entorno quedó preparado para la administración de políticas GPO y recursos compartidos.