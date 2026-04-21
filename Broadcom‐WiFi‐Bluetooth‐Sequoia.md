<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Broadcom Wi-Fi y Bluetooth en macOS Sequoia (Hackintosh)</h1>
<blockquote>
<p>Guía para habilitar tarjetas Broadcom nativas (Fenvi T-919 y compatibles) en macOS 15 Sequoia mediante kexts heredados y OpenCore Legacy Patcher.</p>
</blockquote>
<blockquote>
<p><strong>Créditos:</strong> Solución basada en el trabajo de <a href="https://github.com/dortania/OpenCore-Legacy-Patcher/">OpenCore Legacy Patcher</a>.</p>
</blockquote>
<hr>
<h2>Contenido</h2>
<ol>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#requisitos-previos">Requisitos previos</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#hardware-recomendado">Hardware recomendado</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-1--kexts-necesarios">Fase 1 — Kexts necesarios</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-2--configuraci%C3%B3n-configplist">Fase 2 — Configuración config.plist</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-3--nvram-y-sip">Fase 3 — NVRAM y SIP</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-4--aplicar-root-patch">Fase 4 — Aplicar root patch</a></li>
<li><a href="https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Requisitos previos</h2>
<p>Antes de comenzar verifica que cumples con lo siguiente:</p>
<ul>
<li>OpenCore <strong>0.9.2 o superior</strong></li>
<li>macOS <strong>Sequoia 15.x</strong> instalado y arrancando</li>
<li>EFI base funcional (sistema bootea sin errores)</li>
<li><strong>Backup de tu EFI</strong> realizado antes de cualquier cambio</li>
<li><code>SecureBootModel</code> actualmente en cualquier valor (se cambiará en Fase 2)</li>
</ul>
<hr>
<h2>Hardware recomendado</h2>
<p>Para funcionalidad nativa de AirDrop, Handoff y Continuity en Sequoia se requiere una tarjeta con chipset Broadcom compatible.</p>
<p><strong>Recomendado:</strong> Fenvi T-919 (BCM94360CD) — <a href="https://amzn.to/3OOEQoa">Ver en Amazon</a></p>
<blockquote>
<p>✅ La Fenvi T-919 es plug &amp; play en macOS hasta Ventura. En Sequoia requiere los pasos de esta guía.</p>
</blockquote>
<hr>
<h2>Video tutorial</h2>
<p><a href="https://www.youtube.com/watch?v=ZIEt9QYUu0Y"><img src="https://img.youtube.com/vi/ZIEt9QYUu0Y/0.jpg" alt="Video Broadcom Sequoia"></a></p>
<hr>
<h2>Fase 1 — Kexts necesarios</h2>
<p>Descarga e inyecta los siguientes kexts en <code>EFI/OC/Kexts</code> y decláralos en <code>config.plist</code> respetando el orden de dependencia.</p>

Orden | Kext | Notas
-- | -- | --
1 | IOSkywalk.kext | Base requerida
2 | IO80211FamilyLegacy.kext | Habilitar hijo AirPortBrcmNIC.kext
3 | AirportBrcmFixup | Habilitar hijo AirPortBrcmNIC_Injector.kext
4 | AMFIPass 1.4.1 | Necesario para AMFI desactivado


<blockquote>
<p>ℹ️ <code>ipc_control_port_options=0</code> es necesario para aplicaciones Electron (VS Code, Slack, etc.) con AMFI desactivado.</p>
</blockquote>
<h3>3.2 Persistencia NVRAM (Delete)</h3>
<p>Para forzar la sobreescritura de variables existentes al arrancar:</p>
<ul>
<li><strong>Ruta:</strong> <code>NVRAM → Delete → 7C436110-AB2A-4BBB-A880-FE41995C9F82</code></li>
<li><strong>Keys a agregar:</strong> <code>csr-active-config</code>, <code>boot-args</code></li>
</ul>
<p><img src="https://claude.ai/chat/IMG/Valores%20NVRAM-Delete-9F82.PNG" alt="Configuración NVRAM Delete"></p>
<hr>
<h2>Fase 4 — Aplicar root patch</h2>
<ol>
<li>Guarda <code>config.plist</code> y reinicia el sistema</li>
<li>Descarga y ejecuta <strong><a href="https://github.com/dortania/OpenCore-Legacy-Patcher/releases">OpenCore Legacy Patcher</a></strong></li>
<li>Selecciona <strong>Post-Install Root Patch</strong></li>
<li>Verifica que el parche <strong>"Networking: Modern Wireless"</strong> aparezca disponible</li>
<li>Aplica el parche y reinicia</li>
</ol>
<blockquote>
<p>✅ Después del reinicio Wi-Fi y Bluetooth deben estar completamente funcionales incluyendo AirDrop, Handoff y Continuity.</p>
</blockquote>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Wi-Fi no aparece después del root patch</strong></p>
<ul>
<li>Verifica que el bloqueo de <code>IOSkywalkFamily</code> esté activo con <code>MinKernel 23.0.0</code></li>
<li>Confirma que <code>SecureBootModel</code> está en <code>Disabled</code></li>
<li>Revisa el orden de los kexts en <code>Kernel → Add</code></li>
</ul>
<p><strong>OCLP no muestra el parche "Networking: Modern Wireless"</strong></p>
<ul>
<li>Asegúrate de que <code>AMFIPass</code> está cargando correctamente</li>
<li>Verifica que <code>amfi=0x80</code> está en <code>boot-args</code></li>
<li>Confirma que las entradas <code>Delete</code> de NVRAM están configuradas</li>
</ul>
<p><strong>Kernel panic al arrancar</strong></p>
<ul>
<li>El orden de kexts es incorrecto — revisa la tabla de la Fase 1</li>
<li>Algún kext hijo no está habilitado (AirPortBrcmNIC.kext o AirPortBrcmNIC_Injector.kext)</li>
</ul>
<hr>
<h2>Comunidad y soporte</h2>
&lt;div align="center"&gt;
<p><a href="https://www.reiniertutoriales.com/"><img src="https://img.shields.io/badge/reiniertutoriales.com-161b22?style=flat-square&amp;logo=google-chrome&amp;logoColor=58a6ff" alt="Foro"></a>
<a href="https://youtube.com/c/ReinierTutoriales"><img src="https://img.shields.io/badge/YouTube-161b22?style=flat-square&amp;logo=youtube&amp;logoColor=FF0000" alt="YouTube"></a>
<a href="https://t.me/ReinierTutoriales"><img src="https://img.shields.io/badge/Telegram-161b22?style=flat-square&amp;logo=telegram&amp;logoColor=26A5E4" alt="Telegram"></a>
<a href="https://discord.gg/Z63x4k4Kmj"><img src="https://img.shields.io/badge/Discord-161b22?style=flat-square&amp;logo=discord&amp;logoColor=5865F2" alt="Discord"></a>
<a href="https://www.paypal.com/paypalme/ReinierTutoriales"><img src="https://img.shields.io/badge/PayPal-Donar-0070E0?style=flat-square&amp;logo=paypal&amp;logoColor=white" alt="PayPal"></a>
<a href="https://www.patreon.com/ReinierTutoriales"><img src="https://img.shields.io/badge/Patreon-Apoyar-FF424D?style=flat-square&amp;logo=patreon&amp;logoColor=white" alt="Patreon"></a></p>
&lt;/div&gt;
<hr>
&lt;div align="center"&gt;
&lt;sub&gt;© 2026 ReinierTutoriales · Hecho con precisión, no con promesas&lt;/sub&gt;
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># Broadcom Wi-Fi y Bluetooth en macOS Sequoia (Hackintosh)

