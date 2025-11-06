# 🛠️ INSTALL.md — Instalación de Guest Additions en Ubuntu 18.04 (VirtualBox 7.1.6)

Este documento guía paso a paso la instalación de **Guest Additions** en una máquina virtual Ubuntu 18.04 corriendo en VirtualBox 7.1.6 (Qt6). Esta instalación habilita:

- Ajuste dinámico de resolución de pantalla
- Portapapeles compartido entre host y VM
- Carpetas compartidas
- Mejor rendimiento gráfico

---

## 📦 Requisitos previos

Antes de instalar, asegúrate de tener los siguientes paquetes en Ubuntu:

```bash
sudo apt update
sudo apt install build-essential dkms linux-headers-$(uname -r)
```

## 🧩 Paso 1: Asignar el disco Guest Additions
1. Apaga completamente la máquina virtual.
2. En VirtualBox (host Windows), abre Configuración → Almacenamiento
3. Selecciona el ícono de disco que dice “Vacío”
4. A la derecha, haz clic en el ícono de disco pequeño → “Elegir un archivo de disco…”
5. Selecciona el archivo:
```bash
C:\Program Files\Oracle\VirtualBox\VBoxGuestAdditions.iso
```
6. Marca el checkbox **“CD/DVD vivo”**

## 🚀 Paso 2: Iniciar la VM y montar el disco
Una vez que Ubuntu arranque:

**Verifica si el disco está montado automáticamente:**
```bash
ls /media/$(whoami)/
```

Si no aparece, monta manualmente:
```bash
lsblk
# Busca /dev/sr0 o /dev/cdrom

sudo mount /dev/sr0 /mnt
```


## 🧪 Paso 3: Ejecutar el instalador
```bash
cd /mnt
sudo ./VBoxLinuxAdditions.run
```


## 🔁 Paso 4: Reiniciar la máquina virtual
```bash
sudo reboot
```


## ✅ Verificación
Después del reinicio, verifica que los módulos estén activos:
```bash
lsmod | grep vbox
```

Deberías ver: `vboxguest`, `vboxsf`, `vboxvideo`
También puedes probar cambiar el tamaño de la ventana de VirtualBox: el entorno gráfico de Ubuntu debería ajustarse automáticamente.

## 🧠 Notas didácticas
- El archivo `.run` debe ejecutarse dentro de la VM, no desde Windows.
- El archivo `.exe` es solo para sistemas Windows invitados.
- Si el disco aparece vacío, asegúrate de haber asignado correctamente el `.iso` y marcado “CD/DVD vivo”.

