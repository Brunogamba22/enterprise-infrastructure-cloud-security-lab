# Configuración y administración de DNS

## 1. Introducción

DNS (Domain Name System) es un servicio que permite traducir nombres de dominio y equipos en direcciones IP.

En una infraestructura empresarial, DNS cumple un papel fundamental porque permite que los equipos localicen servidores y servicios de red mediante nombres.

Active Directory utiliza DNS para que las estaciones de trabajo puedan encontrar los controladores de dominio y los servicios necesarios para autenticarse.

En este laboratorio se implementó el servicio DNS sobre Windows Server 2025, integrado con Active Directory.

## 2. Infraestructura DNS

| Parámetro | Configuración |
|---|---|
| Servidor DNS | SRV-DC01 |
| Dominio | corp.test |
| IP Host-Only | 192.168.56.10 |
| IP NAT | 10.0.2.10 |
| Servicio | DNS Server |

El servidor utiliza su propio servicio DNS para resolver los nombres internos del dominio.

La interfaz Host-Only del servidor utiliza loopback (127.0.0.1) como servidor DNS.

La estación de trabajo Windows 11 utiliza 192.168.56.10 como DNS preferido.

## 3. Zonas DNS

Se configuraron zonas DNS integradas con Active Directory.

Las principales zonas del laboratorio son:

- `corp.test`
- `_msdcs.corp.test`

### Zona corp.test

Contiene los registros relacionados con los equipos y servicios del dominio.

### Zona _msdcs.corp.test

Contiene registros utilizados por Active Directory para localizar controladores de dominio y servicios relacionados.

Al integrar DNS con Active Directory, la información de las zonas puede almacenarse y replicarse mediante los mecanismos del directorio.

## 4. Registros DNS

### Registro A

Asocia un nombre de host con una dirección IPv4.

Ejemplo:

`SRV-DC01.corp.test → 192.168.56.10`

### Registro SRV

Permite localizar servicios específicos dentro de una red.

Active Directory utiliza registros SRV para que los clientes encuentren servicios como LDAP y Kerberos en los controladores de dominio.

Ejemplo:

`_ldap._tcp.dc._msdcs.corp.test`

Este registro permite localizar el servicio LDAP de un controlador de dominio.

En el laboratorio se verificó que el registro SRV apuntara a:

`SRV-DC01.corp.test`

Puerto LDAP:

`389`

## 5. Configuración de reenviadores DNS

Se configuraron reenviadores DNS para resolver consultas correspondientes a dominios externos.

Direcciones utilizadas:

- 1.1.1.1
- 8.8.8.8

Comando utilizado:

```powershell
Set-DnsServerForwarder -IPAddress 1.1.1.1,8.8.8.8
```

Los reenviadores permiten que el servidor DNS consulte servidores externos cuando no puede resolver una consulta utilizando sus zonas locales.

## 6. Comandos de administración y verificación

### Consultar zonas DNS

```powershell
Get-DnsServerZone
```

### Consultar reenviadores

```powershell
Get-DnsServerForwarder
```

### Consultar servidores DNS configurados en una interfaz

```powershell
Get-DnsClientServerAddress
```

### Consultar registros SRV de Active Directory

```powershell
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.test -Type SRV -Server 192.168.56.10
```

### Comprobar resolución de nombres externos

```powershell
Resolve-DnsName google.com -Server 192.168.56.10
```

### Consultar el dominio mediante nslookup

```powershell
nslookup corp.test 192.168.56.10
```

## 7. Integración DNS y Active Directory

La estación de trabajo Windows 11 utiliza el servidor DNS interno del dominio.

Esta configuración es necesaria para que el cliente pueda localizar el controlador de dominio y los servicios de Active Directory.

Durante la integración del equipo cliente se verificó la resolución de nombres y la localización del servicio LDAP mediante registros SRV.

## 8. Resultado

Se implementó un servicio DNS integrado con Active Directory.

Se verificó la resolución de nombres internos, la existencia de registros SRV y la resolución de dominios externos mediante reenviadores DNS.

El servicio quedó operativo para permitir que las estaciones de trabajo localicen los servicios del dominio `corp.test`.