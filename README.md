# Proyecto Final - Barbería del Oeste

Sistema de gestión de turnos para barbería desarrollado con Python y Django. Incluye autenticación de usuarios, gestión de servicios, reserva de turnos, panel de administración y diseño moderno con Bootstrap.

**[Ver el video de demostración](https://youtu.be/J5sVn7YxePs)**

**Stack:** Python, Django 6, SQLite, Bootstrap.

## 🚀 Características

- **Funcionalidades**
  - Registro e inicio de sesión de usuarios
  - Reserva de turnos según disponibilidad
  - Visualización de turnos del usuario
  - Cancelación de turnos
  - CRUD de servicios
  - Panel de administración de turnos
  - Cambio de estado de turnos (Atendido, Cancelado, Ausente)
  - Filtro de turnos por fecha
  - Página About

## 🛠️ Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/Martiherenu1/ProyectoFinalCoderHousePythonDjango.git
   cd ProyectoFinalCoderHousePythonDjango
   ```

2. **Crear y activar entorno virtual**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Instalar dependencias**
   ```bash
   pip install -r requirements.txt
   ```

4. **Variables de entorno (opcional)**

   Para desarrollo local no hace falta nada. Fuera de tu máquina, definí `DJANGO_SECRET_KEY` con una clave propia y `DJANGO_DEBUG=False`.

5. **Configurar base de datos** (desde la carpeta `src`, donde está `manage.py`)
   ```bash
   cd src
   python manage.py migrate
   ```

6. **Crear superusuario (opcional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Ejecutar el servidor**
   ```bash
   python manage.py runserver
   ```

## 👨‍💻 Autor

**Martiniano Hereñu**
- GitHub: [github.com/Martiherenu1](https://github.com/Martiherenu1)
- Email: [martinianoherenu@gmail.com]
---
