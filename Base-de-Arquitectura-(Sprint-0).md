# DOCUMENTO BASE DE ARQUITECTURA

**APP Comercio Universitario**

## Revisión:

1.0

| **HISTORIAL DE CAMBIOS** | | | |
|---|---|---|---|
| **Fecha** | **Descripción** | **Realizado por** | **Revisión** |
| 08/05/2025 | Creación del documento | Equipo de desarrollo | 1.0 |

## CONTENIDOS

### 1. **ALCANCE**

El alcance al que queremos llegar es desarrollar una APP móvil que facilite el comercio entre estudiantes universitarios, usando funcionalidades innovadoras como la ubicación en tiempo real, un sistema de subastas y domicilios. Enfocado al público universitario y contará con tres usuarios principales: Estudiantes emprendedores, estudiantes usuarios y administrador, cada uno con sus funcionalidades específicas.

El alcance para nuestro MVP es entregar un sistema de comercio completo con la visualización y creación de catálogos por parte del emprendedor, y un sistema de pedidos y pagos para el usuario. A medida que avancen los sprints agregaremos las funcionalidades complementarias, como el sistema de subastas y la ubicación en tiempo real.

### 2. **DESCRIPCIÓN DE COMPONENTES**

- **Frontend (Flutter)**: Interfaz para usuarios y emprendedores, permite navegar catálogos, registrar productos y realizar pedidos.
- **Backend (FastAPI)**: Gestiona la lógica del negocio, autenticación, control de catálogo, pedidos y localización.
- **Base de datos (PostgreSQL)**: Almacena información de usuarios, productos, órdenes y ubicaciones.
- **Adicionales**: Integración con servicios de geolocalización y (futuros) pasarelas de pago.

#### **Aspectos estructurales y arquitectónicos de la solución**

- **Estilos Arquitectónicos Usados**

| **Tipo Aplicación:** | WEB-Mobile |
|---|---|
| **Estilo Arquitectónico:** | Modelo Vista Controlador (MVC): Utilizaremos este estilo para separar la lógica de negocio de la interfaz de usuario, permitiendo un desarrollo modular y mantenible.<br><br>Cliente-Servidor: Necesario para la comunicación entre la app móvil (cliente) y nuestro backend que gestiona el negocio (servidor).<br><br>Microservicios: Se implementará para funcionalidades específicas como geolocalización y sistema de subastas, permitiendo escalabilidad independiente. |
| **Lenguaje programación** | Frontend: Dart (Flutter)<br>Backend: Python (FastAPI) |
| **Aspectos técnicos** | - Base de datos relacional PostgreSQL<br>- Servicios de geolocalización en tiempo real<br>- Sistema de autenticación JWT<br>- API RESTful |
| **Frameworks** | - Flutter para desarrollo móvil<br>- FastAPI para backend |

- **Vista Lógica - Diagrama de Clases de Diseño**

El diagrama de clases de diseño está disponible en:
https://www.figma.com/board/MriAZGsSw9WTin6UbEBWlI/Diagramas?node-id=0-1&p=f&t=Z5ESHCx5KFZdJzla-0

- **Vista Lógica - Diagrama Entidad-Relación (Modelo de datos o de persistencia)**

El diagrama entidad-relación forma parte de los diagramas generales del sistema y está disponible en el mismo enlace de Figma mencionado anteriormente.

- **Vista física-Modelo de arquitectura (C4, componentes, despliegue)**

El diagrama de componentes del sistema está disponible en:
https://www.figma.com/board/MriAZGsSw9WTin6UbEBWlI/Diagramas?node-id=0-1&p=f&t=Z5ESHCx5KFZdJzla-0

### 3. **DIMENSIÓN DEL SISTEMA**

Se tiene esperado que el desarrollo del MVP se logre entregar el 15 de mayo en el sprint 3. Se usará como prueba piloto la universidad EAFIT y se espera que la mayoría de los estudiantes hagan uso de la APP y que se dé un incremento potencial en su uso.

## Documento base: 


