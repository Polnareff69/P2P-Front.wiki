# 1. Generalidades del Proyecto

--- 

## 1.1 Descripción del Problema y su Solución Software

En el entorno universitario, los estudiantes frecuentemente enfrentan dificultades para comprar y vender productos o servicios de manera segura y eficiente dentro de su comunidad. Actualmente, las plataformas existentes no están diseñadas específicamente para el contexto estudiantil, lo que dificulta la visibilidad de negocios emergentes y la interacción entre los estudiantes emprendedores.

**Solución:**  
Para abordar esta problemática, *U-Market* propone una **aplicación multiplataforma** que ofrece un **mercado digital exclusivo para estudiantes universitarios**. Esta plataforma permite **comprar y vender productos y servicios, participar en subastas, localizar vendedores cercanos mediante geolocalización y generar confianza a través de interacciones sociales y transacciones seguras**.

Este acuerdo entre las partes define la dirección del desarrollo del software y el compromiso del equipo con la entrega de una solución innovadora, segura y eficiente.

---

## 1.2 Personas y Roles del Proyecto

| Nombre                   | Rol                                   | Contacto |
|--------------------------|--------------------------------------|-----------------------------|
| *Juan José Muñoz*        | Arquitecto de Software, Desarrollador Backend | [jjmunoz@eafit.edu.co](mailto:jjmunoz@eafit.edu.co) |
| *Alejandro Arango*       | Desarrollador Full-Stack | [aarango@eafit.edu.co](mailto:aarango@eafit.edu.co) |
| *Sebastián Granda*       | Desarrollador Frontend | [sgranda@eafit.edu.co](mailto:sgranda@eafit.edu.co) |
| *Juan José Villa*        | Tester, Desarrollador Backend | [jjvilla@eafit.edu.co](mailto:jjvilla@eafit.edu.co) |

---

## 1.3 Público Objetivo y Contexto

### Público Objetivo  

El sistema *U-Market* está diseñado para estudiantes universitarios que buscan un espacio seguro y exclusivo para **comprar y vender productos y servicios dentro de su comunidad académica**. Los principales actores que interactuarán con la plataforma son:

1. **Estudiantes Compradores**  
   - Usuarios que buscan adquirir productos o servicios dentro del ecosistema universitario.  
   - Pueden realizar compras directas, participar en subastas y contactar vendedores.  

2. **Estudiantes Vendedores / Emprendedores**  
   - Estudiantes que desean comercializar productos o servicios.  
   - Tienen acceso a perfiles personalizados, funciones de venta, subastas y herramientas para interactuar con la comunidad.  

3. **Administradores de la Plataforma**  
   - Encargados de la moderación y seguridad del sistema.  
   - Gestionan reportes de usuarios y verifican transacciones sospechosas.  

4. **Universidad (Facultades y Bienestar Universitario)**  
   - Podría interactuar como entidad supervisora en futuras expansiones del sistema.  
   - Puede facilitar eventos, apoyar iniciativas de emprendimiento y regular ciertas actividades comerciales.  


### Contexto del Sistema  

*U-Market* se integra en el ecosistema universitario mediante el uso de **dispositivos móviles** y, en el futuro, una **plataforma web**.  

- **Hardware Interactuante**  
  - Smartphones Android y iOS (App Móvil).  
  - Computadoras y Tablets (futuro soporte en Web).  
  - Servidores Cloud para procesamiento de datos y almacenamiento seguro.  

- **Software Interactuante**  
  - **Frontend:** Aplicación móvil desarrollada en Flutter.  
  - **Backend:** API basada en FastAPI para gestionar datos y transacciones.  
  - **Base de Datos:** PostgreSQL para almacenamiento de información de productos, usuarios y transacciones.  
  - **Servicios de Geolocalización:** Google Maps API para ubicación de vendedores.  
  - **Pasarelas de Pago (futuro):** Integración con plataformas de pago seguras.  

