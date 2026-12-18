---
marp: true
size: 16:9
math: katex
theme: default
title: Datos censales
paginate: true
---

<style>
    @font-face {
        font-family: "Source Sans 3";
        src: url("fonts/SourceSans3-VariableFont_wght.ttf");
        font-weight: normal;
        font-style: normal;
    }
    @font-face {
        font-family: "Source Sans 3 Bolder";
        src: url("fonts/SourceSans3-Bold.ttf");
        font-weight: bold;
        font-style: normal;
    }
    section {
        --fgColor-default: #000;
        --h1-color: #000000;
        --highlight-color: #007bff;
        --padding-top: 50px;
        font-family: 'Source Sans 3';
        align-content: start;
        text-align: left;
        padding-top: var(--padding-top);
    }
    img[alt~="top-right"] {
        position: absolute;
        height: 120px;
        top: 30px;
        right: 30px;
    }
    img[alt~='center'] {
        display: block;
        margin-left: auto;
        margin-right: auto;
    }
    h1 {
        font-family: "Source Sans 3 Bolder";
        font-size: 50pt;
    }
    h2 {
        font-family: "Source Sans 3 Bolder";
        font-size: 40pt;
    }
</style>

<style>
    section.chapter {
        background: linear-gradient(
            to bottom, #ffffff 55%, var(--highlight-color) 45%
        );
        align-content: center;
    }
    section.chapter h1 {
        
    }
    section.chapter::after {
        color: #ffffff;
    }

</style>

<style>
    section.title {
        align-content: center;
        background: linear-gradient(
            to bottom, #ffffff 80%, var(--highlight-color) 20%
        );
    }
    section.title::after {
        color: #ffffff;
    }
    section.title h1, h3 {
        line-height: 0.5;
    }
    section.title h3 {
        padding-bottom: 1em;
        font-size: 25pt;
    }
</style>

<!-- _class: title -->

# Proyecto de datos censales

---

<!-- _class: chapter -->

# Preprocesamiento de datos

---

## Cambio de soporte

Además de tener los datos a nivel de manzana/entidad, en algunos casos es
deseable tener datos en una misma resolución (para así poder comparar dos
zonas incluso si las manzanas son de tamaños distintos). Para esto, se
interpolaron los datos a celdas de la **grilla H3**.

![center height:400px](img/independencia_interpolation.png)

---

## *Area-weighted interpolation*

El cambio de soporte más sencillo simplemente reparte la población de una
manzana de manera proporcional al área de cada celda que se solapa con el área
de la manzana.

![center](img/area_weighted.png)

Sin embargo, esto incluye áreas de la manzana que claramente no contienen
población (p. ej. el Hipódromo Chile).

---

## *Masked interpolation*

Para solucionar el problema, solo se considera el área que no está utilizada
por espacios no residenciales. Estos espacios no residenciales se extraen de
[OpenStreetMap](https://www.openstreetmap.org/).

![bg right:44%](img/independencia_masking.png)

---

## *Masked interpolation*

Al realizar el *masking*, se observa que el área correspondiente al Hipódromo
ya no posee población, y la población de la manzana se agrupa exclusivamente
en los bordes de la misma.

![center](img/masked_interpolation.png)

---

## Consideración de volumen

Al considerar únicamente el área, dos edificios que tienen el mismo área
recibirán la misma población, incluso si sus alturas difieren. Consideremos
esta manzana en Independencia, con uno pocos edificios grandes y varias
residencias más pequeñas.

![center height:400px](img/google_earth.png)

---

## Consideración de volumen

Aunque claramente las zonas con edificios deberían tener mucha mayor densidad
poblacional, esto no ocurre al interpolar por área.

![center](img/volume_masking_naive.png)

---

## Consideración de volumen

Para solucionar el problema, se utiliza el [Open Buildings 2.5D Temporal
Dataset](https://sites.research.google/gr/open-buildings/temporal/) para
realizar una interpolación no proporcional al área, sino que al volumen
utilizado por edificios.

![center](img/raster_bands.png)

---

## Consideración de volumen

Efectivamente, al hacer una interpolación por volumen, las zonas con edificios
altos reciben una mayor densidad poblacional, reduciendo la de las zonas sin
edificios.

![center](img/volume_masking.png)

---

<!-- _class: chapter -->

# Visualización y aplicación web

---

## Niveles de visualización

La aplicación web permite visualizar los conteos para todos los cruces
posibles entre dos variables, usando mapas de coropletas.

Aquí se observa el conteo de inmigrantes por manzana que se encuentran
laboralmente ocupados.

![bg right:53%](img/santiago_uni.png)

---

## Niveles de visualización

Este mismo conteo se puede observar a nivel de celda H3 (resolución 10) para
el área urbana de cada comuna.

![bg right:53%](img/santiago_h3.png)

---

## Niveles de visualización

También se puede observar a nivel de celda H3 (resolución 9) para una
conurbación que abarca múltiples comunas (p. ej. Gran Santiago).

![bg right:43%](img/santiago_conurbacion.png)

---

## Vistas posibles para un conteo

Además del conteo como tal, se puede visualizar la densidad del mismo.

![bg right:53%](img/santiago_densidad.png)

---

## Vistas posibles para un conteo

También se puede visualizar el porcentaje del total que es incluido en el
conteo (en este caso, el porcentaje de la población de cada manzana que es
inmigrante y ocupado).

![bg right:53%](img/santiago_porcentaje.png)

---

## Comparaciones bivariadas

Por último, se pueden realizar comparaciones entre dos variables distintas
para una misma categoría, mediante un **mapa de coropletas bivariado**.

En este caso, se visualizan las zonas con mayor porcentaje de trabajadores que
viajan en auto a su trabajo (celeste) versus zonas con mayor porcentaje de
trabajadores que viajan en transporte público (rosado).

---

![bg fit](img/santiago_bivariado.png)
