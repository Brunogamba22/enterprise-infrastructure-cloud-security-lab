# Administración de recursos compartidos y permisos

## 1. Introducción

En una infraestructura empresarial es habitual que diferentes departamentos necesiten acceder a archivos y carpetas almacenados centralmente en un servidor.

Windows Server permite compartir directorios mediante el protocolo SMB (Server Message Block) y controlar el acceso mediante permisos NTFS y permisos del recurso compartido.

En este laboratorio se implementó un recurso compartido destinado al departamento de Sistemas.

## 2. Escenario implementado

Se simuló una organización con tres departamentos:

- Sistemas.
- Administración.
- Recursos Humanos.

El objetivo fue permitir que los usuarios del departamento de Sistemas pudieran acceder a una carpeta compartida y modificar su contenido, mientras que los usuarios de otros departamentos no tuvieran acceso.

## 3. Creación de la carpeta

Se creó el siguiente directorio en Windows Server:

`C:\Empresa\Sistemas`

Comando utilizado:

```powershell
New-Item -Path "C:\Empresa\Sistemas" -ItemType Directory -Force
```

Esta carpeta almacena los archivos correspondientes al departamento de Sistemas.

## 4. Configuración de permisos NTFS

Los permisos NTFS permiten controlar las operaciones que los usuarios y grupos pueden realizar sobre archivos y directorios.

Se configuraron permisos para los siguientes grupos y cuentas:

| Grupo o cuenta | Permiso |
|---|---|
| SYSTEM | Control total |
| Administrators | Control total |
| GG_Sistemas | Modificar |

Se utilizó el comando:

```powershell
icacls "C:\Empresa\Sistemas" /inheritance:r
```

Este comando deshabilita la herencia de permisos NTFS en la carpeta.

Posteriormente se asignaron los permisos:

```powershell
icacls "C:\Empresa\Sistemas" /grant:r "SYSTEM:(OI)(CI)(F)" "BUILTIN\Administrators:(OI)(CI)(F)" "CORP\GG_Sistemas:(OI)(CI)(M)"
```

### Significado de los parámetros

- F: Full Control.
- M: Modify.
- OI: Object Inherit.
- CI: Container Inherit.

Los parámetros OI y CI permiten que los permisos se hereden en archivos y subdirectorios.

## 5. Creación del recurso compartido SMB

Se compartió la carpeta utilizando el protocolo SMB.

Nombre del recurso:

`Sistemas`

Ruta local:

`C:\Empresa\Sistemas`

Comando utilizado:

```powershell
New-SmbShare `
-Name "Sistemas" `
-Path "C:\Empresa\Sistemas" `
-ChangeAccess "CORP\GG_Sistemas" `
-FullAccess "CORP\Domain Admins"
```

La ruta de acceso desde otros equipos de la red es:

`\\SRV-DC01\Sistemas`

También se puede acceder mediante la dirección IP:

`\\192.168.56.10\Sistemas`

## 6. Diferencia entre permisos NTFS y SMB

Los permisos NTFS controlan el acceso a archivos y carpetas almacenados en un volumen con sistema de archivos NTFS.

Los permisos SMB controlan el acceso cuando el directorio se utiliza a través de la red mediante un recurso compartido.

Cuando se accede a una carpeta por red, ambos conjuntos de permisos intervienen. El acceso efectivo queda limitado por la combinación de permisos aplicables.

## 7. Verificación de permisos

Se utilizaron los siguientes comandos:

### Consultar recursos compartidos

```powershell
Get-SmbShare -Name "Sistemas"
```

### Consultar permisos SMB

```powershell
Get-SmbShareAccess -Name "Sistemas"
```

### Consultar permisos NTFS

```powershell
icacls "C:\Empresa\Sistemas"
```

## 8. Pruebas de acceso

Se realizaron pruebas desde Windows 11 Pro, integrado al dominio `corp.test`.

### Acceso autorizado

Se inició sesión con:

`CORP\bruno`

El usuario pertenece al grupo `GG_Sistemas`.

Se accedió al recurso:

`\\192.168.56.10\Sistemas`

Se comprobó que podía crear un archivo dentro de la carpeta compartida.

### Acceso denegado

Posteriormente se inició sesión con:

`CORP\ana`

El usuario pertenece al grupo `GG_Administracion` y no pertenece a `GG_Sistemas`.

Al intentar acceder al mismo recurso, Windows mostró un mensaje indicando que el usuario no tenía permisos suficientes.

## 9. Resultado

Se implementó un recurso compartido SMB en Windows Server y se configuraron permisos NTFS y SMB mediante grupos de seguridad de Active Directory.

Las pruebas permitieron comprobar que los usuarios del departamento de Sistemas podían acceder y modificar los archivos, mientras que los usuarios de Administración no podían acceder al recurso.

Esto demuestra cómo integrar Active Directory, grupos de seguridad, SMB y permisos NTFS para administrar el acceso a información empresarial.