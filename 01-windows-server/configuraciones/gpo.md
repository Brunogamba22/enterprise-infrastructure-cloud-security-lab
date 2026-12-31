# Administración de GPO y políticas de seguridad

## 1. Introducción

Group Policy Objects (GPO) es una tecnología de Windows que permite administrar y aplicar configuraciones de manera centralizada sobre usuarios y equipos de un dominio.

En este laboratorio se utilizaron GPO para implementar restricciones sobre las cuentas de usuario y administrar configuraciones de seguridad del dominio.

El objetivo fue simular políticas que podrían utilizarse en una infraestructura empresarial.

## 2. Entorno implementado

| Parámetro | Configuración |
|---|---|
| Servidor | SRV-DC01 |
| Dominio | corp.test |
| Sistema operativo | Windows Server 2025 |
| Cliente | PC-CLIENTE01 |
| Sistema cliente | Windows 11 Pro |

## 3. Creación de una GPO

Se creó una política denominada:

`GPO_Restringir_Panel_Control`

El objetivo de esta política es impedir que los usuarios alcanzados por ella accedan al Panel de control de Windows.

Se utilizó el módulo GroupPolicy de PowerShell.

### Importación del módulo

```powershell
Import-Module GroupPolicy
```

### Creación de la GPO

```powershell
New-GPO -Name "GPO_Restringir_Panel_Control"
```

Este comando crea un nuevo objeto de directiva de grupo dentro del dominio.

## 4. Configuración de la restricción

Se configuró una entrada del Registro de Windows mediante:

```powershell
Set-GPRegistryValue `
-Name "GPO_Restringir_Panel_Control" `
-Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" `
-ValueName "NoControlPanel" `
-Type DWord `
-Value 1
```

La configuración establece el valor `NoControlPanel` en 1.

Esta entrada restringe el acceso al Panel de control para los usuarios a los que se aplica la política.

### Conceptos importantes

- HKCU: configuración del usuario actual.
- Explorer: rama del Registro relacionada con el entorno de Windows.
- NoControlPanel: valor que controla la restricción del Panel de control.
- DWORD: tipo de dato utilizado para almacenar un valor numérico.
- Valor 1: restricción habilitada.

## 5. Vinculación de la GPO a una OU

Una GPO creada no se aplica automáticamente a todos los usuarios del dominio.

Para determinar su ámbito de aplicación se debe vincular a un dominio, sitio u OU.

En este laboratorio se vinculó a:

`OU=Usuarios,OU=Empresa,DC=corp,DC=test`

Comando utilizado:

```powershell
New-GPLink `
-Name "GPO_Restringir_Panel_Control" `
-Target "OU=Usuarios,OU=Empresa,DC=corp,DC=test" `
-LinkEnabled Yes
```

Al vincularla a la OU Usuarios, la política puede aplicarse a los usuarios ubicados en sus OU subordinadas, como Sistemas, Administracion y RRHH.

## 6. Herencia de políticas

Las OU pueden recibir políticas vinculadas a sus contenedores superiores.

En este laboratorio, la OU Sistemas se encuentra dentro de Usuarios.

Por lo tanto, Bruno puede recibir la política vinculada a Usuarios mediante herencia.

La herencia permite administrar configuraciones desde niveles superiores de la estructura organizativa.

## 7. Verificación de la GPO

Se utilizaron los siguientes comandos para comprobar la configuración.

### Consultar la GPO

```powershell
Get-GPO -Name "GPO_Restringir_Panel_Control"
```

### Consultar los vínculos y la herencia

```powershell
Get-GPInheritance -Target "OU=Usuarios,OU=Empresa,DC=corp,DC=test"
```

Estas consultas permitieron verificar la existencia de la política y su vinculación con la OU correspondiente.

## 8. Actualización de políticas en el cliente

Desde Windows 11 se utilizó:

```powershell
gpupdate /force
```

Este comando fuerza la actualización de las políticas de grupo.

Posteriormente se consultaron los resultados mediante:

```powershell
gpresult /r
```

El resultado confirmó que `GPO_Restringir_Panel_Control` se encontraba dentro de las políticas aplicadas al usuario `CORP\bruno`.

## 9. Prueba funcional

Se inició sesión en Windows 11 utilizando la cuenta:

`CORP\bruno`

Posteriormente se intentó acceder al Panel de control.

Windows mostró un mensaje indicando que la operación había sido cancelada debido a restricciones aplicadas al equipo.

Esta prueba permitió comprobar que la política no solamente estaba creada y vinculada, sino que también producía el efecto esperado sobre el usuario.

## 10. Política de contraseñas y bloqueo de cuentas

Además de la GPO anterior, se configuró la política predeterminada de contraseñas del dominio mediante Active Directory.

Se utilizó:

```powershell
Set-ADDefaultDomainPasswordPolicy `
-Identity "corp.test" `
-MinPasswordLength 12 `
-ComplexityEnabled $true `
-PasswordHistoryCount 5 `
-MaxPasswordAge (New-TimeSpan -Days 90) `
-LockoutThreshold 5 `
-LockoutDuration (New-TimeSpan -Minutes 15) `
-LockoutObservationWindow (New-TimeSpan -Minutes 15)
```

La configuración implementada fue:

| Parámetro | Valor |
|---|---:|
| Longitud mínima | 12 caracteres |
| Complejidad | Habilitada |
| Historial | 5 contraseñas |
| Vigencia máxima | 90 días |
| Intentos fallidos permitidos | 5 |
| Duración del bloqueo | 15 minutos |
| Ventana de observación | 15 minutos |

La política predeterminada del dominio se aplica a las cuentas de usuario del dominio, independientemente de la OU donde se encuentren.

## 11. Verificación de la política de contraseñas

Se utilizó:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

El resultado permitió comprobar los parámetros de seguridad configurados.

## 12. Resultado

Se implementó una política GPO para restringir el acceso al Panel de control y se verificó su aplicación desde una estación de trabajo Windows 11 integrada al dominio.

También se configuró la política predeterminada de contraseñas y bloqueo de cuentas del dominio.

Estas configuraciones permitieron practicar la administración centralizada de políticas y controles de seguridad en Active Directory.