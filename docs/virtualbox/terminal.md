# 📝 NOTES.md — Configuración Regional en Ubuntu 18.04

Este documento describe cómo corregir problemas relacionados con la configuración regional (`locale`) en Ubuntu 18.04, especialmente cuando afectan la apertura de la terminal gráfica (GNOME Terminal). Se proponen dos configuraciones reproducibles: una completamente en inglés (US) y otra en español (México).

---

## 🧠 Contexto

En sistemas Ubuntu, las variables de entorno `LANG`, `LC_ALL`, y otras `LC_*` determinan el idioma, formato numérico, moneda, fechas, y codificación. Una configuración inconsistente o incompleta puede impedir que aplicaciones gráficas funcionen correctamente.

---

## ✅ Opción 1: Configuración completa en inglés (en_US.UTF-8)

Ideal para entornos técnicos donde se prefiere el idioma inglés para mensajes del sistema y herramientas como ROS.

### 📄 Archivo `/etc/default/locale`

```bash
LANG=en_US.UTF-8
LANGUAGE=en_US
LC_ALL=en_US.UTF-8
```

### 🛠️ Comandos para aplicar

```bash
sudo locale-gen en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
```

## ✅ Opción 2: Configuración completa en español de México (es_MX.UTF-8)
Útil para entornos educativos o usuarios que prefieren el sistema en español, con formatos regionales mexicanos.

### 📄 Archivo `/etc/default/locale`

```bash
LANG=es_MX.UTF-8
LANGUAGE=es_MX:en_US
LC_ALL=es_MX.UTF-8
```

### 🛠️ Comandos para aplicar

```bash
sudo locale-gen es_MX.UTF-8
sudo update-locale LANG=es_MX.UTF-8 LC_ALL=es_MX.UTF-8
```

### 🔍 Verificación
Después de aplicar los cambios, reinicia el sistema y verifica con:
`locale`


Todas las variables deben reflejar el locale elegido y estar correctamente codificadas como UTF-8.

## 🧪 Tip adicional
Evita dejar `LC_ALL` vacío, ya que puede causar errores como:
`Unable to init server: Could not connect: Connection refused`



## 📚 Referencias
- Ubuntu Locale Documentation: https://help.ubuntu.com/community/Locale
- ROS and Locale Compatibility: https://wiki.ros.org/ROS/EnvironmentVariables


