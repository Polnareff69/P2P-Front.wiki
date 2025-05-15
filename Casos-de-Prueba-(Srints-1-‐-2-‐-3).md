# Caso de Prueba 1: Registro de Usuario Exitoso

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Registro de usuario exitoso                             |
| Objetivo            | Verificar que un nuevo usuario puede registrarse       |
| Entradas            | Nombre: Juan<br>Correo: juan@correo.com<br>Contraseña: 12345678 |
| Pasos               | 1. Ir al formulario de registro<br>2. Ingresar datos<br>3. Hacer clic en "Crear cuenta" |
| Resultado esperado  | Usuario registrado exitosamente y redirigido al dashboard |
| Resultado real      | Usuario registrado correctamente, sesión iniciada      |
| Estado              | ✅ Pasó                                                 |

# Caso de Prueba 2: Creación y Personalización de Empresa

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Creación y personalización de empresa                   |
| Objetivo            | Verificar que un usuario puede crear y personalizar una empresa |
| Entradas            | Nombre: Tienda Nova<br>Descripción: Productos de tecnología y hogar<br>Logo: logo.png |
| Pasos               | 1. Iniciar sesión<br>2. Ir a "Crear empresa"<br>3. Ingresar datos<br>4. Guardar |
| Resultado esperado  | Empresa creada con información personalizada visible    |
| Resultado real      | Empresa creada correctamente, datos guardados           |
| Estado              | ✅ Pasó                                                 |

# Caso de Prueba 3: Personalización del Perfil de Usuario

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Personalización del perfil de usuario                   |
| Objetivo            | Asegurar que el usuario puede editar su información     |
| Entradas            | Foto: foto.jpg<br>Nombre de usuario: juan_nuevo         |
| Pasos               | 1. Iniciar sesión<br>2. Ir a "Mi perfil"<br>3. Cambiar datos<br>4. Guardar |
| Resultado esperado  | Cambios reflejados en el perfil del usuario             |
| Resultado real      | Datos actualizados correctamente                        |
| Estado              | ✅ Pasó                                                 |

# Caso de Prueba 4: Agregar Producto a Catálogo de la Empresa

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Personalización del perfil de usuario                   |
| Objetivo            | Asegurar que el usuario puede editar su información     |
| Entradas            | Foto: foto.jpg<br>Nombre de usuario: juan_nuevo         |
| Pasos               | 1. Iniciar sesión<br>2. Ir a "Mi perfil"<br>3. Cambiar datos<br>4. Guardar |
| Resultado esperado  | Cambios reflejados en el perfil del usuario             |
| Resultado real      | Datos actualizados correctamente                        |
| Estado              | ✅ Pasó                                                 |

# Caso de Prueba 5: Visualización de Catálogo por Parte del Usuario

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Visualización de catálogo de empresa                    |
| Objetivo            | Verificar que el usuario puede ver productos de empresas |
| Entradas            | N/A                                                     |
| Pasos               | 1. Iniciar sesión<br>2. Ir a listado de empresas<br>3. Seleccionar una empresa<br>4. Ver catálogo |
| Resultado esperado  | Se muestra el catálogo con productos disponibles        |
| Resultado real      | Catálogo cargado y visible correctamente                |
| Estado              | ✅ Pasó                                                 |

 ### Caso de Prueba 6: Creación de Subasta Exitosa

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Creación de subasta                                     |
| Objetivo            | Verificar que una empresa puede crear una subasta de un producto |
| Entradas            | Producto: Laptop Dell<br>Precio inicial: 300.00<br>Duración: 3 días |
| Pasos               | 1. Iniciar sesión como empresa<br>2. Ir a "Crear subasta"<br>3. Ingresar detalles<br>4. Publicar |
| Resultado esperado  | Subasta creada y visible en la sección de subastas      |
| Resultado real      | Subasta creada correctamente                            |
| Estado              | ✅ Pasó                                                 |

---

### Caso de Prueba 7: Visualización de Subasta como Usuario

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Visualización de subasta                                |
| Objetivo            | Comprobar que los usuarios pueden ver subastas activas  |
| Entradas            | N/A                                                     |
| Pasos               | 1. Iniciar sesión como usuario<br>2. Ir a "Subastas"<br>3. Ver listado |
| Resultado esperado  | Lista de subastas activas con productos y precios iniciales |
| Resultado real      | Subastas mostradas correctamente                        |
| Estado              | ✅ Pasó                                                 |

### Caso de Prueba 8: Pujar en Subasta Exitosa

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Realizar una puja en subasta                            |
| Objetivo            | Verificar que un usuario puede pujar por un producto en subasta |
| Entradas            | Subasta: Laptop Dell<br>Puja: 350.00                    |
| Pasos               | 1. Iniciar sesión<br>2. Ir a "Subastas"<br>3. Seleccionar subasta<br>4. Ingresar monto<br>5. Confirmar puja |
| Resultado esperado  | Pujador aparece como el mejor postor con el monto ingresado |
| Resultado real      | Pujador actualizado correctamente                       |
| Estado              | ✅ Pasó                                                 |

### Caso de Prueba 9: Rechazo de Pujas Menores al Monto Actual

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Validación de puja inferior                             |
| Objetivo            | Comprobar que no se aceptan pujas menores o iguales al monto actual |
| Entradas            | Subasta: Laptop Dell<br>Puja: 300.00 (igual al actual)  |
| Pasos               | 1. Iniciar sesión<br>2. Ir a "Subastas"<br>3. Seleccionar subasta<br>4. Ingresar monto menor o igual<br>5. Intentar confirmar |
| Resultado esperado  | Mensaje de error indicando que la puja debe ser mayor   |
| Resultado real      | Puja rechazada con mensaje de validación                |
| Estado              | ✅ Pasó                                                 |

### Caso de Prueba 10: Ganador de Subasta Después del Tiempo Límite

| **Campo**           | **Descripción**                                         |
|---------------------|---------------------------------------------------------|
| Caso de prueba      | Determinación de ganador de subasta                     |
| Objetivo            | Verificar que se identifica al ganador una vez finaliza la subasta |
| Entradas            | Subasta: Laptop Dell (tiempo vencido)<br>Mayor puja: 450.00 |
| Pasos               | 1. Esperar a que finalice el tiempo de subasta<br>2. Consultar resultado |
| Resultado esperado  | Usuario con la puja más alta es mostrado como ganador   |
| Resultado real      | Ganador asignado correctamente                          |
| Estado              | ✅ Pasó                                                 |




