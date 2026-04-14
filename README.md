# Learning Shadcn

Guía base para entender qué es `shadcn/ui`, cómo implementarlo y cómo trabajar con él de forma mantenible.

## ¿Qué es `shadcn/ui`?

`shadcn/ui` no es una librería tradicional de componentes instalada como una dependencia cerrada.  
Es un sistema de componentes reutilizables que se incorpora directamente al código de tu proyecto.

Su enfoque se basa en:

- componentes accesibles construidos sobre `Radix UI`
- estilos con `Tailwind CSS`
- código editable dentro de tu propia aplicación
- personalización real sin depender de una caja negra externa

En la práctica, cuando agregas un componente de `shadcn/ui`, el código se copia a tu proyecto para que lo puedas modificar según tus necesidades.

## ¿Por qué usarlo?

`shadcn/ui` es popular porque combina velocidad de implementación con control técnico.

Ventajas principales:

- no dependes de un paquete visual rígido
- puedes adaptar cada componente a tu diseño y reglas del negocio
- mantiene una buena base de accesibilidad
- encaja bien con proyectos en `Next.js`, `Vite`, `React` y `Tailwind CSS`
- facilita construir un design system propio a partir de piezas ya resueltas

## ¿Cuándo conviene usarlo?

Es una buena opción si quieres:

- construir una UI moderna sin empezar todos los componentes desde cero
- mantener control total sobre el código fuente de los componentes
- tener una base consistente para formularios, diálogos, tablas, menús y layouts
- evolucionar hacia un design system propio

Puede no ser la mejor opción si:

- necesitas una librería completamente plug-and-play con cero personalización
- tu equipo no quiere mantener componentes en el repositorio
- no usas `Tailwind CSS` ni quieres adoptarlo

## Stack habitual

El stack más común con `shadcn/ui` es:

- `React`
- `Tailwind CSS`
- `Radix UI`
- `clsx` o utilidades de composición de clases
- `tailwind-merge`
- `lucide-react` para íconos

## Requisitos previos

Antes de implementarlo, normalmente necesitas:

- `Node.js` instalado
- un proyecto con `React` o `Next.js`
- `Tailwind CSS` configurado
- `TypeScript` recomendado

## Cómo implementarlo

### 1. Crear el proyecto

Puedes partir de un proyecto con `Next.js` o `Vite`.

Ejemplo con `Next.js`:

```bash
npx create-next-app@latest my-app
cd my-app
```

Ejemplo con `Vite`:

```bash
npm create vite@latest my-app
cd my-app
```

### 2. Configurar Tailwind CSS

Si tu plantilla no lo trae listo, instala y configura `Tailwind CSS` primero.

### 3. Inicializar `shadcn/ui`

Una vez el proyecto esté listo, ejecuta:

```bash
npx shadcn@latest init
```

Durante la inicialización, la CLI suele preguntarte:

- framework o entorno
- ubicación de componentes
- archivo de estilos globales
- alias de importación
- configuración base de colores

Esto genera la estructura mínima necesaria para empezar.

### 4. Agregar componentes

Después de inicializar, puedes agregar componentes según lo que necesites.

Ejemplo:

```bash
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add dialog
```

Los componentes se agregan a tu proyecto, normalmente en una carpeta similar a:

```text
components/ui
```

### 5. Usarlos en tu aplicación

Ejemplo simple:

```tsx
import { Button } from "@/components/ui/button";

export function Example() {
  return <Button>Guardar cambios</Button>;
}
```

## Estructura típica

Una estructura frecuente en proyectos con `shadcn/ui` es:

```text
src/
  app/ o pages/
  components/
    ui/
    shared/
  lib/
    utils.ts
```

Donde:

- `components/ui` contiene los componentes base de `shadcn/ui`
- `components/shared` contiene componentes compuestos del dominio
- `lib/utils.ts` suele contener la utilidad `cn(...)` para combinar clases

## Personalización

Una de las mayores ventajas de `shadcn/ui` es que puedes personalizarlo profundamente.

Los niveles de personalización más comunes son:

- tokens de color en `globals.css` o variables CSS
- tipografía
- bordes, radios y sombras
- variantes de componentes
- composición de componentes más complejos

Ejemplo: un botón puede empezar siendo el componente base y luego extenderse con variantes propias del negocio.

## Patrón recomendado de uso

Conviene separar responsabilidades:

- usa `components/ui` para primitivas reutilizables
- crea componentes de negocio encima de esas primitivas
- evita meter lógica de dominio compleja dentro de los componentes base

Ejemplo:

- `Button`, `Dialog`, `Input` como base
- `CreateUserForm`, `ApproveEnrollmentDialog`, `PaymentSummaryCard` como componentes de negocio

Eso mantiene una arquitectura más clara y evita acoplar lo visual con reglas funcionales.

## Buenas prácticas

- no modifiques todos los componentes sin una convención visual clara
- define tokens y variables antes de personalizar masivamente
- usa los componentes base como cimientos, no como destino final
- documenta los patrones que el equipo decide adoptar
- mantén separados los componentes genéricos y los componentes del dominio
- revisa accesibilidad cuando agregues lógica propia
- evita copiar variantes innecesarias si puedes componer componentes

## Errores comunes

- tratar `shadcn/ui` como si fuera una librería cerrada
- mezclar lógica de negocio dentro de componentes UI base
- no mantener consistencia entre colores, spacing y tipografía
- agregar componentes por moda y no por necesidad real
- personalizar sin una convención de diseño mínima

## Ejemplo de flujo de trabajo real

Un flujo razonable para usar `shadcn/ui` en un proyecto sería:

1. definir el stack base con `React` o `Next.js`
2. configurar `Tailwind CSS`
3. inicializar `shadcn/ui`
4. agregar solo los componentes necesarios
5. personalizar tokens visuales
6. construir componentes de negocio sobre la base UI
7. documentar convenciones del equipo

## ¿`shadcn/ui` reemplaza un design system?

No exactamente.

`shadcn/ui` es una excelente base para construir un design system, pero no reemplaza por sí solo:

- decisiones de branding
- reglas de negocio
- convenciones de interacción del producto
- documentación interna del equipo

Lo correcto es verlo como una base técnica aceleradora.

## Conclusión

`shadcn/ui` es una forma práctica y moderna de construir interfaces reutilizables con buen control técnico.  
Su valor principal no está solo en los componentes que trae, sino en que te permite adueñarte del código y evolucionarlo según las necesidades reales del producto.

Si se usa bien, ayuda a construir una UI consistente, mantenible y alineada con un design system propio.
