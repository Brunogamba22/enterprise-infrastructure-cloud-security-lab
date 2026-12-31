# Catálogo de comandos PowerShell

## 1. Introducción

Durante la implementación del laboratorio de infraestructura se utilizó PowerShell como herramienta principal para administrar Windows Server, Active Directory, DNS, políticas de grupo y recursos compartidos.

Este documento reúne los principales comandos utilizados, organizados por funcionalidad.

El objetivo no es memorizar todos los comandos, sino comprender qué tarea realiza cada uno y saber cuál utilizar según el problema que necesitemos resolver.

---

## 2. Información del sistema

Estos comandos permiten consultar información general del servidor.

| Comando | Función |
|---|---|
| `hostname` | Muestra el nombre del equipo. |
| `Get-ComputerInfo` | Obtiene información del sistema operativo y hardware. |
| `Get-Service` | Consulta los servicios instalados y sus estados. |
| `Get-Service NTDS` | Consulta el servicio de Active Directory. |
| `Get-Service DNS` | Consulta el servicio DNS. |
| `Get-Service sshd` | Consulta el servicio SSH. |

Ejemplo:

```powershell
Get-Service NTDS, DNS, sshd
```

Este comando permite comprobar si los servicios principales del laboratorio se encuentran funcionando.

---

## 3. Administración de red

Permiten consultar la configuración de red y diagnosticar problemas de conectividad.

| Comando | Función |
|---|---|
| `Get-NetAdapter` | Muestra los adaptadores de red. |
| `Get-NetIPConfiguration` | Consulta la configuración IP. |
| `Get-NetIPAddress` | Muestra las direcciones IP configuradas. |
| `Get-DnsClientServerAddress` | Consulta los servidores DNS configurados. |
| `Test-NetConnection` | Comprueba conectividad con un destino y puerto. |
| `ping` | Comprueba conectividad mediante ICMP. |
| `nslookup` | Realiza consultas DNS. |

Ejemplos:

```powershell
Get-NetIPConfiguration
```

```powershell
Get-DnsClientServerAddress
```

```powershell
Test-NetConnection 192.168.56.10
```

```powershell
Test-NetConnection 192.168.56.10 -Port 445
```

El último ejemplo permite comprobar la conectividad con el puerto utilizado por SMB.

---

## 4. Instalación de Active Directory

Estos comandos se utilizaron durante la instalación inicial del rol AD DS y la promoción del servidor a controlador de dominio.

**Instalación del rol:**

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Instala los servicios de dominio de Active Directory y sus herramientas administrativas.

**Promoción del servidor:**

```powershell
Install-ADDSForest -DomainName "corp.test" -DomainNetbiosName "CORP" -InstallDNS
```

Crea un nuevo bosque de Active Directory, configura el dominio `corp.test` e instala DNS.

Estos comandos corresponden a la instalación inicial. No deben ejecutarse nuevamente sobre el servidor ya configurado.

---

## 5. Administración de Active Directory

### 5.1 Consultar información del dominio

| Comando | Función |
|---|---|
| `Get-ADDomain` | Consulta información del dominio. |
| `Get-ADForest` | Consulta información del bosque. |
| `Get-ADOrganizationalUnit` | Lista unidades organizativas. |
| `Get-ADUser` | Consulta cuentas de usuario. |
| `Get-ADGroup` | Consulta grupos de seguridad. |
| `Get-ADGroupMember` | Consulta integrantes de un grupo. |

Ejemplos:

```powershell
Get-ADDomain
```

```powershell
Get-ADForest
```

```powershell
Get-ADOrganizationalUnit -Filter *
```

### 5.2 Crear objetos

| Comando | Función |
|---|---|
| `New-ADOrganizationalUnit` | Crea una unidad organizativa. |
| `New-ADUser` | Crea una cuenta de usuario. |
| `New-ADGroup` | Crea un grupo de Active Directory. |

### 5.3 Administrar usuarios y grupos

| Comando | Función |
|---|---|
| `Add-ADGroupMember` | Agrega usuarios a un grupo. |
| `Disable-ADAccount` | Deshabilita una cuenta. |
| `Enable-ADAccount` | Habilita una cuenta. |
| `Set-ADAccountPassword` | Modifica la contraseña de una cuenta. |
| `Unlock-ADAccount` | Desbloquea una cuenta. |
| `Set-ADUser` | Modifica propiedades de un usuario. |

Ejemplos:

```powershell
Get-ADUser -Filter *
```

```powershell
Get-ADGroupMember -Identity "GG_Sistemas"
```

```powershell
Disable-ADAccount -Identity "bruno"
```

```powershell
Enable-ADAccount -Identity "bruno"
```

**Importante:** los comandos que modifican cuentas deben ejecutarse con los permisos administrativos correspondientes.

