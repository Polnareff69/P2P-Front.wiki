# 1. Estructura del proyecto:
## 1. Componentes Actuales en tu Diagrama:
**Authentication →** (En Django: django.contrib.auth)

**Account →** (En Django: Modelos de Usuarios)

**Review →** (Modelo específico: Comentarios/Reseñas)

**Publication →** (Modelo específico: Producto/Publicación)

**Auction →** (Modelo específico: Subasta)

## 2. Arquitectura adaptada con Django (MVT):
**Frontend:**

**Templates HTML/CSS/JS** (generados desde vistas)

**Backend**:

**Views.py** (controladores/lógica)

**Models.py** (modelos de base de datos)

**Database:**

**SQLite3** (utilizado por defecto en Django)

El sistema ofrecerá funcionalidades esenciales para facilitar la interacción entre compradores y vendedores, integrando herramientas de seguridad y geolocalización para optimizar las transacciones.  

## **Funcionalidades Incluidas (MVP)**  
Las funcionalidades clave dentro del **Producto Mínimo Viable (PMV)** incluyen:  

### **Sprint 1 - Funcionalidades esenciales**  
- **Registro y autenticación** con correo.  
- **Exploración del marketplace** con visualización de productos.  
- **Publicación de productos y servicios** con detalles e imágenes.  
- **Notificaciones** para vendedores sobre interés en sus productos.  
- **Mensajería interna** para la comunicación entre compradores y vendedores.  
- **Gestión de productos** para que los vendedores administren sus y modifiquen sus publicaciones.  

### **Sprint 2 - Funcionalidades complementarias**  
- **Búsqueda avanzada** con filtros de categoría, precio y ubicación.  
- **Compra directa** de productos con notificación al vendedor.  
- **Selección de puntos de entrega** dentro del campus.  
- **Seguimiento de vendedores favoritos** para recibir actualizaciones.  
- **Calificación y reseñas** en transacciones realizadas.  
- **Reportes de usuarios o publicaciones** por contenido inapropiado.  

## Fuera de Alcance (Futuras Iteraciones)  
Las siguientes funcionalidades no serán parte del MVP, pero podrán considerarse en futuras versiones:  
- **Pasarela de pago integrada** para transacciones electrónicas.  
- **Sistema de logística interno** para entregas automatizadas.  
- **Modulo de subastas** para vendedores que deeen usar esta funcionalidad

---

# 2. Descripción de los Componentes

A continuación, se describen los componentes del sistema *U-Market*, reflejados en el diagrama de componentes. Este sistema está diseñado para conectar estudiantes y emprendedores universitarios, permitiendo la compra, venta y subasta de productos de manera segura.

## **Componentes del Sistema**  

### **Autenticación y Gestión de Cuentas**  
- **Descripción:** Permite el registro, inicio de sesión y actualización de datos de los usuarios.  
- **Funciones:**  
  - Registro con correo.  
  - Inicio de sesión con autenticación segura.  
  - Actualización de datos de usuario.  
- **Interacciones:**  
  - Los estudiantes y emprendedores pueden registrarse e iniciar sesión.  
  - Se almacena la información en la base de datos de usuarios y vendedores.  

### **Publicación y Gestión de Productos**  
- **Descripción:** Permite a los vendedores publicar, administrar y vender productos o servicios en la plataforma.  
- **Funciones:**  
  - Publicación de productos con imágenes y descripción.  
  - Gestión de subastas y participación en pujas.  
  - Visualización de productos en el marketplace.  
- **Interacciones:**  
  - Los emprendedores crean publicaciones y las gestionan.  
  - Los estudiantes pueden explorar, pujar o comprar productos.  

### **Sistema de Reseñas y Comentarios**  
- **Descripción:** Permite a los usuarios calificar y dejar reseñas sobre vendedores y productos.  
- **Funciones:**  
  - Creación de reseñas y comentarios.  
  - Asociación de calificaciones con productos y vendedores.  
- **Interacciones:**  
  - Los compradores pueden dejar reseñas sobre vendedores y productos.  
  - Los vendedores pueden responder a comentarios.  

### **Módulo de Subastas**  
- **Descripción:** Facilita la compra de productos mediante un sistema de pujas en tiempo real.  
- **Funciones:**  
  - Participación en subastas y colocación de ofertas.  
  - Registro de la oferta más alta en tiempo real.  
- **Interacciones:**  
  - Los estudiantes pueden ofertar en subastas activas.  
  - El sistema gestiona el registro de pujas.  

### **Base de Datos**  
- **Descripción:** Almacena información de usuarios, productos, transacciones, subastas y reseñas.  
- **Tecnología:** PostgreSQL.  
- **Interacciones:**  
  - Registra los datos de los usuarios y vendedores.  
  - Almacena las publicaciones y sus detalles.  
  - Guarda las interacciones de compras, subastas y reseñas.  

### **API REST**  
- **Descripción:** Facilita la comunicación entre el frontend y la base de datos a través de endpoints.  
- **Funciones:**  
  - Gestión de autenticación y cuentas.  
  - Consulta y gestión de productos y subastas.  
  - Manejo de comentarios, calificaciones y notificaciones.  
- **Interacciones:**  
  - Los usuarios interactúan con la plataforma a través del frontend.  
  - Las solicitudes se procesan y devuelven datos desde la base de datos.  

## Aspectos Estructurales y Arquitectónicos de la Solución  

