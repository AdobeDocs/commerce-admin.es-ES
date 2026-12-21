---
title: Atributos de categoría
description: Cree y gestione atributos de categoría en su catálogo.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# Atributos de categoría

>[!NOTE]
>
>Esta característica está disponible para **Adobe Commerce en la nube o local** integrado con Adobe Commerce Optimizer mediante [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/es/docs/commerce/aco-optimizer-connector/overview).

Los atributos de categoría son campos adicionales que se utilizan para describir las categorías del catálogo. Por ejemplo, puede agregar campos para un subtítulo de categoría o un resumen. La configuración de tienda define qué atributos están disponibles al configurar una categoría.

Puede definir un atributo de categoría como uno de los siguientes tipos:

* `Text Field`: campo de una sola línea para escribir texto, como un subtítulo.
* `Text Area`: campo de varias líneas para escribir texto más largo, como un resumen.
* `Yes/No`: una selección con valores predefinidos `Yes` y `No`
* `Date`: campo para seleccionar o introducir una fecha, que indica cuándo se produce un evento.

## Administrar atributos de categoría

La página _[!UICONTROL Category Attributes]_&#x200B;muestra los atributos disponibles para las categorías.

![Cuadrícula de atributos de categoría](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

La cuadrícula contiene la siguiente información:

| Columna | Descripción |
|--- |--- |
| [!UICONTROL ID] | El identificador único asignado al atributo. |
| [!UICONTROL Attribute Code] | El nombre interno utilizado para identificar el atributo. |
| [!UICONTROL Default Label] | La etiqueta que identifica el atributo. |
| [!UICONTROL Data Type] | Tipo de información que contiene el atributo. |

{style="table-layout:auto"}

Use los [controles de filtro](../getting-started/admin-grid-controls.md) para buscar un atributo de categoría en la cuadrícula. Utilice el menú **[!UICONTROL Select]** de la columna _[!UICONTROL Action]_&#x200B;para administrar un atributo.

## Crear un atributo de categoría

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. En la esquina superior derecha, haga clic en **[!UICONTROL Add New Attribute]**.

   ![Propiedades de atributo de categoría](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. Para **[!UICONTROL Default Label]**, escriba una etiqueta que identifique el atributo.

1. Escriba un(a) **[!UICONTROL Attribute Code]** único.

   El código de atributo debe utilizar letras minúsculas y números, con guiones bajos permitidos. El código debe comenzar con una letra y no puede contener espacios.

1. Establezca **[!UICONTROL Data Type]** en el tipo de información que contiene el atributo.

   | Tipo de datos | Descripción |
   |--- |--- |
   | [!UICONTROL Text Field] | Campo de una sola línea para introducir texto. |
   | [!UICONTROL Text Area] | Campo de varias líneas para introducir texto más largo. |
   | [!UICONTROL Yes/No] | Una selección con valores `Yes` y `No` predefinidos. |
   | [!UICONTROL Date] | Campo para seleccionar o introducir una fecha. |

   {style="table-layout:auto"}

1. Haga clic en **[!UICONTROL Save]**.
