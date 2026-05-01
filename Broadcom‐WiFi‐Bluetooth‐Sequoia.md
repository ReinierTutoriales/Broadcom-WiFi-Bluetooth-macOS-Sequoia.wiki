# Broadcom Wi-Fi y Bluetooth en macOS Sequoia (Hackintosh)

> Guía para habilitar tarjetas Broadcom nativas (Fenvi T-919 y compatibles) en macOS 15 Sequoia mediante kexts heredados y OpenCore Legacy Patcher.

> **Créditos:** Solución basada en el trabajo de [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/).

---

## Contenido

1. [Requisitos previos](#requisitos-previos)
2. [Hardware recomendado](#hardware-recomendado)
3. [Fase 1 — Kexts necesarios](#fase-1--kexts-necesarios)
4. [Fase 2 — Configuración config.plist](#fase-2--configuración-configplist)
5. [Fase 3 — NVRAM y SIP](#fase-3--nvram-y-sip)
6. [Fase 4 — Aplicar root patch](#fase-4--aplicar-root-patch)
7. [Troubleshooting](#troubleshooting)

---

## Requisitos previos

Antes de comenzar verifica que cumples con lo siguiente:

- OpenCore **0.9.2 o superior**
- macOS **Sequoia 15.x** instalado y arrancando
- EFI base funcional (sistema bootea sin errores)
- **Backup de tu EFI** realizado antes de cualquier cambio
- `SecureBootModel` actualmente en cualquier valor (se cambiará en Fase 2)

---

## Hardware recomendado

Para funcionalidad nativa de AirDrop, Handoff y Continuity en Sequoia se requiere una tarjeta con chipset Broadcom compatible.

**Recomendado:** Fenvi T-919 (BCM94360CD) — [Ver en Amazon](https://amzn.to/3OOEQoa)

> ✅ La Fenvi T-919 es plug & play en macOS hasta Ventura. En Sequoia requiere los pasos de esta guía.

---

## Video tutorial

[![Video Broadcom Sequoia](https://img.youtube.com/vi/ZIEt9QYUu0Y/0.jpg)](https://www.youtube.com/watch?v=ZIEt9QYUu0Y)

---

## Fase 1 — Kexts necesarios

Descarga e inyecta los siguientes kexts en `EFI/OC/Kexts` y decláralos en `config.plist` respetando el orden de dependencia.

| Orden | Kext | Notas |
|:---:|:---|:---|
| 1 | [IOSkywalk.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IOSkywalkFamily-v1.1.0.zip) | Base requerida |
| 2 | [IO80211FamilyLegacy.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IO80211FamilyLegacy-v1.0.0.zip) | Habilitar hijo `AirPortBrcmNIC.kext` |
| 3 | [AirportBrcmFixup](https://github.com/dortania/build-repo/releases/download/AirportBrcmFixup-c85ca2d/AirportBrcmFixup-2.1.9-RELEASE.zip) | Habilitar hijo `AirPortBrcmNIC_Injector.kext` |
| 4 | [AMFIPass 1.4.1](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/sequoia-development/payloads/Kexts/Acidanthera/AMFIPass-v1.4.1-RELEASE.zip) | Necesario para AMFI desactivado |

> ⚠️ El orden de carga es crítico. Un orden incorrecto causa kernel panic o que Wi-Fi no aparezca.

---

## Fase 2 — Configuración config.plist

### 2.1 Orden de carga y MinKernel

En `Kernel → Add` verifica que el orden coincida exactamente con la tabla anterior. Establece `MinKernel = 23.0.0` en cada uno de estos kexts para limitar la inyección a macOS Sonoma y Sequoia en sistemas con arranque múltiple.

![Orden de Kexts OpenCore](IMG/orden-kexts-MinKernel.PNG)

### 2.2 Bloqueo de IOSkywalkFamily

Es obligatorio bloquear el kext nativo del sistema para evitar conflictos con la versión inyectada.

- **Ruta:** `Kernel → Block`
- **Identificador:** `com.apple.iokit.IOSkywalkFamily`
- **Strategy:** `Exclude`
- **MinKernel:** `23.0.0`

```xml
<dict>
    <key>Arch</key>
    <string>Any</string>
    <key>Comment</key>
    <string>Allow IOSkywalk Downgrade</string>
    <key>Enabled</key>
    <true/>
    <key>Identifier</key>
    <string>com.apple.iokit.IOSkywalkFamily</string>
    <key>MaxKernel</key>
    <string></string>
    <key>MinKernel</key>
    <string>23.0.0</string>
    <key>Strategy</key>
    <string>Exclude</string>
</dict>
```

### 2.3 SecureBootModel

- **Ruta:** `Misc → Security → SecureBootModel`
- **Valor:** `Disabled`

> ⚠️ **Obligatorio.** Sin este cambio OCLP no puede aplicar el root patch. No omitir.

---

## Fase 3 — NVRAM y SIP

### 3.1 Deshabilitar SIP y AMFI

- **Ruta:** `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82`

| Clave | Valor |
|:---|:---|
| `csr-active-config` | `03080000` |
| `boot-args` | `amfi=0x80 ipc_control_port_options=0` |

> ℹ️ `ipc_control_port_options=0` es necesario para aplicaciones Electron (VS Code, Slack, etc.) con AMFI desactivado.

### 3.2 Persistencia NVRAM (Delete)

Para forzar la sobreescritura de variables existentes al arrancar:

- **Ruta:** `NVRAM → Delete → 7C436110-AB2A-4BBB-A880-FE41995C9F82`
- **Keys a agregar:** `csr-active-config`, `boot-args`

![Configuración NVRAM Delete](IMG/Valores%20NVRAM-Delete-9F82.PNG)

---

## Fase 4 — Aplicar root patch

1. Guarda `config.plist` y reinicia el sistema
2. Descarga y ejecuta **[OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)**
3. Selecciona **Post-Install Root Patch**
4. Verifica que el parche **"Networking: Modern Wireless"** aparezca disponible
5. Aplica el parche y reinicia

> ✅ Después del reinicio Wi-Fi y Bluetooth deben estar completamente funcionales incluyendo AirDrop, Handoff y Continuity.

---

## Troubleshooting

**Wi-Fi no aparece después del root patch**
- Verifica que el bloqueo de `IOSkywalkFamily` esté activo con `MinKernel 23.0.0`
- Confirma que `SecureBootModel` está en `Disabled`
- Revisa el orden de los kexts en `Kernel → Add`

**OCLP no muestra el parche "Networking: Modern Wireless"**
- Asegúrate de que `AMFIPass` está cargando correctamente
- Verifica que `amfi=0x80` está en `boot-args`
- Confirma que las entradas `Delete` de NVRAM están configuradas

**Kernel panic al arrancar**
- El orden de kexts es incorrecto — revisa la tabla de la Fase 1
- Algún kext hijo no está habilitado (`AirPortBrcmNIC.kext` o `AirPortBrcmNIC_Injector.kext`)

---

## Comunidad y soporte

<div align="center">

[![Foro](https://img.shields.io/badge/reiniertutoriales.com-161b22?style=flat-square&logo=google-chrome&logoColor=58a6ff)](https://www.reiniertutoriales.com/)
[![YouTube](https://img.shields.io/badge/YouTube-161b22?style=flat-square&logo=youtube&logoColor=FF0000)](https://youtube.com/c/ReinierTutoriales)
[![Telegram](https://img.shields.io/badge/Telegram-161b22?style=flat-square&logo=telegram&logoColor=26A5E4)](https://t.me/ReinierTutoriales)
[![Discord](https://img.shields.io/badge/Discord-161b22?style=flat-square&logo=discord&logoColor=5865F2)](https://discord.gg/Z63x4k4Kmj)
[![PayPal](https://img.shields.io/badge/PayPal-Donar-0070E0?style=flat-square&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/ReinierTutoriales)
[![Patreon](https://img.shields.io/badge/Patreon-Apoyar-FF424D?style=flat-square&logo=patreon&logoColor=white)](https://www.patreon.com/ReinierTutoriales)

</div>

---

<div align="center">
<sub>© 2026 ReinierTutoriales · Hecho con precisión, no con promesas</sub>
</div>