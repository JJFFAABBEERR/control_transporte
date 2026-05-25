# TransporteVoca

App Flutter para el registro y seguimiento del transporte escolar del SENA. Permite registrar entradas, salidas y el conteo de estudiantes transportados por institución.

## Tecnologías

- **Flutter / Dart** — App móvil multiplataforma
- **Firebase Firestore** — Base de datos en tiempo real
- **Material Design 3** — Sistema de diseño UI

## Estructura del proyecto

```
lib/
├── main.dart                # Inicialización de app y Firebase
├── pantalla_inicio.dart     # Pantalla principal de registro
├── pantalla_historial.dart  # Historial de registros
└── firebase_options.dart    # Configuración de Firebase
```

## Funcionalidades

- Registro de eventos de transporte (hora de salida, hora de llegada)
- Selector de institución (Cristo Rey, Empresarial, Fabio Vásquez, Santa Sofía, Los Andes, Juan Manuel, Agustín Nieto)
- Conteo de estudiantes transportados por jornada
- Historial de registros consultable por fecha
- Sincronización en tiempo real con Firestore

## Requisitos

- Flutter SDK `>=3.0.0`
- Proyecto de Firebase configurado

## Configuración

1. Clona el repositorio
2. Agrega el archivo de configuración de Firebase:
   - `google-services.json` → `android/app/`
   - `GoogleService-Info.plist` → `ios/Runner/`
3. Instala dependencias:
   ```bash
   flutter pub get
   ```
4. Ejecuta:
   ```bash
   flutter run
   ```

## Identidad visual

Usa el color institucional del SENA: `#39A900` (verde oficial).
