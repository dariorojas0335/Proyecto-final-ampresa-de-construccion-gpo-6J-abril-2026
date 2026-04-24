¡Entendido! Vamos a estructurar este proyecto de forma lógica y profesional, comenzando por la configuración de tus agentes globales (`.agents`) para la automatización, preparando el entorno, y finalmente desarrollando la aplicación de construcción con su CRUD de empleados en Flutter y Firebase.

---

### Fase 1: Configuración de la Habilidad Agente Global (`.agents`)

Para automatizar tus flujos de diseño, código y scraping, crearemos la estructura de la habilidad agente.

En la raíz de tu entorno de trabajo (fuera del proyecto Flutter), genera la siguiente estructura de carpetas y archivos:

```text
.agents/
├── SKILL.md
├── scripts/
│   ├── design_skill.sh      # Script para automatización de diseño (UI/UX)
│   ├── code_skill.sh        # Script para generación y validación de código
│   └── scraping_skill.sh    # Script para extracción de datos (ej. precios de materiales)
├── ejemplos/
│   └── prompt_templates.txt # Ejemplos de uso para los agentes
└── resources/
    └── config.json          # Variables de entorno para los agentes
```

**Contenido de `.agents/SKILL.md`:**

```markdown
# Habilidades Globales del Agente de Construcción

Este módulo define las habilidades automatizadas para el desarrollo y mantenimiento del proyecto.

## Skills Activos
1. **Design Skill:** Genera prototipos y flujos de UI para la app móvil.
2. **Code Skill:** Construye lógica de negocio en Dart/Flutter, integrando Firebase.
3. **Scraping Skill:** Recopila datos de normativas de construcción o precios de proveedores.

## Prerrequisitos
- IDE: VS Code o Antigravity IDE.
- Entorno: Flutter, Dart, Firebase CLI.
```

---

### Fase 2: Prerrequisitos y Preparación del Entorno

Abre tu terminal en VS Code o Antigravity IDE y sigue esta secuencia lógica para verificar herramientas y conectar con Firebase.

**1. Verificar instalación de Flutter:**
```bash
flutter --version
```
*(Si no está instalado, descarga el SDK desde la página oficial de Flutter y agrégalo a tu PATH).*

**2. Instalar herramientas de Firebase (CLI) e Iniciar Sesión:**
```bash
npm install -g firebase-tools
firebase login
```
*(Esto abrirá el navegador para que autorices con tu cuenta de Google).*

**3. Instalar FlutterFire CLI (La herramienta oficial para conectar Flutter y Firebase):**
*(Nota: Si te referías a `flutterbase` como un boilerplate específico, aquí usaremos `flutterfire` que es el estándar oficial).*
```bash
dart pub global activate flutterfire_cli
```

