# 2. Instalación y Requisitos del Entorno

La preparación adecuada del entorno es el primer paso crítico para establecer una base de seguridad sólida. Esta sección detalla los requisitos mínimos y los pasos iniciales para configurar su infraestructura.

### Requisitos Mínimos del Sistema

Para la mayoría de los despliegues de seguridad, se recomienda un hardware que cumpla o supere las siguientes especificaciones:

* **Sistema Operativo:** Servidor Linux (Ubuntu Server LTS 22.04+, Debian 11+) o Windows Server 2022. Para estaciones de trabajo de administración, se prefiere distribuciones Linux enfocadas en seguridad (ej. Kali Linux, Parrot OS) o Windows con WSL2.
* **Procesador:** Multi-core (Intel i5/Ryzen 5 o superior).
* **Memoria RAM:** Mínimo 8 GB (16 GB o más recomendado para herramientas de análisis).
* **Almacenamiento:** SSD de 256 GB o más para el sistema operativo y registros, con espacio adicional para datos y backups.
* **Conectividad:** Acceso a internet estable para actualizaciones y repositorios.

### Preparación del Entorno Linux (Ejemplo con Ubuntu/Debian)

#### 2.1. Actualización y Parches

Es fundamental mantener el sistema operativo actualizado para aplicar los últimos parches de seguridad.
sudo apt update && sudo apt upgrade -y
sudo apt dist-upgrade -y # Para actualizaciones mayores del sistema
sudo reboot # Reiniciar si se actualiza el kernel
