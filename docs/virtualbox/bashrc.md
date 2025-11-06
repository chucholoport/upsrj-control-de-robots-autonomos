# 🧬 ROS2_ENV.md — Activación automática del entorno ROS 2 Crystal en `.bashrc`

Este documento explica cómo configurar el entorno de ROS 2 Crystal para que se cargue automáticamente al iniciar una terminal en Ubuntu 18.04.

---

## 📦 Requisitos

- ROS 2 Humble instalado en `~/ros2_humbles/ros2-linux/`
- Archivo `setup.bash` presente en esa ruta

---

## 🛠️ Paso 1: Editar `.bashrc`

Abre el archivo `.bashrc` con tu editor favorito:

```bash
nano ~/.bashrc
```

Desplázate al final del archivo y agrega la siguiente línea:
```bash
# Activar entorno ROS 2 Crystal automáticamente
source ~/ros2_crystal/ros2-linux/setup.bash
```

Guarda y cierra (Ctrl+O, Enter, Ctrl+X en nano)

## 🔁 Paso 2: Recargar .bashrc en la sesión actual
```bash
source ~/.bashrc
```

## ✅ Verificación
Abre una nueva terminal y ejecuta:
```bash
printenv | grep ROS
```

Deberías ver variables como:
```bash
ROS_DISTRO=crystal
ROS_VERSION=2
```

También puedes probar directamente:
```bash
ros2 run demo_nodes_py listener
```


## 🧠 Notas didácticas
- Usar source en .bashrc garantiza que el entorno esté listo para cualquier script, terminal o sesión interactiva
- Si trabajas con múltiples versiones de ROS, considera usar conda, venv, o alias para evitar conflictos