![image](https://github.com/user-attachments/assets/32671c4a-6a27-4ad0-a6b2-9a6125bd390c)

---

## 1.4 Descripción del Proceso de Interacción

### Estudiante Comprador  
**Flujo de interacción:**  
1. **Registro / Inicio de sesión** en la plataforma.  
2. Explora productos y servicios en el **marketplace**.  
3. Usa **filtros y búsqueda** para encontrar artículos específicos.  
4. **Consulta detalles del producto**, revisa precio, vendedor y reseñas.  
5. Puede:  
   - **Comprar directamente** y proceder al pago.  
   - **Participar en una subasta** (si aplica).  
   - **Contactar al vendedor** mediante chat.  
6. Confirma la compra y selecciona el método de pago (futuro).  
7. Recibe información sobre el punto de entrega.  
8. **Califica la transacción** y deja una reseña del vendedor.  


### Estudiante Vendedor / Emprendedor  
**Flujo de interacción:**  
1. **Registro / Inicio de sesión** en la plataforma.  
2. Configura su **perfil de vendedor** con información y productos.  
3. Publica un producto/servicio con:  
   - Nombre, descripción, precio.  
   - Fotos y condiciones de venta.  
   - Opcional: activar **subasta** o geolocalización.  
4. Recibe notificaciones de interés o preguntas de compradores.  
5. Puede:  
   - **Negociar con el comprador**.  
   - **Aceptar oferta y proceder con la venta**.  
6. Indica punto de entrega y concreta la transacción.  
7. **Recibe calificaciones y reseñas** para mejorar su reputación.  


### Administrador del Sistema  
**Flujo de interacción:**  
1. **Accede al panel de administración** con credenciales.  
2. Supervisa **transacciones y actividad de usuarios**.  
3. Gestiona:  
   - **Reportes de usuarios o productos sospechosos**.  
   - **Solicitudes de verificación de identidad** (si aplica).  
   - **Políticas de seguridad y términos de uso**.  
4. Puede suspender usuarios o eliminar productos no permitidos.  
5. Supervisa métricas de uso y envía reportes de actividad.  

---

## 1.5 Glosario de Términos

### A  
**Administrador del Sistema**: Usuario con privilegios para supervisar, gestionar reportes y mantener la seguridad del sistema.  

**API (Application Programming Interface)**: Conjunto de definiciones y protocolos que permiten la comunicación entre software.  

### B  
**Backend**: Parte del software que gestiona la lógica del sistema, procesamiento de datos y conexión con la base de datos.  

**Base de Datos**: Sistema de almacenamiento donde se guardan los productos, usuarios y transacciones de la plataforma.  

### C  
**Comprador**: Usuario que interactúa en la plataforma para adquirir productos o servicios publicados por vendedores.  

### F  
**Frontend**: Interfaz de usuario con la que los compradores y vendedores interactúan en la aplicación móvil o web.  

### G  
**Geolocalización**: Sistema que permite ubicar la ubicación de vendedores y compradores dentro del campus.  

### M  
**Marketplace**: Espacio digital donde se publican y comercializan productos o servicios entre los usuarios.  

### P  
**Pasarela de Pago**: Servicio que facilita transacciones electrónicas seguras entre compradores y vendedores.  

### S  
**Scrum Master**: Miembro del equipo encargado de facilitar la metodología ágil, eliminando bloqueos y asegurando el cumplimiento del proceso de desarrollo.  

**Subasta**: Modalidad de venta donde los compradores realizan ofertas y el producto se vende al mejor postor.  

### U  
**U-Market**: Plataforma de comercio electrónico diseñada para estudiantes universitarios con el fin de facilitar la compra y venta de productos y servicios.  

**Usuario**: Persona que interactúa con la plataforma, ya sea como comprador, vendedor o administrador.  

### V  
**Vendedor**: Usuario que publica productos o servicios en la plataforma con el objetivo de comercializarlos.  

---

# 2. Determinación de necesidades

---

## 2.1 Determinación de necesidades

La determinación de necesidades de *U-Market* se enfoca en ofrecer una solución efectiva y segura para facilitar la compra y venta de productos y servicios entre estudiantes universitarios. El sistema debe ser capaz de abordar las siguientes necesidades clave:

1. **Seguridad y confianza en las transacciones:**  
   Los estudiantes necesitan una plataforma en la que puedan confiar para realizar transacciones de compra y venta de manera segura. Esto implica un sistema de autenticación robusto y la implementación de mecanismos de seguridad para proteger la información personal y financiera.

2. **Accesibilidad y facilidad de uso:**  
   La plataforma debe ser fácil de usar y accesible para todos los estudiantes, independientemente de su nivel de experiencia tecnológica. Esto incluye una interfaz de usuario intuitiva, funcionalidades claras y opciones de navegación simples tanto en dispositivos móviles como en plataformas web.

3. **Geolocalización de productos y vendedores:**  
   Los estudiantes requieren una herramienta que les permita localizar vendedores cercanos dentro del campus o área universitaria. La integración con geolocalización es esencial para facilitar la interacción entre compradores y vendedores, permitiendo transacciones locales rápidas y eficientes.

4. **Sistema de subastas:**  
   Los estudiantes interesados en obtener productos a precios competitivos deben poder participar en subastas dentro de la plataforma. Este sistema debe ser sencillo, transparente y permitir a los usuarios realizar ofertas en tiempo real.

5. **Interacción social y reputación:**  
   Los estudiantes necesitan poder calificar a los vendedores y compradores para generar confianza dentro de la comunidad. La capacidad de dejar reseñas, seguir a vendedores favoritos y recibir retroalimentación es crucial para fomentar un entorno seguro y confiable.

6. **Soporte para emprendedores:**  
   Los estudiantes emprendedores requieren herramientas específicas que les permitan gestionar su inventario, establecer precios y condiciones de venta, y interactuar con los compradores de manera eficaz. Además, deben poder destacar sus productos dentro del mercado, gestionar subastas y recibir notificaciones de interés.

7. **Soporte para pagos seguros:**  
   La plataforma debe integrar métodos de pago seguros que protejan tanto a los compradores como a los vendedores, garantizando transacciones sin riesgos y procesos de pago fáciles y rápidos.

8. **Moderación y control por parte de administradores:**  
   Los administradores de la plataforma deben contar con herramientas que les permitan moderar el contenido, gestionar reportes de usuarios, eliminar productos no permitidos y supervisar el comportamiento general de la plataforma para mantener un ambiente seguro.

La solución propuesta por *U-Market* está diseñada para satisfacer estas necesidades de manera eficiente, garantizando una experiencia de usuario optimizada y un entorno seguro para la compra y venta de productos dentro de la comunidad universitaria.

## 2.2 Exploración de Antecedentes y Aplicaciones Similares

En esta sección se identifican aplicaciones existentes con funcionalidades similares a *U-Market*. Se presentan sus características principales, enlaces de acceso y factores diferenciales en comparación con la solución propuesta.

### **Facebook Marketplace**  

![image](https://github.com/user-attachments/assets/b6e7f5a6-a6e9-4206-a7ac-8d71f86b84fa)

- **URL:** [https://www.facebook.com/marketplace/](https://www.facebook.com/marketplace/)  
- **Descripción:**  
  Facebook Marketplace es una plataforma dentro de Facebook que permite a los usuarios comprar y vender productos en su comunidad local. Ofrece herramientas de búsqueda, filtrado de productos y contacto directo con vendedores.  
- **Diferenciación con U-Market:**  
  - No está enfocado exclusivamente en la comunidad universitaria.  
  - No cuenta con un sistema de subastas dentro de su plataforma.  
  - No integra geolocalización específica para campus universitarios.  
  - La seguridad y autenticación no están adaptadas a un entorno académico.  

---

### **Mercado Libre**  

![image](https://github.com/user-attachments/assets/a6b08646-5004-43f2-be67-b23773bfa02e)

- **URL:** [https://www.mercadolibre.com/](https://www.mercadolibre.com/)  
- **Descripción:**  
  Plataforma de comercio electrónico líder en América Latina que permite a individuos y empresas vender productos con opciones de pago y envío integrados.  
- **Diferenciación con U-Market:**  
  - Mercado Libre está diseñado para un público amplio, no limitado a estudiantes.  
  - Incluye pasarelas de pago y sistemas de logística avanzados, mientras que U-Market se centra en transacciones locales entre estudiantes.  
  - No cuenta con funciones sociales como seguir vendedores o calificar negocios en el contexto de un ecosistema universitario.  

---

### **Wallapop**  

![image](https://github.com/user-attachments/assets/418b1e84-78bc-482e-bcea-33c85ff309d2)

- **URL:** [https://es.wallapop.com/](https://es.wallapop.com/)  
- **Descripción:**  
  Wallapop es una plataforma de compraventa de segunda mano que permite a los usuarios publicar productos y contactar directamente con compradores en su área geográfica.  
- **Diferenciación con U-Market:**  
  - U-Market está diseñado exclusivamente para estudiantes universitarios, lo que crea un entorno más seguro.  
  - U-Market incluirá un sistema de subastas, algo que Wallapop no ofrece.  
  - La integración con servicios de la universidad permite una experiencia más adaptada al campus.  

---

# 3. User Story Mapping y backlog de producto

---

## 3.1 Story mapping

![image](https://github.com/user-attachments/assets/4d1c68b3-3eb3-4a7b-a816-be407add7989)

[Story Mapping - Figma](https://www.figma.com/board/jMH71bErokGh4AiLZ7jfVo/Diagrams?node-id=0-1&t=QmWuir1EytxVS5e5-1)

---

## 3.2 Backlog de producto

![image](https://github.com/user-attachments/assets/3562a1f2-e791-430f-a2fe-62b8ba902f0f)

[Backlog - GitHub](https://github.com/users/osozzz/projects/6)

---

# 4. Sprint Backlog

El **Sprint Backlog** está documentado dentro del **README** del backlog, donde se detallan las historias de usuario planificadas para cada sprint.

[Backlog - GitHub](https://github.com/users/osozzz/projects/6)

---

# 5. Prototipos / Mockups

[Prototipo - Figma](https://www.figma.com/design/ceRoH1ZIWj8GMGDq7xXrgd/Mockups?node-id=0-1&t=ykQD8csg3hPfz50m-1)

---