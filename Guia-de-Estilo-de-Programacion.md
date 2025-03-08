
# 📌 Guía de Estilo de Programación - U-Market  

Este documento define las convenciones de codificación que deben seguirse en el desarrollo de *U-Market* para garantizar legibilidad, mantenibilidad y consistencia en el código.  

## 📌 1. Principios Generales  
- Código limpio y bien documentado.  
- Uso de **camelCase** para nombres de variables y funciones.  
- Uso de **PascalCase** para nombres de clases.  
- Mantener un máximo de **80 caracteres por línea** para mejorar la legibilidad.  
- Indentación con **4 espacios** en lugar de tabulaciones.  
- Comentarios claros en **inglés**, utilizando `#` en Python y `//` en Dart.  

---

## 🏛 2. Estructura del Código  

### **2.1 Nombrado de Variables y Métodos**  
- Usar **camelCase** para variables y métodos.  
- Nombres descriptivos y sin abreviaciones.  
- Evitar prefijos como `temp`, `var`, `data` sin contexto.  

✅ **Ejemplo Correcto:**  
```dart
String userFullName = "John Doe";
int productStock = 25;
```
❌ **Ejemplo Incorrecto:**  
```dart
String usrNm = "John Doe";
int pStock = 25;
```

---

### **2.2 Nombrado de Clases**  
- Usar **PascalCase** para clases.  
- El nombre de la clase debe representar su propósito.  

✅ **Ejemplo Correcto:**  
```dart
class ProductManager {
  void addProduct(String name) {
    // Código aquí
  }
}
```
❌ **Ejemplo Incorrecto:**  
```dart
class product_manager {
  void add_product(String name) {
    // Código aquí
  }
}
```

---

## 🔍 3. Estructura de Condicionales  

### **3.1 If Statements**  
- Siempre usar llaves `{}` incluso en condiciones de una sola línea.  
- Evitar condiciones anidadas innecesarias.  

✅ **Ejemplo Correcto:**  
```dart
if (user.isAuthenticated) {
  showDashboard();
}
```
❌ **Ejemplo Incorrecto:**  
```dart
if (user.isAuthenticated)
  showDashboard();
```

---

### **3.2 Uso de Bucles**  
- Preferir `forEach` en listas en lugar de `for` clásico.  
- Usar `while` solo cuando la condición de salida no sea un rango fijo.  

✅ **Ejemplo Correcto:**  
```dart
productList.forEach((product) {
  print(product.name);
});
```
❌ **Ejemplo Incorrecto:**  
```dart
for (int i = 0; i < productList.length; i++) {
  print(productList[i].name);
}
```

---

## 📦 4. Manejo de Errores y Excepciones  
- Usar `try/catch` para manejar errores en lugar de condicionales anidados.  
- Imprimir mensajes claros para depuración.  

✅ **Ejemplo Correcto:**  
```dart
try {
  fetchProductData();
} catch (e) {
  print("Error fetching product data: $e");
}
```
❌ **Ejemplo Incorrecto:**  
```dart
if (fetchProductData() == null) {
  print("Error");
}
```

---

## 📜 5. Organización del Código  
- Separar el código en archivos y módulos según funcionalidad.  
- Evitar archivos con más de **300 líneas** de código.  
- Mantener una estructura clara con **MVC (Modelo-Vista-Controlador)** en el backend.  

---

## 📝 6. Formato y Documentación  
- Utilizar `///` para documentación de funciones y clases en Dart.  
- Documentar parámetros y retornos de funciones importantes.  

✅ **Ejemplo Correcto:**  
```dart
/// Returns the full name of the user.
/// @param firstName The first name.
/// @param lastName The last name.
/// @return A string with the full name.
String getFullName(String firstName, String lastName) {
  return "$firstName $lastName";
}
```

---