---

## 6. Administración de DNS

Permiten consultar y modificar la configuración del servidor DNS.

| Comando | Función |
|---|---|
| `Get-DnsServerZone` | Lista las zonas DNS. |
| `Get-DnsServerForwarder` | Consulta los reenviadores DNS. |
| `Set-DnsServerForwarder` | Configura los reenviadores DNS. |
| `Resolve-DnsName` | Resuelve nombres DNS y permite consultar registros. |

Ejemplos:

```powershell
Get-DnsServerZone
```

```powershell
Get-DnsServerForwarder
```

```powershell
Resolve-DnsName google.com
```

Consulta de registros SRV de Active Directory:

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.test -Type SRV
```

Este último comando permite comprobar la publicación de registros de localización de controladores de dominio.

---

## 7. Administración de políticas de grupo (GPO)

Las GPO permiten centralizar la configuración y las restricciones aplicadas a usuarios y equipos del dominio.

| Comando | Función |
|---|---|
| `Import-Module GroupPolicy` | Carga el módulo de administración de GPO. |
| `New-GPO` | Crea una nueva política de grupo. |
| `Set-GPRegistryValue` | Configura valores del Registro mediante una GPO. |
| `New-GPLink` | Vincula una GPO a un dominio u OU. |
| `Get-GPO` | Consulta una GPO. |
| `Get-GPInheritance` | Consulta la herencia de políticas. |
| `gpupdate /force` | Fuerza la actualización de políticas. |
| `gpresult /r` | Muestra un resumen de las políticas aplicadas. |

Ejemplos:

```powershell
Get-GPO -All
```

```powershell
gpupdate /force
```

```powershell
gpresult /r
```

En el laboratorio se utilizó una GPO llamada `GPO_Restringir_Panel_Control`, vinculada a la OU de usuarios.

---

## 8. Recursos compartidos y permisos

Estos comandos permiten administrar carpetas, permisos NTFS y recursos compartidos mediante SMB.

| Comando | Función |
|---|---|
| `New-Item` | Crea archivos o directorios. |
| `icacls` | Consulta y modifica permisos NTFS. |
| `New-SmbShare` | Publica una carpeta como recurso compartido SMB. |
| `Get-SmbShare` | Consulta los recursos compartidos. |
| `Get-SmbShareAccess` | Consulta los permisos del recurso SMB. |

Ejemplos:

Consultar permisos NTFS:

```powershell
icacls "C:\Empresa\Sistemas"
```

Consultar recursos compartidos:

```powershell
Get-SmbShare
```

Consultar permisos SMB:

```powershell
Get-SmbShareAccess -Name "Sistemas"
```

En el laboratorio se configuró el recurso compartido `Sistemas`, otorgando acceso al grupo `GG_Sistemas`.

---

## 9. Administración del cliente Windows

Estos comandos permiten consultar la pertenencia al dominio y la identidad del usuario conectado.

| Comando | Función |
|---|---|
| `Add-Computer` | Une un equipo a un dominio o grupo de trabajo. |
| `Get-CimInstance Win32_ComputerSystem` | Consulta información del equipo y su dominio. |
| `whoami` | Muestra la identidad del usuario actual. |

Ejemplos:

```powershell
Get-CimInstance Win32_ComputerSystem
```

```powershell
whoami
```

En el laboratorio se verificó que el cliente Windows 11 estuviera unido al dominio `corp.test` y que el usuario pudiera iniciar sesión con una cuenta de dominio.

---

## 10. Convenciones de los comandos PowerShell

PowerShell utiliza una estructura habitual llamada verbo-sustantivo.

Algunos verbos frecuentes:

| Verbo | Significado |
|---|---|
| `Get` | Consultar información. |
| `New` | Crear un objeto. |
| `Set` | Configurar o modificar. |
| `Add` | Agregar un elemento. |
| `Remove` | Eliminar un elemento. |
| `Enable` | Habilitar. |
| `Disable` | Deshabilitar. |
| `Test` | Comprobar o probar. |

Comprender esta estructura facilita encontrar comandos incluso cuando no recordamos su nombre exacto.

---

## 11. Consideraciones finales

Los comandos documentados representan las operaciones principales realizadas durante el laboratorio de Windows Server.

Antes de ejecutar comandos que modifiquen la configuración del servidor, es importante:

1. Identificar el equipo donde se ejecutará el comando.
2. Comprobar que se cuenta con los permisos necesarios.
3. Comprender qué configuración se va a modificar.
4. Verificar el resultado después de ejecutar la operación.
5. Documentar los cambios realizados.

La administración de infraestructura no consiste solamente en ejecutar comandos, sino en comprender el funcionamiento de los servicios y poder diagnosticar problemas.