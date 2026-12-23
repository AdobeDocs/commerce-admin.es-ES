---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Revise la configuración en la página [!UICONTROL Customers] > [!UICONTROL Wish List] del administrador de Commerce.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>Una lista de deseos permite a los clientes registrados crear sus propias colecciones de productos que deseen comprar en el futuro. Las listas de deseos se pueden compartir entre clientes.

## [!UICONTROL General Options]

![Opciones generales](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ámbito](../../getting-started/websites-stores-views.md#scope-settings) | Descripción |
|--- |--- |--- |
| [!UICONTROL Enabled] | Vista de tienda | Activa el módulo de la lista de artículos deseados de la tienda. Opciones: `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | Vista de tienda | Especifica la visibilidad de las listas de deseos en la barra lateral. <br/>Opciones: `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | Sitio web | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce as a Cloud Service) Determina si los compradores pueden agregar productos sin existencias a las listas de deseos. Esta configuración solo afecta al comportamiento de la lista de deseos. No cambia la visibilidad del catálogo ni la comerciabilidad del producto. Opciones: `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | Vista de tienda | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce) Cuando se establece en `Yes`, permite a los clientes crear y mantener varias listas de deseos. Opciones: `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | Vista de tienda | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce): si se habilitan varias listas de deseos, determina la cantidad máxima de listas de deseos que los clientes pueden tener asociadas a su cuenta. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Opciones de uso compartido](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ámbito](../../getting-started/websites-stores-views.md#scope-settings) | Descripción |
|--- |--- |--- |
| [!UICONTROL Email Sender] | Vista de tienda | Determina el contacto de la tienda que aparece como el remitente del mensaje enviado cuando se comparte una lista de deseos. Contacto predeterminado: `General Contact` |
| [!UICONTROL Email Template] | Vista de tienda | Determina la plantilla de correo electrónico que se utiliza para el mensaje enviado cuando se comparte una lista de deseos. Plantilla predeterminada: `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | Vista de tienda | Determina el número máximo de correos electrónicos que se pueden enviar en un lote. Establecer un límite máximo puede ayudar a reducir la carga en el servidor. El número máximo permitido es de 10 000. Valor predeterminado: `10` |
| [!UICONTROL Email Text Length Limit] | Vista de tienda | Determina el número máximo de caracteres que se pueden incluir en el mensaje. El número máximo permitido es de 10 000. Valor predeterminado: `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![Vínculo Mi lista de deseos](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ámbito](../../getting-started/websites-stores-views.md#scope-settings) | Descripción |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | Sitio web | Configura la visualización del resumen de la lista de deseos en el panel de control de la cuenta del cliente. Opciones: `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
