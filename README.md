# Proyecto OpenStack

## Descripción

Este proyecto consiste en la implementación y configuración de un entorno de computación en la nube utilizando **OpenStack**, una plataforma de código abierto que permite crear y administrar infraestructuras de nube privadas y públicas.

El objetivo principal es comprender la arquitectura de OpenStack y desplegar servicios esenciales para la administración de recursos de cómputo, almacenamiento y redes virtuales.

---

## Objetivos

- Implementar una infraestructura basada en OpenStack.
- Configurar los principales servicios de la plataforma.
- Crear y administrar instancias virtuales.
- Gestionar redes, imágenes y almacenamiento.
- Comprender el funcionamiento de una nube IaaS (Infrastructure as a Service).

---

## Tecnologías utilizadas

- OpenStack
- Ubuntu Server
- Python
- VirtualBox / VMware
- Linux
- SSH
- Horizon Dashboard

---

## Componentes de OpenStack utilizados

| Servicio | Descripción |
|------------|-------------|
| Nova | Administración de instancias de cómputo |
| Neutron | Configuración de redes virtuales |
| Glance | Gestión de imágenes |
| Keystone | Autenticación e identidad |
| Horizon | Interfaz web de administración |
| Cinder | Almacenamiento por bloques |

---

## Instalación

### 1. Actualizar el sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Instalar OpenStack

```bash
sudo apt install openstack
```

> Dependiendo de la distribución y versión, pueden ser necesarios paquetes adicionales.

### 3. Configurar servicios

Configurar:

- Keystone
- Glance
- Nova
- Neutron
- Horizon

---

## Ejecución

Acceder al panel Horizon (dentro de la red de máquinas virtuales):

```
http://10.0.0.11/horizon
```

Iniciar sesión con las credenciales configuradas durante la instalación.

---

## Funcionalidades

- Administración de usuarios y proyectos.
- Gestión de imágenes del sistema operativo.
- Creación de máquinas virtuales.
- Configuración de redes virtuales.
- Asignación de recursos de almacenamiento.
- Acceso mediante interfaz web Horizon.

---

## Referencias

- https://www.openstack.org/
- https://docs.openstack.org/
- https://ubuntu.com/openstack

---

## Autor colaborativo

**Angel Rodrigo Gutiérrez Pedroza**

Estudiante de Ingeniería en Sistemas Computacionales
