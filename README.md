# 🧮 Calculadora Simple

## Descripción General

Esta es una calculadora web simple y elegante desarrollada con HTML5, CSS3 y JavaScript vanilla. Permite realizar las cuatro operaciones aritméticas básicas (suma, resta, multiplicación y división) con actualización en tiempo real de los resultados. La interfaz es completamente responsive y cuenta con un diseño moderno y atractivo.

## Características Principales

### Interfaz de Usuario
- **Diseño moderno**: Fondo degradado en tonos púrpura (#667eea a #764ba2)
- **Contenedor blanco**: Tarjeta con bordes redondeados y sombra pronunciada
- **Diseño responsive**: Se adapta perfectamente a móviles, tablets y escritorio
- **Animaciones suaves**: Transiciones en los estados de focus de los inputs

### Funcionalidades

**Operaciones Soportadas**
- ✅ Suma (+)
- ✅ Resta (-)
- ✅ Multiplicación (×)
- ✅ División (÷)

**Características Especiales**
- Cálculo en tiempo real (sin necesidad de botón "Calcular")
- Soporte para números decimales (atributo `step="any"`)
- Validación de división por cero
- Campo de resultado no editable
- Limpieza automática de resultados cuando faltan datos

## Estructura del HTML

### Campos del Formulario

**1. Primer Número**
- Tipo: `number`
- ID: `numero1`
- Placeholder: "Ingresa un número"
- Permite decimales

**2. Segundo Número**
- Tipo: `number`
- ID: `numero2`
- Placeholder: "Ingresa un número"
- Permite decimales

**3. Operación**
- Tipo: `select` (dropdown)
- ID: `operacion`
- Opciones:
  - Selecciona una operación (opción por defecto vacía)
  - Suma (+)
  - Resta (-)
  - Multiplicación (×)
  - División (÷)

**4. Resultado**
- Tipo: `text`
- ID: `resultado`
- Atributo: `readonly` (no editable por el usuario)
- Placeholder: "El resultado aparecerá aquí"
- Estilo destacado con fondo gris claro y texto en color púrpura

## Estilos CSS

### Reset y Base
```css
* { box-sizing: border-box; }
```
- Asegura que padding y border se incluyan en el tamaño total de los elementos

### Layout Principal
- **Body**: Flexbox centrado vertical y horizontalmente
- **Altura mínima**: 100vh (ocupa toda la pantalla)
- **Padding**: 15px para evitar que el contenido toque los bordes en móviles
- **Fondo**: Gradiente diagonal de 135°

### Contenedor de Calculadora
- **Fondo**: Blanco
- **Padding**: 30px
- **Border-radius**: 15px (esquinas muy redondeadas)
- **Sombra**: `0 10px 30px rgba(0, 0, 0, 0.3)` (sombra profunda)
- **Ancho máximo**: 400px
- **Ancho responsivo**: 100% en pantallas pequeñas

### Campos de Entrada
- **Border**: 2px sólido gris claro (#ddd)
- **Padding**: 10px
- **Border-radius**: 5px
- **Transición**: Color del borde con 0.3s de duración
- **Estado focus**: Borde cambia a color púrpura (#667eea)
- **Sin outline**: Se elimina el outline por defecto del navegador

### Campo de Resultado
- **Fondo**: Gris claro (#f0f0f0)
- **Fuente**: Negrita
- **Color**: Púrpura (#667eea)
- **Tamaño**: 18px
- Destaca visualmente del resto de inputs

## Responsive Design

### Media Query 1: Pantallas pequeñas (max-width: 480px)
**Ajustes aplicados:**
- Padding del body reducido a 10px
- Padding de la calculadora reducido a 20px
- Título (h2) reducido a 22px
- Inputs y select reducidos a 14px
- Padding de inputs reducido a 8px
- Margen entre campos reducido a 15px

### Media Query 2: Pantallas muy pequeñas (max-width: 320px)
**Ajustes aplicados:**
- Padding de la calculadora reducido a 15px
- Título reducido a 20px
- Labels con tamaño de fuente 14px

**Breakpoints estratégicos:**
- ≥ 481px: Diseño completo (desktop/tablet)
- 321px - 480px: Diseño compacto (móviles estándar)
- ≤ 320px: Diseño ultra compacto (móviles pequeños)

## Lógica JavaScript

### Referencias al DOM
```javascript
const num1 = document.getElementById('numero1');
const num2 = document.getElementById('numero2');
const operacion = document.getElementById('operacion');
const resultado = document.getElementById('resultado');
```

### Función Principal: `calcular()`

**Flujo de ejecución:**

1. **Obtención de valores**
   - Convierte los valores de input a números con `parseFloat()`
   - Obtiene la operación seleccionada

2. **Validación de entrada**
   - Verifica que ambos números sean válidos con `isNaN()`
   - Si no son válidos → limpia el resultado y termina
   - Verifica que se haya seleccionado una operación
   - Si no hay operación → limpia el resultado y termina

3. **Ejecución de operación**
   - Utiliza `switch` para determinar la operación
   - **Suma**: `valor1 + valor2`
   - **Resta**: `valor1 - valor2`
   - **Multiplicación**: `valor1 * valor2`
   - **División**: 
     - Valida división por cero
     - Si `valor2 === 0` → muestra "Error: División por cero"
     - Si es válida → `valor1 / valor2`

4. **Actualización del resultado**
   - Asigna el resultado calculado al campo de resultado

### Event Listeners

**Actualización en tiempo real:**
- `num1.addEventListener('input', calcular)` → Calcula al escribir en primer número
- `num2.addEventListener('input', calcular)` → Calcula al escribir en segundo número
- `operacion.addEventListener('change', calcular)` → Calcula al cambiar la operación

**Comportamiento:**
- Cada cambio en cualquier campo activa inmediatamente la función `calcular()`
- No requiere botón de "Calcular" ni presionar Enter
- Feedback instantáneo al usuario

## Validaciones Implementadas

### 1. Validación de Números
```javascript
if (isNaN(valor1) || isNaN(valor2)) {
    resultado.value = '';
    return;
}
```
- Verifica que ambos inputs contengan números válidos
- Si alguno no es válido, limpia el resultado

### 2. Validación de Operación
```javascript
if (!op) {
    resultado.value = '';
    return;
}
```
- Verifica que se haya seleccionado una operación
- Previene errores si el usuario solo ingresa números

### 3. Validación de División por Cero
```javascript
if (valor2 === 0) {
    resultado.value = 'Error: División por cero';
    return;
}
```
- Caso especial para división
- Muestra mensaje de error descriptivo
- Previene resultados `Infinity`

## Experiencia de Usuario

### Ventajas UX
1. **Retroalimentación inmediata**: Los resultados se actualizan mientras escribes
2. **Mensajes claros**: Error específico para división por cero
3. **Limpieza automática**: El resultado se borra si falta información
4. **Sin fricción**: No hay botones que presionar
5. **Visual claro**: El campo de resultado se distingue visualmente
6. **Accesibilidad**: Labels asociados correctamente con inputs
7. **Responsive**: Funciona perfectamente en cualquier dispositivo

### Mejoras de Accesibilidad
- Labels descriptivos para cada campo
- Placeholders informativos
- Contraste adecuado de colores
- Tamaños de fuente legibles
- Estados de focus visibles

## Casos de Uso

### Ejemplos de Uso

**Suma**
- Número 1: 5
- Número 2: 3
- Operación: Suma (+)
- Resultado: 8

**División**
- Número 1: 10
- Número 2: 2
- Operación: División (÷)
- Resultado: 5

**División por cero**
- Número 1: 5
- Número 2: 0
- Operación: División (÷)
- Resultado: "Error: División por cero"

**Números decimales**
- Número 1: 3.5
- Número 2: 2.5
- Operación: Multiplicación (×)
- Resultado: 8.75

## Tecnologías Utilizadas

- **HTML5**: Estructura semántica y tipos de input modernos
- **CSS3**: Estilos avanzados con gradientes, sombras y responsive design
- **JavaScript (ES6)**: Lógica de cálculo con const, arrow functions implícitas en eventos

## Ventajas del Diseño

### Simplicidad
- Sin dependencias externas (ni frameworks ni librerías)
- Código ligero y fácil de mantener
- Carga instantánea

### Mantenibilidad
- Código bien estructurado y comentado
- Separación clara entre HTML, CSS y JS
- Variables con nombres descriptivos

### Performance
- Cálculos instantáneos
- Sin llamadas a servidores
- Funciona completamente offline

## Posibles Mejoras Futuras

### Funcionalidades
- **Historial de cálculos**: Guardar operaciones realizadas
- **Más operaciones**: Potencia, raíz cuadrada, porcentaje
- **Teclado virtual**: Botones numéricos adicionales
- **Atajos de teclado**: Enter para copiar resultado
- **Memoria**: Funciones M+, M-, MR, MC
- **Modo científico**: Funciones trigonométricas, logaritmos

### Mejoras UX
- **Animación del resultado**: Fade in al actualizar
- **Sonidos**: Feedback auditivo opcional
- **Temas**: Modo oscuro/claro
- **Formato de números**: Separador de miles, límite de decimales
- **Copiar resultado**: Botón para copiar al portapapeles
- **Cambio de idioma**: Internacionalización

### Validaciones Adicionales
- **Límite de dígitos**: Prevenir overflow
- **Redondeo**: Configuración de decimales a mostrar
- **Notación científica**: Para números muy grandes/pequeños

### Persistencia
- **LocalStorage**: Guardar último cálculo
- **URL params**: Compartir cálculos via link

## Conclusión

Esta calculadora es una herramienta simple pero efectiva que demuestra:
- Buenas prácticas de desarrollo web
- Diseño responsive
- Validación de datos
- Interactividad en tiempo real
- UX intuitiva

Es perfecta como proyecto educativo o como base para una calculadora más compleja.

## Tareas Pendientes

- [ ] Implementar historial de cálculos con LocalStorage
- [ ] Añadir más operaciones matemáticas (potencia, raíz cuadrada, porcentaje)
- [ ] Crear teclado virtual numérico
- [ ] Implementar modo oscuro
- [ ] Añadir funciones de memoria (M+, M-, MR, MC)
- [ ] Incluir atajos de teclado
- [ ] Añadir botón para copiar resultado al portapapeles
- [ ] Implementar formato de números con separador de miles
- [ ] Crear modo científico con funciones trigonométricas
- [ ] Añadir animaciones al actualizar resultados
- [ ] Implementar límite de decimales configurable
- [ ] Crear tests unitarios para las funciones de cálculo
- [ ] Optimizar para accesibilidad (ARIA labels)
- [ ] Añadir soporte multi-idioma

## Homenaje al Microprocesador 6502

![Microprocesador 6502](https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/MOS_6502AD_4585_top.jpg/800px-MOS_6502AD_4585_top.jpg)

*El legendario MOS Technology 6502, un microprocesador de 8 bits que revolucionó la informática personal en los años 70 y 80. Fue el corazón de sistemas emblemáticos como el Apple II, Commodore 64, Atari 2600 y NES. Su diseño simple pero elegante, similar al de esta calculadora, demostró que la eficiencia y la simplicidad pueden lograr grandes cosas.*
