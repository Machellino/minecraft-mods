# 🟩 Mods Machello — Servidor Minecraft 1.20.1 (Forge)

[![Portal Oficial](https://img.shields.io/badge/Portal_Oficial-En_Vivo-3c8527?style=for-the-badge)](https://minecrafthost-machellino.web.app)
[![Descargar Instalador](https://img.shields.io/badge/Descargar-Instalar__Mods__Setup.exe-1f6feb?style=for-the-badge)](https://github.com/Machellino/minecraft-mods/releases/latest/download/Instalar_Mods_Setup.exe)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1_Forge-52a535?style=for-the-badge)](https://files.minecraftforge.net/)
[![Java](https://img.shields.io/badge/Java-17_Adoptium-e69d00?style=for-the-badge)](https://adoptium.net/)

Repositorio público oficial del servidor **Mods Machello**.  
Aquí se alojan de forma abierta y verificable el instalador todo-en-uno para amigos y todos los archivos `.jar` de mods del servidor (via **GitHub Releases**).

> 🌐 **Portal Web Oficial (estado EN LÍNEA en vivo, IP del servidor, guía paso a paso y lista de mods):**  
> 👉 **https://minecrafthost-machellino.web.app**

---

## 🚀 Cómo entrar a jugar (2 opciones)

El servidor es compatible tanto con **Minecraft Original (Premium)** como con **TLauncher (No-Premium)**.

### Opción A — Instalador Automático en 1 Clic (Recomendada)
Descarga directa del instalador oficial:  
👉 **[Descargar Instalar_Mods_Setup.exe (Última versión)](https://github.com/Machellino/minecraft-mods/releases/latest/download/Instalar_Mods_Setup.exe)**

**¿Qué incluye y hace automáticamente?**
- **Java 17 (Eclipse Adoptium)** incluido offline (instalación automática).
- **Forge `1.20.1-47.4.32`** instalado en modo cliente sin ventanitas (`--installClient`).
- Instaladores originales de **Minecraft Original** y **TLauncher** (solo si aún no tienes launcher).
- **Sincronización inteligente de mods (SHA-256):** descarga únicamente los mods nuevos o actualizados y respalda los antiguos en `mods_respaldo_*` sin borrar nada.
- **Optimización automática de RAM (4–6 GB)** en tu perfil de Forge para evitar tirones y crasheos.
- **Inyección automática de la IP del servidor** en tu lista de *Multijugador* (`servers.dat`).

### Opción B — Instalación 100% Manual (Cero `.exe` propios)
Si prefieres instalar todo manualmente usando solo instaladores oficiales de cada proyecto:
1. Entra al portal **https://minecrafthost-machellino.web.app**
2. Descarga Java 17 y Forge `1.20.1` desde sus enlaces oficiales.
3. Descarga los archivos `.jar` de la sección **Mods que estamos usando** (o directo desde [Releases](https://github.com/Machellino/minecraft-mods/releases)) y cópialos en `%appdata%\.minecraft\mods`.
4. Asigna **4 a 6 GB de RAM** a tu perfil de Forge y entra con la IP publicada en el portal.

---

## 🔒 Transparencia y Seguridad

Para total tranquilidad de todos los jugadores, este es el detalle exacto de las tecnologías utilizadas y los archivos que toca el instalador:

### Tecnologías utilizadas
| Componente | Uso |
| :--- | :--- |
| **Python 3.12 + CustomTkinter + PyInstaller** | Interfaz nativa de escritorio de *Mods Machello*. |
| **Inno Setup 6 (Open Source)** | Empaquetador clásico de Windows con desinstalador estándar (no pide permisos de Administrador). |
| **Eclipse Adoptium Temurin 17** | Runtime oficial y open-source de Java 17. |
| **Minecraft Forge `1.20.1-47.4.32`** | Mod loader oficial descargado de `maven.minecraftforge.net`. |
| **GitHub Releases (este repo)** | Alojamiento público de `.jar` de mods y releases del instalador. |
| **Firebase Firestore (Solo lectura)** | Estado en vivo (`EN LÍNEA` / `APAGADO`), IP y lista de hashes SHA-256 de mods. No recopila datos personales. |
| **Playit.gg** | Túnel seguro que corre únicamente en la PC del anfitrión para dar la dirección `.joinmc.link` sin abrir puertos ni pedir Hamachi/VPN a los amigos. |

### Carpetas que toca en tu PC
El instalador trabaja **exclusivamente** dentro de `%APPDATA%\.minecraft`:
- `.minecraft\mods\` — sincroniza los `.jar` y respalda mods viejos en `mods_respaldo_FECHA`.
- `.minecraft\versions\` — instala el perfil cliente de Forge `1.20.1`.
- `.minecraft\launcher_profiles.json` — ajusta la RAM recomendada (4–6 GB) en el perfil Forge.
- `.minecraft\servers.dat` — agrega el servidor en el puesto #1 de *Multijugador* conservando tus demás servidores.
- **Sin procesos ocultos:** la app solo corre mientras está abierta; al cerrarla no deja nada en segundo plano.

### ⚠️ Aviso de Windows SmartScreen / Control Inteligente de Aplicaciones
- **NO necesitas desactivar tu antivirus (Windows Defender).**
- Windows muestra el aviso azul de **SmartScreen (*"Editor desconocido"*)** en cualquier `.exe` independiente que no haya pagado un certificado comercial anual a Microsoft (~$300 USD/año). Solo haz clic en **Más información → Ejecutar de todas formas**.
- Si tu Windows 11 tiene activado **Control Inteligente de Aplicaciones** (bloqueo estricto sin botón de continuar), no hace falta desactivarlo: usa la **Opción B (Manual)** en [https://minecrafthost-machellino.web.app](https://minecrafthost-machellino.web.app) para entrar exactamente igual.

---

<p align="center">
  Hecho para la comunidad de <strong>Mods Machello</strong> • <a href="https://minecrafthost-machellino.web.app">Portal Web en Vivo</a>
</p>