> Guía para habilitar tarjetas Broadcom nativas (Fenvi T-919 y compatibles) en macOS 15 Sequoia mediante kexts heredados y OpenCore Legacy Patcher.

> **Créditos:** Solución basada en el trabajo de [[OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/)](https://github.com/dortania/OpenCore-Legacy-Patcher/).

---

## Contenido

1. [[Requisitos previos](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#requisitos-previos)](#requisitos-previos)
2. [[Hardware recomendado](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#hardware-recomendado)](#hardware-recomendado)
3. [[Fase 1 — Kexts necesarios](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-1--kexts-necesarios)](#fase-1--kexts-necesarios)
4. [[Fase 2 — Configuración config.plist](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-2--configuraci%C3%B3n-configplist)](#fase-2--configuración-configplist)
5. [[Fase 3 — NVRAM y SIP](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-3--nvram-y-sip)](#fase-3--nvram-y-sip)
6. [[Fase 4 — Aplicar root patch](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#fase-4--aplicar-root-patch)](#fase-4--aplicar-root-patch)
7. [[Troubleshooting](https://claude.ai/chat/a4590338-c3db-401c-b7d6-c5220315a82f#troubleshooting)](#troubleshooting)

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

**Recomendado:** Fenvi T-919 (BCM94360CD) — [[Ver en Amazon](https://amzn.to/3OOEQoa)](https://amzn.to/3OOEQoa)

> ✅ La Fenvi T-919 es plug & play en macOS hasta Ventura. En Sequoia requiere los pasos de esta guía.

---

## Video tutorial

[![Video Broadcom Sequoia](https://img.youtube.com/vi/ZIEt9QYUu0Y/0.jpg)](https://www.youtube.com/watch?v=ZIEt9QYUu0Y)

---

## Fase 1 — Kexts necesarios

Descarga e inyecta los siguientes kexts en `EFI/OC/Kexts` y decláralos en `config.plist` respetando el orden de dependencia.

| Orden | Kext | Notas |
|:---:|:---|:---|
| 1 | [[IOSkywalk.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IOSkywalkFamily-v1.1.0.zip)](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IOSkywalkFamily-v1.1.0.zip) | Base requerida |
| 2 | [[IO80211FamilyLegacy.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IO80211FamilyLegacy-v1.0.0.zip)](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/main/payloads/Kexts/Wifi/IO80211FamilyLegacy-v1.0.0.zip) | Habilitar hijo `AirPortBrcmNIC.kext` |
| 3 | [[AirportBrcmFixup](https://github.com/dortania/build-repo/releases/download/AirportBrcmFixup-c85ca2d/AirportBrcmFixup-2.1.9-RELEASE.zip)](https://github.com/dortania/build-repo/releases/download/AirportBrcmFixup-c85ca2d/AirportBrcmFixup-2.1.9-RELEASE.zip) | Habilitar hijo `AirPortBrcmNIC_Injector.kext` |
| 4 | [[AMFIPass 1.4.1](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/sequoia-development/payloads/Kexts/Acidanthera/AMFIPass-v1.4.1-RELEASE.zip)](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/sequoia-development/payloads/Kexts/Acidanthera/AMFIPass-v1.4.1-RELEASE.zip) | Necesario para AMFI desactivado |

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
2. Descarga y ejecuta **[[OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)**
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
- Algún kext hijo no está habilitado (AirPortBrcmNIC.kext o AirPortBrcmNIC_Injector.kext)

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