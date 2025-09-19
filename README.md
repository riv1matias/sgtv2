# 🏗️ Sistema de Gestión de Tareas (SGT)

Sistema de Gestión de Tareas de Mantenimiento desarrollado con tecnologías modernas para la gestión completa del ciclo de vida de tareas de mantenimiento.

## 🎨 Características Principales

### ✅ Funcionalidades Implementadas
- **Gestión Completa de Tareas**: CRUD completo con permisos por rol
- **Workflow de Estados**: 9 estados con aprobaciones secuenciales
- **Sistema de Certificados**: Emisión y edición con materiales y mano de obra
- **Observaciones Inteligentes**: Comunicación entre roles con historial
- **Autenticación Avanzada**: JWT con 10 roles diferentes
- **Interfaz Profesional**: Diseño inspirado en Telecom Personal y Flow

### 🔧 Tecnologías Utilizadas
- **Backend**: Node.js + Express.js + SQLite3 + JWT + bcrypt
- **Frontend**: SvelteKit + TypeScript + TailwindCSS
- **Base de Datos**: SQLite con migraciones
- **Diseño**: Sistema de diseño profesional con paleta personalizada

## 🚀 Inicio Rápido

### Prerrequisitos
- Node.js 18+
- npm o yarn

### Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/riv1matias/sgtv2.git
cd sgtv2
```

2. **Instalar dependencias del backend**
```bash
cd backend
npm install
```

3. **Instalar dependencias del frontend**
```bash
cd ../frontend
npm install
```

### Configuración

1. **Configurar variables de entorno**
```bash
cd backend
cp .env.example .env
# Editar .env con tus configuraciones
```

2. **Inicializar base de datos**
```bash
node scripts/initDatabase.mjs
```

### Ejecución

1. **Iniciar backend** (desde directorio backend)
```bash
node server.js
```

2. **Iniciar frontend** (desde directorio frontend, en terminal nueva)
```bash
npm run dev
```

### Acceso
- **Backend API**: http://localhost:3000
- **Frontend**: http://localhost:5173

### Credenciales de Prueba
- **Email**: admin@test.com
- **Contraseña**: password123
- **Rol**: Superadministrador

## 📁 Estructura del Proyecto

```
sgtv2/
├── backend/                    # API REST
│   ├── controllers/           # Controladores HTTP
│   ├── services/             # Servicios de negocio
│   ├── routes/               # Definición de rutas
│   ├── middleware/           # Middlewares de autenticación
│   ├── utils/                # Utilidades
│   ├── scripts/              # Scripts de inicialización
│   ├── db/                   # Base de datos SQLite
│   └── server.js             # Punto de entrada
├── frontend/                  # Interfaz de usuario
│   ├── src/
│   │   ├── lib/
│   │   │   ├── components/   # Componentes reutilizables
│   │   │   ├── stores/       # Gestión de estado
│   │   │   ├── services/     # Servicios API
│   │   │   └── types/        # Definiciones TypeScript
│   │   ├── routes/           # Páginas SvelteKit
│   │   └── app.css          # Estilos globales
│   └── tailwind.config.js    # Configuración Tailwind
├── chat_history.txt          # Historial completo del desarrollo
├── dev_log.md               # Registro de desarrollo
└── README.md                # Esta documentación
```

## 🎯 Workflow de Estados

1. **Asignada** → Tarea creada y asignada a inspector
2. **En Progreso** → Proveedor inicia el trabajo
3. **Pendiente Certificación Inspector** → Proveedor emite certificado
4. **Pendiente Aprobación Supervisor** → Inspector aprueba (opcional)
5. **Pendiente Aprobación Administrativa** → Supervisor aprueba
6. **Pendiente Autorización Gerente** → Administrativo aprueba (opcional)
7. **Pendiente Aprobación Cerco** → Gerente aprueba
8. **Finalizada - Aprobada** → CERCO aprueba definitivamente

### Estados Especiales
- **Observada por [Rol]**: Tarea devuelta para corrección
- **Cancelada**: Tarea anulada por proveedor

## 👥 Roles de Usuario

1. **Inspector**: Crea tareas, certifica trabajos
2. **Supervisor Mantenimiento**: Aprueba certificaciones, supervisa inspectores
3. **Supervisor Disponibilidad**: Gestiona disponibilidad
4. **Supervisor Soporte**: Gestiona soporte técnico
5. **Supervisor Provisión**: Gestiona provisiones
6. **Proveedor**: Ejecuta trabajos, emite certificados
7. **Administrativo**: Asigna WO, exporta materiales
8. **Gerente**: Autoriza tareas de alto costo
9. **CERCO**: Aprobación final, exporta mano de obra
10. **Superadmin**: Acceso completo al sistema

## 🎨 Diseño y UX

### Paleta de Colores
- **Azul Principal**: #004B87 (inspirado en Telecom Personal)
- **Azul Secundario**: #00AEEF (azul cielo)
- **Verde**: #009639 (inspirado en Flow)
- **Rojo**: #E73C3C (errores y alertas)
- **Neutro**: #6B7280 (texto y fondos)

### Características de UI/UX
- **Responsive**: Diseño mobile-first
- **Accesible**: Soporte para lectores de pantalla
- **Intuitivo**: Navegación clara y consistente
- **Profesional**: Diseño moderno y limpio
- **Performante**: Carga rápida y fluida

## 📊 API Endpoints

### Autenticación
- `POST /api/user/login` - Inicio de sesión
- `GET /api/user/profile` - Perfil de usuario

### Gestión de Tareas
- `GET /api/tareas` - Lista de tareas con filtros
- `POST /api/tareas` - Crear nueva tarea
- `GET /api/tareas/:id` - Detalles de tarea específica
- `PUT /api/tareas/:id` - Actualizar tarea
- `DELETE /api/tareas/:id` - Eliminar tarea

### Workflow
- `POST /api/tareas/:id/iniciar` - Iniciar tarea
- `POST /api/tareas/:id/certificado` - Emitir certificado
- `PUT /api/tareas/:id/certificado` - Editar certificado
- `POST /api/tareas/:id/aprobar-inspector` - Aprobar como inspector
- `POST /api/tareas/:id/observar-inspector` - Observar como inspector

### Consultas Adicionales
- `GET /api/tareas/:id/historial` - Historial de tarea
- `GET /api/tareas/:id/observaciones` - Observaciones de tarea
- `GET /api/tareas/:id/certificado` - Certificado de tarea
- `GET /api/tareas/:id/adjuntos` - Adjuntos de tarea

## 🛠️ Desarrollo

### Scripts Disponibles

**Backend:**
```bash
cd backend
npm install          # Instalar dependencias
node server.js      # Iniciar servidor
node scripts/initDatabase.mjs  # Inicializar BD
```

**Frontend:**
```bash
cd frontend
npm install         # Instalar dependencias
npm run dev        # Iniciar servidor de desarrollo
npm run build      # Build de producción
npm run preview    # Preview de build
```

### Variables de Entorno

**Backend (.env):**
```env
NODE_ENV=development
PORT=3000
JWT_SECRET=tu_jwt_secret_aqui
JWT_EXPIRES_IN=1h
DB_PATH=./db/sgt.db
CORS_ORIGIN=http://localhost:5173
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW=900000
```

## 📈 Estado del Proyecto

- ✅ **Backend**: 100% funcional
- ✅ **Frontend**: 95% funcional
- ✅ **Base de Datos**: Completamente configurada
- ✅ **Integración**: Backend-frontend funcionando
- ✅ **Autenticación**: JWT implementado
- ✅ **Workflow**: Estados y transiciones completos
- ✅ **Certificados**: Sistema completo implementado
- 🔄 **Próximos pasos**: Formularios avanzados, exportación Excel

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Desarrollado por

**Matias Rivarola** - Desarrollo completo
**Cascade AI Assistant** - Asistencia técnica y documentación

## 📞 Soporte

Para soporte o preguntas, por favor contactar al equipo de desarrollo.

---

*Última actualización: 19 de septiembre de 2025*
