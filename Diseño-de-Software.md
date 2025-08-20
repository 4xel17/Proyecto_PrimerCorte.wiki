# 🧩 Diseño de Software

## 🔹 Principios **SOLID** aplicados

### S — Single Responsibility
Cada clase tiene una única responsabilidad:  
- `Inventario` ➝ gestiona stock.  
- `Reporte` ➝ genera reportes.  

### O — Open/Closed
El sistema es extensible sin modificar código existente.  
 
### L — Liskov Substitution
Cliente y Artesano pueden usarse como Usuario sin romper el código.
 

---

## 🔹 Patrones de diseño utilizados

### 🔒 Singleton — *(Inventario)*
- Garantiza que solo exista **una instancia central de inventario**.  
- ✅ **Justificación:** evita duplicidad de información y asegura consistencia en pedidos.  

### 🏗️ Template Method — *(potencial en Usuario)*
- `Usuario` define una **estructura común** para que `Cliente` y `Artesano` hereden comportamientos.  
- ✅ **Justificación:** facilita extender con nuevos tipos de usuarios sin alterar el código base.  
