# Miapp
Aplicación Android – Calculadora de Consumo Eléctrico

## 1. Descripción del proyecto
Mi proyecto será una aplicación Android que calcule el gasto de electricidad usando las lecturas del medidor.  
La idea es que el usuario ingrese la lectura anterior y la actual, y la app muestre el consumo en kWh y el costo aproximado en pesos.  
El objetivo es ofrecer una herramienta sencilla y accesible para el control del consumo energético en el hogar.

En esta primera etapa se trata de una versión básica, pensada para probar el concepto y validar si tiene aplicación práctica.  
A futuro, la app podría evolucionar hacia una versión más completa, incorporando funciones como la captura de la boleta mediante una foto para extraer automáticamente los datos del usuario, o la presentación de tarifas detalladas que incluyan conceptos como energía, distribución e impuestos.

## 2. Exposición del problema
En Chile y en muchos países de Latinoamérica, los usuarios solo conocen su consumo eléctrico al recibir la boleta mensual.  
Esto dificulta la planificación del presupuesto y limita la posibilidad de tomar decisiones informadas sobre el uso de energía.  

Según el Ministerio de Energía de Chile (2023), gran parte del consumo energético de los hogares se concentra en calefacción, climatización y agua caliente, lo que evidencia la relevancia del sector residencial en la demanda energética nacional y la necesidad de contar con herramientas de monitoreo accesibles.  

La aplicación, en esta versión básica, busca entregar una estimación rápida y confiable del gasto, fomentando la eficiencia energética y el ahorro.  
Considero que podría ser una buena propuesta dado que en Chile fracasó hace algunos años la licitación e implementación de medidores electrónicos, principalmente por la falta de acuerdo sobre quién debía asumir el costo de los equipos.  
Desde entonces, los consumidores siguen recibiendo información desfasada en un mes sobre su consumo, lo que refuerza la necesidad de soluciones alternativas como esta aplicación.

## 3. Plataforma
El proyecto se desarrollará en el entorno **Android Studio**, que es la plataforma oficial para el desarrollo de aplicaciones Android.  
Este entorno integra todas las herramientas necesarias para programar, probar y depurar aplicaciones móviles.  
Dentro de Android Studio se utilizará el lenguaje **Kotlin**, recomendado por Google para nuevas aplicaciones Android, lo que asegura compatibilidad con dispositivos modernos y buenas prácticas de programación (Android Developers, 2019).  
La aplicación podrá ejecutarse tanto en emuladores como en teléfonos físicos, garantizando flexibilidad en las pruebas.

## 4. Interfaz de usuario e interfaz de administrador
La interfaz es un aspecto clave para que la aplicación sea comprensible y fácil de usar.  
Se busca un diseño simple que permita al usuario ingresar datos y obtener resultados sin pasos innecesarios.  

**Usuario:**
- Ingresar lectura anterior y lectura actual del medidor.  
- Presionar un botón para calcular consumo.  
- Visualizar resultado en kWh y en pesos.  

**Administrador (futuro):**
- Configurar tarifa por kWh.  
- Gestionar historial de consumos.  

## 5. Funcionalidad
La funcionalidad define las operaciones básicas que la aplicación debe cumplir para resolver el problema planteado.  

- Ingresar lecturas del medidor.  
- Calcular consumo en kWh mediante la fórmula estándar:  
  `Consumo (kWh) = Lectura actual − Lectura anterior`  
- Multiplicar por tarifa fija (ejemplo: $120/kWh).  
- Mostrar gasto estimado en pantalla.  
- (Opcional) Guardar historial de cálculos para análisis mensual.  

## 6. Diseño
El diseño inicial se plantea como un esquema simple que muestre los elementos esenciales de la aplicación.  
La idea es que la pantalla principal tenga campos de entrada, un botón de cálculo y un área de resultados.  
Este enfoque permite que el usuario entienda de inmediato cómo usar la aplicación, sin necesidad de instrucciones adicionales.  

[![Pantalla principal](https://github.com/aplacesabelle/Miapp/blob/main/imagen1.png)](https://github.com/aplacesabelle/Miapp/blob/main/pantalla.png
)

## Referencias
- Ministerio de Energía de Chile. (2023, junio 29). *Estudio revela que el 73% del consumo energético de los hogares se destina a calefacción, climatización y agua caliente*. Gobierno de Chile. https://energia.gob.cl/noticias/nacional/estudio-revela-que-el-73-del-consumo-energetico-de-los-hogares-se-destina-calefaccionclimatizacion-y-agua-caliente  
- Radio Bío Bío. (2019, junio 20). *Fracaso de la licitación de medidores inteligentes en Chile: controversia por costos y rechazo ciudadano*. BioBioChile. https://www.biobiochile.cl/noticias/nacional/region-del-bio-bio/2019/03/11/bio-bio-asociacion-municipal-rechaza-instalar-medidores-inteligentes-por-falta-de-informacion.shtml  
- Android Developers. (2019). *Enfoque de prioridad de Kotlin en Android*. Google. https://developer.android.com/kotlin/first?hl=es-419&utm_source  




Referencias

Ministerio de Energía de Chile. (2023, junio 29). Estudio revela que el 73% del consumo energético de los hogares se destina a calefacción, climatización y agua caliente. Gobierno de Chile. https://energia.gob.cl/noticias/nacional/estudio-revela-que-el-73-del-consumo-energetico-de-los-hogares-se-destina-calefaccionclimatizacion-y-agua-caliente
Radio Bío Bío. (2019, junio 20). Fracaso de la licitación de medidores inteligentes en Chile: controversia por costos y rechazo ciudadano. BioBioChile. https://www.biobiochile.cl/noticias/nacional/region-del-bio-bio/2019/03/11/bio-bio-asociacion-municipal-rechaza-instalar-medidores-inteligentes-por-falta-de-informacion.shtml
Android Developers. (2019). Enfoque de prioridad de Kotlin en Android. Google. https://developer.android.com/kotlin/first?hl=es-419&utm_source