**4. Crear el proyecto en la Consola de Firebase:**
1. Ve a [console.firebase.google.com](https://console.firebase.google.com/).
2. Crea un proyecto llamado `proyecto-construccion`.
3. Ve a **Firestore Database** y haz clic en "Crear base de datos" (iníciala en *Modo de prueba* para desarrollo).

---

### Fase 3: Creación y Configuración del Proyecto Flutter

**1. Crear la carpeta principal y el proyecto:**
```bash
flutter create proyectoconstruccion
cd proyectoconstruccion
```

**2. Vincular Firebase al proyecto:**
Dentro de la carpeta `proyectoconstruccion`, ejecuta:
```bash
flutterfire configure
```
*(Selecciona el proyecto `proyecto-construccion` que creaste en la consola y elige las plataformas: android, ios).*

**3. Configurar `pubspec.yaml`:**
Abre `pubspec.yaml` en tu IDE y añade las dependencias necesarias bajo `dependencies:`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.30.0 # Verifica la última versión si es necesario
  cloud_firestore: ^4.15.0
  cupertino_icons: ^1.0.6
```
Ejecuta en terminal:
```bash
flutter pub get
```

---

### Fase 4: Estructura de Carpetas y Código Funcional (.dart)

Dentro de `proyectoconstruccion/lib/`, crea la siguiente estructura:

```text
lib/
├── models/
│   └── empleado.dart
├── services/
│   └── firestore_service.dart
├── screens/
│   ├── home_screen.dart
│   ├── empleado_list_screen.dart
│   └── empleado_form_screen.dart
├── firebase_options.dart # (Autogenerado por flutterfire)
└── main.dart
```

A continuación, proveo el código funcional para cada archivo:

#### 1. `lib/models/empleado.dart` (Modelo de Datos)
```dart
class Empleado {
  String? id;
  String nombre;
  String puesto;
  double salario;

  Empleado({this.id, required this.nombre, required this.puesto, required this.salario});

  // Para enviar a Firestore
  Map<String, dynamic> toMap() {
    return {
      'nombre': nombre,
      'puesto': puesto,
      'salario': salario,
    };
  }

  // Para leer de Firestore
  factory Empleado.fromMap(Map<String, dynamic> map, String documentId) {
    return Empleado(
      id: documentId,
      nombre: map['nombre'] ?? '',
      puesto: map['puesto'] ?? '',
      salario: (map['salario'] ?? 0).toDouble(),
    );
  }
}
```

#### 2. `lib/services/firestore_service.dart` (Lógica CRUD)
```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/empleado.dart';

class FirestoreService {
  final CollectionReference _empleadosCollection = 
      FirebaseFirestore.instance.collection('empleados');

  // CREATE
  Future<void> addEmpleado(Empleado empleado) async {
    await _empleadosCollection.add(empleado.toMap());
  }

  // READ (Stream)
  Stream<List<Empleado>> getEmpleados() {
    return _empleadosCollection.snapshots().map((snapshot) {
      return snapshot.docs.map((doc) {
        return Empleado.fromMap(doc.data() as Map<String, dynamic>, doc.id);
      }).toList();
    });
  }

  // UPDATE
  Future<void> updateEmpleado(Empleado empleado) async {
    await _empleadosCollection.doc(empleado.id).update(empleado.toMap());
  }

  // DELETE
  Future<void> deleteEmpleado(String id) async {
    await _empleadosCollection.doc(id).delete();
  }
}
```

#### 3. `lib/screens/home_screen.dart` (Pantalla de Inicio)
```dart
import 'package:flutter/material.dart';
import 'empleado_list_screen.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Constructor App - Inicio'),
        backgroundColor: Colors.orangeAccent,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(Icons.construction, size: 100, color: Colors.orange),
            const SizedBox(height: 20),
            ElevatedButton.icon(
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => const EmpleadoListScreen()),
                );
              },
              icon: const Icon(Icons.people),
              label: const Text('Gestionar Empleados'),
              style: ElevatedButton.styleFrom(
                backgroundColor: Colors.orangeAccent,
                padding: const EdgeInsets.symmetric(horizontal: 30, vertical: 15),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

#### 4. `lib/screens/empleado_list_screen.dart` (Pantalla de Lectura y Borrado)
```dart
import 'package:flutter/material.dart';
import '../models/empleado.dart';
import '../services/firestore_service.dart';
import 'empleado_form_screen.dart';

class EmpleadoListScreen extends StatelessWidget {
  const EmpleadoListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final FirestoreService firestoreService = FirestoreService();

    return Scaffold(
      appBar: AppBar(
        title: const Text('Directorio de Empleados'),
        backgroundColor: Colors.orange,
      ),
      body: StreamBuilder<List<Empleado>>(
        stream: firestoreService.getEmpleados(),
        builder: (context, snapshot) {
          if (snapshot.hasError) {
            return const Center(child: Text('Error al cargar datos'));
          }
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          final empleados = snapshot.data ?? [];

          if (empleados.isEmpty) {
            return const Center(child: Text('No hay empleados registrados.'));
          }

          return ListView.builder(
            itemCount: empleados.length,
            itemBuilder: (context, index) {
              final emp = empleados[index];
              return Card(
                margin: const EdgeInsets.all(8.0),
                child: ListTile(
                  leading: const CircleAvatar(child: Icon(Icons.person)),
                  title: Text(emp.nombre),
                  subtitle: Text('${emp.puesto} - \$${emp.salario}'),
                  trailing: Row(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      IconButton(
                        icon: const Icon(Icons.edit, color: Colors.blue),
                        onPressed: () {
                          Navigator.push(
                            context,
                            MaterialPageRoute(
                              builder: (context) => EmpleadoFormScreen(empleado: emp),
                            ),
                          );
                        },
                      ),
                      IconButton(
                        icon: const Icon(Icons.delete, color: Colors.red),
                        onPressed: () => firestoreService.deleteEmpleado(emp.id!),
                      ),
                    ],
                  ),
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        backgroundColor: Colors.orange,
        child: const Icon(Icons.add),
        onPressed: () {
          Navigator.push(
            context,
            MaterialPageRoute(builder: (context) => const EmpleadoFormScreen()),
          );
        },
      ),
    );
  }
}
```

#### 5. `lib/screens/empleado_form_screen.dart` (Pantalla de Creación y Actualización)
```dart
import 'package:flutter/material.dart';
import '../models/empleado.dart';
import '../services/firestore_service.dart';

class EmpleadoFormScreen extends StatefulWidget {
  final Empleado? empleado; // Si es nulo, creamos. Si tiene datos, actualizamos.

  const EmpleadoFormScreen({super.key, this.empleado});

  @override
  _EmpleadoFormScreenState createState() => _EmpleadoFormScreenState();
}

class _EmpleadoFormScreenState extends State<EmpleadoFormScreen> {
  final _formKey = GlobalKey<FormState>();
  final FirestoreService _firestoreService = FirestoreService();
  
  late String _nombre;
  late String _puesto;
  late double _salario;

  @override
  void initState() {
    super.initState();
    _nombre = widget.empleado?.nombre ?? '';
    _puesto = widget.empleado?.puesto ?? '';
    _salario = widget.empleado?.salario ?? 0.0;
  }

  void _guardarFormulario() {
    if (_formKey.currentState!.validate()) {
      _formKey.currentState!.save();
      
      final nuevoEmpleado = Empleado(
        id: widget.empleado?.id,
        nombre: _nombre,
        puesto: _puesto,
        salario: _salario,
      );

      if (widget.empleado == null) {
        _firestoreService.addEmpleado(nuevoEmpleado);
      } else {
        _firestoreService.updateEmpleado(nuevoEmpleado);
      }
      
      Navigator.pop(context); // Regresar a la lista
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.empleado == null ? 'Nuevo Empleado' : 'Editar Empleado'),
        backgroundColor: Colors.orange,
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Form(
          key: _formKey,
          child: Column(
            children: [
              TextFormField(
                initialValue: _nombre,
                decoration: const InputDecoration(labelText: 'Nombre Completo'),
                validator: (value) => value!.isEmpty ? 'Ingresa un nombre' : null,
                onSaved: (value) => _nombre = value!,
              ),
              TextFormField(
                initialValue: _puesto,
                decoration: const InputDecoration(labelText: 'Puesto (Ej. Arquitecto, Albañil)'),
                validator: (value) => value!.isEmpty ? 'Ingresa un puesto' : null,
                onSaved: (value) => _puesto = value!,
              ),
              TextFormField(
                initialValue: _salario > 0 ? _salario.toString() : '',
                decoration: const InputDecoration(labelText: 'Salario Mensual'),
                keyboardType: TextInputType.number,
                validator: (value) => value!.isEmpty ? 'Ingresa el salario' : null,
                onSaved: (value) => _salario = double.parse(value!),
              ),
              const SizedBox(height: 30),
              ElevatedButton(
                onPressed: _guardarFormulario,
                style: ElevatedButton.styleFrom(backgroundColor: Colors.green),
                child: const Text('Guardar', style: TextStyle(color: Colors.white)),
              )
            ],
          ),
        ),
      ),
    );
  }
}
```

#### 6. `lib/main.dart` (Punto de Entrada y Configuración General)
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart'; // Archivo generado por FlutterFire
import 'screens/home_screen.dart';

void main() async {
  // Asegura que los bindings de Flutter estén inicializados antes de Firebase
  WidgetsFlutterBinding.ensureInitialized();
  
  // Inicializa Firebase usando las opciones de tu plataforma
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  
  runApp(const ConstruccionApp());
}

class ConstruccionApp extends StatelessWidget {
  const ConstruccionApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Proyecto Construcción',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        primarySwatch: Colors.orange,
        visualDensity: VisualDensity.adaptivePlatformDensity,
      ),
      home: const HomeScreen(),
    );
  }
}
```

---

### Fase 5: Pruebas de Verificación de Herramientas

Con el código ya implementado, procedemos a probar el funcionamiento en el entorno.

1.  **Ejecutar el Emulador o Dispositivo Conectado:**
    Si estás en VS Code o Antigravity, selecciona tu emulador (Android o iOS) o dispositivo físico.
2.  **Correr la Aplicación:**
    Ejecuta el siguiente comando en la terminal:
    ```bash
    flutter run
    ```
3.  **Verificación Funcional:**
    * La app debe abrir mostrando el **Inicio** con un ícono de construcción.
    * Al hacer clic en "Gestionar Empleados", debe llevarte a una lista vacía (si Firestore está en blanco).
    * Prueba el botón flotante (+) para **Crear** un nuevo empleado.
    * Asegúrate de que aparece en la lista (**Leer**).
    * Usa el ícono de lápiz para **Actualizar** su puesto o salario.
    * Usa el ícono de basura para **Borrar** al empleado.
    * Ve a tu Consola de Firebase -> Firestore Database en el navegador y comprueba que la colección `empleados` recibe los cambios en tiempo real.
