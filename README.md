# 3147246-Ladino-Erick-Fastapi-Semana-5

## 🧾 **Resumen Técnico y Reflexión - Semana 5**

Esta semana de trabajo marcó un gran avance en la comprensión práctica de conceptos clave como autenticación, autorización y seguridad en APIs. A través de la implementación con FastAPI y JWT, el proyecto evolucionó de una simple API a una plataforma con controles de acceso más seguros y organizados. A continuación, detallo la configuración local del entorno y algunas reflexiones personales sobre lo aprendido.

---

### 🔧 **Entorno de Desarrollo Local**

El proyecto está configurado para colaborar en equipo sin interferir con configuraciones globales:

* 🗂️ **Entorno virtual dedicado:** `venv-personal/`
* 🔒 **Configuración de Git:** Solo afecta este repositorio, no la configuración global del sistema.
* 📦 **Dependencias aisladas:** No modifican otros entornos Python del equipo.

---

### 🚀 **Pasos para Ejecutar el Proyecto**

bash
# 1. Activar entorno virtual local
source venv-personal/bin/activate

# 2. Instalar librerías requeridas
pip install -r requirements.txt

# 3. Iniciar el servidor de desarrollo
uvicorn main:app --reload --port 8000


---

### 🛠️ **Notas Técnicas Personales**

* ⚙️ **Git local:** Configurado solo para este repositorio.
* 📧 **Email de GitHub:** Se usó un correo privado para proteger la identidad.
* 🧪 **Entorno aislado:** Todas las librerías están contenidas en `venv-personal/`.
* 🌐 **Puerto por defecto:** `8000` (puede modificarse si hay conflictos).

---

### ❗ **Resolución de Problemas Frecuentes**

| Problema                        | Solución                                                |
| ------------------------------- | ------------------------------------------------------- |
| El entorno virtual no se activa | `rm -rf venv-personal && python3 -m venv venv-personal` |
| Puerto ocupado                  | Cambiar el parámetro `--port` al iniciar Uvicorn        |
| Problemas con Git               | Verificar `git config user.name` y `user.email`         |
| Cambiar email en GitHub         | Usar el email privado desde la configuración de GitHub  |

---

### 💡 **Reflexión Final - Semana 5**

Durante esta semana profundicé en los conceptos de **autenticación** y **autorización**, los cuales antes me resultaban similares. Al trabajar con JWT y roles de usuario, entendí que la autenticación verifica quién eres, mientras que la autorización define lo que puedes hacer dentro del sistema.

Implementar el **hash de contraseñas** me hizo tomar conciencia del valor de proteger la información del usuario. No basta con permitir el inicio de sesión; también es vital que los datos estén seguros incluso ante vulneraciones.

Además, el control de acceso por roles me ayudó a imaginar escenarios reales de uso. Saber cómo restringir funcionalidades por tipo de usuario llevó a que la API ya no se sintiera como un ejercicio, sino como un sistema sólido y preparado para producción.