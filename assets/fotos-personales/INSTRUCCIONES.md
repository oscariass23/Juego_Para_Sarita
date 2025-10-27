# 📸 INSTRUCCIONES PARA AGREGAR TUS FOTOS PERSONALES

## 🎯 ¿Qué hacer?

### 1. **Preparar tus fotos:**
- Formato: JPG, PNG o GIF
- Tamaño recomendado: máximo 500x500 píxeles
- Nombre: foto1.jpg, foto2.jpg, foto3.jpg, etc.

### 2. **Colocar las fotos:**
- Guarda tus fotos en esta carpeta: `assets/fotos-personales/`
- Nombra las fotos como: foto1.jpg, foto2.jpg, foto3.jpg, etc.

### 3. **Editar el código:**
- Abre el archivo `index.html`
- Busca las líneas que dicen `const leftImages` y `const rightImages`
- Cambia las rutas por las de tus fotos

## 📝 Ejemplo:

**ANTES:**
```javascript
const leftImages = [
    'assets/fotos-personales/foto1.jpg',    // ← Cambia por tu foto
    'assets/fotos-personales/foto2.jpg',    // ← Cambia por tu foto
    'assets/fotos-personales/foto3.jpg',    // ← Cambia por tu foto
    'assets/kitty-walk-sprites.gif',
    'assets/corazon.gif'
];
```

**DESPUÉS (con tus fotos):**
```javascript
const leftImages = [
    'assets/fotos-personales/mi-foto-favorita.jpg',
    'assets/fotos-personales/foto-con-amigos.jpg',
    'assets/fotos-personales/vacaciones.jpg',
    'assets/kitty-walk-sprites.gif',
    'assets/corazon.gif'
];
```

## 🎨 Consejos:

- **Mejor calidad**: Usa fotos cuadradas o casi cuadradas
- **Tamaño**: No muy grandes (máximo 500x500px)
- **Cantidad**: Puedes agregar tantas fotos como quieras
- **Rotación**: Las fotos cambian cada 4-5 segundos automáticamente

## 🚀 ¡Listo!

Una vez que agregues tus fotos y edites el código, verás tus fotos personales rotando en la pantalla de inicio con efectos neon súper cool.

¡Disfruta tu juego personalizado! 🎮✨
