# Qoder - Evidencia TypeScript

Proyecto de evidencia en TypeScript con estándares de código avanzados, tipado completo y mejores prácticas de desarrollo.

## 📋 Requisitos Previos

- Node.js 18+ 
- npm o yarn
- Git

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/Qoder-evidencia-nov-11-typescript.git

# Navegar al proyecto
cd Qoder-evidencia-nov-11-typescript

# Instalar dependencias
npm install
```

## 📖 Documentación

- **[GUIDELINES.md](./GUIDELINES.md)** - Estándares de código y convenciones del proyecto
- **[implementation-plan-research.md](./implementation-plan-research.md)** - Plan de implementación y research

## 🛠️ Desarrollo

### Scripts disponibles

```bash
# Verificar código contra estándares Ultracite
npm run check

# Arreglar automáticamente problemas de formato y linting
npm run fix

# Ejecutar tests
npm test

# Construir el proyecto
npm run build
```

## 📋 Estándares de Código

Este proyecto utiliza **Ultracite** - un preset de Biome que garantiza:

- ✅ Type-safety con TypeScript estricto
- ✅ Código accesible y performante
- ✅ Consistencia de formato automática
- ✅ Linting integrado

Para más detalles, consulta [GUIDELINES.md](./GUIDELINES.md).

## 🤝 Contribución

### Configurar entorno de desarrollo

```bash
# Crear una rama para tu feature
git checkout -b feature/tu-feature

# Hacer cambios y commits
git add .
git commit -m "Descripción clara del cambio"

# Enviar cambios
git push origin feature/tu-feature
```

### Antes de hacer commit

1. Verifica que el código cumple los estándares:
   ```bash
   npm run check
   ```

2. Arregla automáticamente problemas:
   ```bash
   npm run fix
   ```

3. Ejecuta tests (si existen):
   ```bash
   npm test
   ```

### Permisos de colaboradores

Para mantener la calidad del código, se han establecido las siguientes reglas:

- **Todos los colaboradores**: Pueden crear branches y pull requests
- **Code review obligatorio**: Al menos 1 aprobación antes de merge
- **CI/CD checks**: Deben pasar todos los tests y validaciones
- **Protección de rama main**: No se permiten pushes directos

## 📝 Commit conventions

Usa mensajes claros y descriptivos:

```
feat: agregar nueva funcionalidad
fix: corregir bug específico
docs: actualizar documentación
style: cambios de formato (Ultracite)
refactor: refactorización de código
test: agregar o actualizar tests
chore: cambios de configuración
```

## 📄 Licencia

[Define tu licencia aquí - ej: MIT, Apache 2.0, etc.]

## 📞 Contacto

Para preguntas o sugerencias, abre un [issue](../../issues) en este repositorio.

---

**Mantén el código limpio, tipado y bien documentado.** 🚀