### Tipo de Aplicación  
El sistema *U-Market* será una aplicación **web-móvil**, permitiendo a los usuarios interactuar desde dispositivos móviles (Android/iOS) mediante una aplicación desarrollada en **Flutter**, y en el futuro, contar con una versión web.  

### Estilo Arquitectónico  
#### **Arquitectura en Capas**  
- **Justificación:** Se ha elegido una arquitectura en capas para modularizar la aplicación y facilitar su mantenimiento, escalabilidad y reutilización de componentes. Esta arquitectura permite separar la lógica de presentación, negocio y acceso a datos, mejorando la organización del código y la facilidad de pruebas.  
- **Implicaciones:**  
  - Se garantiza un sistema más flexible y mantenible.  
  - Facilita la integración con nuevos módulos o servicios.  
  - Permite la reutilización de código en diferentes componentes de la aplicación.  

#### **Modelo Cliente-Servidor**  
- **Justificación:** La aplicación móvil y el futuro desarrollo web consumirán servicios a través de una **API REST**, lo que permite una comunicación eficiente entre el cliente (frontend) y el servidor (backend).  
- **Implicaciones:**  
  - Separación clara entre frontend y backend.  
  - Mejora la escalabilidad y permite futuras expansiones.  
  - Facilita la integración con otros servicios mediante APIs.  

### Lenguaje de Programación  
- **Frontend:** Dart (Flutter)  
- **Backend:** Python (FastAPI)  
- **Base de Datos:** SQL (PostgreSQL)  

### Aspectos Técnicos  
- **Base de Datos:** PostgreSQL, por su robustez y escalabilidad para gestionar transacciones y relaciones entre usuarios, productos y subastas.  
- **Seguridad:** Implementación de autenticación segura y cifrado de datos sensibles.  
- **Despliegue:** Servidor en la nube para garantizar alta disponibilidad y escalabilidad.

### Frameworks y Herramientas  
- **Frontend:** Flutter (para desarrollo multiplataforma).  
- **Backend:** FastAPI (para alto rendimiento en la API REST).  
- **Base de Datos:** PostgreSQL.  
- **Geolocalización:** Google Maps API.  
 
# 3. System Dimension  

## 1. **Escalabilidad**  
El sistema está diseñado para manejar un crecimiento progresivo en la cantidad de usuarios, productos y transacciones sin afectar su rendimiento.  

### **Escalabilidad Horizontal y Vertical**  
- **Escalabilidad Horizontal:**  
  - Se pueden agregar más instancias de la API REST en la nube para distribuir la carga.  
  - La base de datos se puede dividir en múltiples nodos o aplicar particionamiento de datos.  
  - Uso de balanceadores de carga para distribuir el tráfico.  

- **Escalabilidad Vertical:**  
  - Servidores con mayor capacidad de procesamiento para mejorar el rendimiento.  
  - Optimización de consultas SQL en PostgreSQL para mejorar tiempos de respuesta.  

### **Estrategias de Escalabilidad**  
- Uso de **caching** con Redis para reducir la carga en la base de datos.  
- Optimización del backend con FastAPI, un framework asincrónico y eficiente.  
- Implementación de un sistema de colas para manejar operaciones pesadas en segundo plano.  

---

## 2. **Performance**  
El rendimiento del sistema se asegura a través de buenas prácticas de desarrollo y arquitectura eficiente.  

### **Optimización del Backend**  
- FastAPI permite manejar peticiones concurrentes de manera eficiente.  
- Uso de SQLAlchemy para optimizar consultas a PostgreSQL.  
- Indexación en la base de datos para acelerar búsquedas.  

### **Optimización del Frontend**  
- Flutter proporciona una interfaz optimizada y rápida en dispositivos móviles.  
- Uso de GraphQL o REST con paginación para reducir la cantidad de datos transmitidos.  
- Aplicación de Lazy Loading en la carga de imágenes y productos.  

### **Medición y Monitoreo**  
- Uso de herramientas como **Prometheus y Grafana** para monitorear métricas de rendimiento.  
- Implementación de **logging estructurado** para analizar tiempos de respuesta.  
- Pruebas de carga con **Locust** para identificar cuellos de botella.  

---

## 3. **Adaptabilidad**  
El sistema debe ser flexible y fácil de modificar para futuras mejoras y expansiones.  

### **Modularidad**  
- Arquitectura en capas separando frontend, backend y base de datos.  
- Uso de microservicios en futuras iteraciones para mejorar la independencia de módulos.  

### **Multiplataforma**  
- Aplicación desarrollada en **Flutter** para compatibilidad con Android y iOS.  
- API REST que permitirá la futura integración con una versión web.  

### **Extensibilidad**  
- Se pueden añadir nuevas funcionalidades sin afectar las ya existentes.  
- Facilidad para integrar una **pasarela de pagos** en futuras versiones.  

### **Internacionalización y Personalización**  
- Posibilidad de soporte para múltiples idiomas en futuras versiones.  
- Implementación de configuraciones personalizadas para usuarios.  

# 4. Diagrama de Clase
![image](https://github.com/user-attachments/assets/19b2ca55-9c43-46b1-9147-4c4c8a51dc06)

# 5. Diagrama de Componentes
![image](https://github.com/user-attachments/assets/4e3d766d-0fc6-463f-bee9-a7a454fa30a9)


