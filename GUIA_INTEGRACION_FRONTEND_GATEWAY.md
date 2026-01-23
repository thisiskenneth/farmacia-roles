# 📨 Prompt para tu Compañero del Frontend

Copia y pega este mensaje para tu compañero:

---

## 🌐 Actualización: Integración con Gateway

Hola! He implementado un **Gateway Service** en el backend que actúa como punto de entrada único para todos los microservicios. Necesito que actualices el frontend para usar el Gateway en lugar de llamar directamente a cada servicio.

### 🔄 Cambio Principal

**ANTES (Sin Gateway):**
- Catalog-Service: `http://localhost:8081/api/medicamentos`
- Customer-Service: `http://localhost:8082/api/clientes`
- Inventory-Service: `http://localhost:8083/api/sucursales`
- Sales-Service: `http://localhost:8084/api/ventas`
- Reports-Service: `http://localhost:8085/api/reportes`

**AHORA (Con Gateway):**
- **TODOS** usan: `http://localhost/api/...`
- Las rutas se mantienen igual, solo cambia la URL base

### ✅ Lo que necesitas cambiar:

1. **Crear/Actualizar configuración** con URL base única:
   ```typescript
   // Angular: environments/environment.ts
   // React: .env o config/api.js
   apiBaseUrl: 'http://localhost/api'
   ```

2. **Actualizar todos los servicios HTTP** para usar la nueva URL base
   - Buscar y reemplazar: `http://localhost:8081` → `http://localhost/api`
   - Buscar y reemplazar: `http://localhost:8082` → `http://localhost/api`
   - Buscar y reemplazar: `http://localhost:8083` → `http://localhost/api`
   - Buscar y reemplazar: `http://localhost:8084` → `http://localhost/api`
   - Buscar y reemplazar: `http://localhost:8085` → `http://localhost/api`

3. **Las rutas NO cambian**, solo el puerto/base URL:
   - `/api/medicamentos` ✅ igual
   - `/api/clientes` ✅ igual
   - `/api/prescripciones` ✅ igual
   - `/api/sucursales` ✅ igual
   - `/api/inventarios` ✅ igual
   - `/api/ventas` ✅ igual
   - `/api/reportes` ✅ igual

### 📋 Ejemplo Rápido:

**Antes:**
```typescript
private apiUrl = 'http://localhost:8081/api/medicamentos';
```

**Ahora:**
```typescript
private apiUrl = 'http://localhost/api/medicamentos';
```

### 🚀 Requisitos:

1. El backend debe estar corriendo:
   ```bash
   docker-compose up -d
   ```

2. Verificar que el Gateway funciona:
   ```bash
   curl http://localhost/api/medicamentos
   ```

### 📚 Documentación Completa:

He creado una guía detallada en `GUIA_INTEGRACION_FRONTEND_GATEWAY.md` con:
- Ejemplos completos para Angular y React
- Código listo para copiar/pegar
- Checklist de cambios
- Tabla de conversión de URLs

### ❓ Si tienes dudas:

1. Revisa `GUIA_INTEGRACION_FRONTEND_GATEWAY.md` para más detalles
2. Las rutas se mantienen iguales, solo cambia el puerto
3. Si algo no funciona, verifica que el Gateway esté corriendo en el puerto 80

¡Gracias! 🎉

---
