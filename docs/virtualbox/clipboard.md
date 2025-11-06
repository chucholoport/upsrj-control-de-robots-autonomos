# 📋 CLIPBOARD.md — Portapapeles compartido entre Windows y Ubuntu (VirtualBox 7.1.6)

Este documento explica cómo habilitar el portapapeles compartido entre el sistema anfitrión (Windows) y el sistema invitado (Ubuntu 18.04) en VirtualBox 7.1.6. Esta función permite copiar y pegar texto entre ambos entornos sin necesidad de archivos intermedios.

---

## 🧠 Requisitos previos

- La máquina virtual debe tener instaladas las **Guest Additions**
- La VM debe estar encendida para aplicar el cambio

---

## 🛠️ Paso 1: Activar el portapapeles compartido

1. Abre **VirtualBox Manager** en Windows
2. Selecciona tu máquina virtual → haz clic en **Configuración**
3. Ve a la pestaña **General → Avanzado**
4. En la opción **Portapapeles compartido**, selecciona:
`Bidireccional`

Esto permite copiar y pegar en ambas direcciones: host ↔ guest

5. Opcional: activa también **Arrastrar y soltar** si deseas mover archivos entre escritorios

---

## 🔁 Paso 2: Reiniciar la máquina virtual

Aunque el cambio puede aplicarse en caliente, se recomienda reiniciar para asegurar que los servicios de Guest Additions lo reconozcan:

```bash
sudo reboot
```