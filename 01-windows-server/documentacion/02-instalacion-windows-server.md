# Instalación y configuración inicial de Windows Server

## 1. Objetivo

Implementar un servidor Windows Server 2025 virtualizado mediante Oracle VirtualBox, preparando el entorno para la posterior instalación de Active Directory Domain Services (AD DS), DNS y otros servicios de infraestructura.

## 2. Entorno de virtualización

Se utilizó Oracle VirtualBox para crear una máquina virtual destinada a funcionar como servidor principal del laboratorio.

### Características de la máquina virtual

| Parámetro | Configuración |
|---|---|
| Nombre | SRV-DC01 |
| Sistema operativo | Windows Server 2025 Standard Evaluation |
| Plataforma | Oracle VirtualBox |
| Memoria RAM | Según configuración de la VM |
| Arquitectura | x64 |
| Función prevista | Controlador de dominio |

## 3. Instalación del sistema operativo

Se realizó la instalación de Windows Server 2025 Standard Evaluation utilizando una imagen ISO.

Durante la instalación se configuró el sistema operativo y se establecieron las credenciales administrativas iniciales.

Posteriormente se verificó el funcionamiento del sistema y se preparó el servidor para la configuración de los servicios de infraestructura.

## 4. Identificación del servidor

Se estableció el nombre del equipo:

`SRV-DC01`

Este nombre permite identificar al servidor dentro de la infraestructura y posteriormente localizarlo mediante DNS.

Para consultar la información del sistema se utilizaron los siguientes comandos:

```powershell
hostname
```

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, CsName
```

## 5. Administración mediante PowerShell

Se utilizó PowerShell como herramienta principal para administrar el servidor.

Permite ejecutar tareas de configuración, consultar servicios, administrar usuarios, configurar redes e instalar roles del sistema operativo.

Se utilizaron comandos para:

- Consultar información del sistema.
- Identificar interfaces de red.
- Consultar direcciones IP.
- Administrar servicios.
- Instalar roles y características.
- Administrar Active Directory.

## 6. Administración remota mediante SSH

Se habilitó OpenSSH Server para permitir la administración remota del servidor desde la computadora física.

La conexión se realizó mediante redirección de puertos de VirtualBox.

Configuración utilizada:

| Parámetro | Valor |
|---|---|
| Protocolo | SSH |
| Puerto del host | 2222 |
| Puerto del servidor | 22 |
| Dirección del host | 127.0.0.1 |
| Servidor | SRV-DC01 |

Comando de conexión desde PowerShell de la PC física:

```powershell
ssh Administrador@127.0.0.1 -p 2222
```

Esta configuración permitió administrar Windows Server sin necesidad de utilizar directamente su consola gráfica.

## 7. Configuración de red

Se preparó la infraestructura utilizando dos adaptadores virtuales:

- NAT: conectividad hacia redes externas.
- Host-Only: comunicación privada entre la computadora física y las máquinas virtuales.

La interfaz Host-Only del servidor recibió la dirección:

`192.168.56.10/24`

La interfaz NAT conservó su configuración de conectividad.

## 8. Verificaciones realizadas

Se utilizaron herramientas de PowerShell para comprobar el estado del servidor.

### Información del sistema

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, CsName
```

### Interfaces de red

```powershell
Get-NetAdapter
```

```powershell
Get-NetIPConfiguration
```

### Servicios principales

```powershell
Get-Service
```

## 9. Resultado

Se obtuvo un servidor Windows Server 2025 funcional y preparado para desempeñar el rol de controlador de dominio.

Se configuró la administración mediante PowerShell y SSH, además de preparar la conectividad de red necesaria para integrar futuros equipos clientes.