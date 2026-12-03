# Moto Gas

Aplicación web y móvil (Capacitor + Android) para llevar el control de combustible, rendimiento (`km/L`), autonomía estimada y mantenimiento preventivo de cualquier motocicleta.

## Funcionalidades

- **Tablero principal:** indicador visual del nivel estimado de gasolina en el tanque, kilómetros restantes estimados, odómetro global y rendimiento promedio (`km/L`).
- **Calculadora de viaje:** estima si el combustible actual alcanza para una distancia determinada.
- **Historial y estadísticas de cargas:** gasto mensual y anual, precio promedio por litro, resumen semanal, costo por kilómetro, tendencia de rendimiento y búsqueda rápida.
- **Gráfica de nivel en el tiempo:** evolución estimada del tanque en los últimos 7 días, 30 días o histórico completo.
- **Mantenimiento y recordatorios:** registro de servicios (aceite, llantas, frenos, cadena, etc.) con alertas automáticas por kilometraje o tiempo.
- **Configuración personalizable:** nombre de la moto, capacidad del tanque, rendimiento de respaldo y umbrales de alerta (bajo / reserva).
- **Respaldo y exportación:** respaldo/restauración en JSON y exportación del resumen mensual en imagen PNG (compatible con descarga web y compartir nativo en Android).

## Requisitos

- [Node.js](https://nodejs.org/)
- [Android Studio](https://developer.android.com/studio) (opcional, para compilar el APK)

## Instalación y uso

```bash
# Instalar dependencias
npm install

# Sincronizar archivos web con el proyecto Android
npm run sync

# Abrir proyecto en Android Studio
npm run open
```

También puedes abrir directamente `www/index.html` en cualquier navegador para usar la versión web (los datos se guardan localmente en `localStorage`).

## Estructura del proyecto

- `www/` — Código fuente de la aplicación (`index.html` e íconos).
- `android/` — Proyecto Android generado con Capacitor.
- `capacitor.config.json` — Configuración de Capacitor (`appId`, `appName`, `webDir`).
