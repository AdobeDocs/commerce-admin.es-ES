---
title: Administrar configuración de vista de catálogo
description: Obtenga información sobre cómo revisar las vistas de catálogo de Adobe Commerce Optimizer creadas para los catálogos compartidos B2B y asignar las claves de acceso restringido que los protegen.
feature: B2B, Companies, Catalog Management
last-update: 2026-11-11
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 27ba9a011998695727d341a7a85faba8218c49b6
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 0%
---
# Administrar configuración de vista de catálogo

>[!NOTE]
>
>En este tema se describe la implementación de la vista de catálogo para implementaciones de Commerce mediante Adobe Commerce Optimizer Connector for B2B. Si utiliza Adobe Commerce as a Cloud Service con Servicios de comercialización y el modelo de datos de catálogo maquetable (CCDM), consulte [Administrar vistas de catálogo para catálogos compartidos B2B](../optimizer/setup/catalog-view.md#b2b-catalog-views) en la _Guía de Servicios de comercialización con CCDM_.

Con la extensión [!DNL Adobe Commerce Optimizer Connector for B2B] instalada, la página Vistas del catálogo enumera las [!DNL Adobe Commerce Optimizer] [proyecciones de vista del catálogo](https://experienceleague-review.adobe.com/en/docs/commerce/aco-optimizer-connector/b2b-shared-catalog-projection){target="_blank"} creadas para el catálogo compartido personalizado.  Una _proyección_ es la vista de catálogo creada cuando el conector sincroniza los datos del catálogo compartido con [!DNL Adobe Commerce Optimizer]. El conector crea una proyección independiente para cada vista de tienda en el catálogo compartido, de modo que un catálogo compartido puede tener varias vistas de catálogo. En las experiencias de tienda, estas vistas de catálogo solo son accesibles para las empresas asignadas al catálogo compartido asociado.

Por ejemplo, supongamos que Acme Industrial está asignada a un catálogo compartido, EU Business, que pertenece al sitio web de la UE. Ese sitio web tiene dos vistas de la tienda:

- `English (UK)`

- `German (Germany)`

El conector proyecta el catálogo compartido en dos vistas de catálogo [!DNL Adobe Commerce Optimizer]:

- `EU Business – English (UK)`

- `EU Business – German (Germany)`

La empresa tiene vistas de catálogo en inglés y alemán, pero solo una asignación de catálogo compartido. Cada vista de tienda muestra los datos de su vista de catálogo correspondiente.

Ambas vistas de catálogo pueden compartir el mismo libro de precios cuando utilizan el mismo sitio web y el mismo ámbito de precios del grupo de clientes.

## Autenticación de vista de catálogo

El conector protege las vistas del catálogo con claves de acceso restringidas. Adobe Commerce utiliza la clave privada para firmar un token de acceso para un comprador autorizado. Antes de devolver los datos del catálogo protegido, [!DNL Adobe Commerce Optimizer] valida el token con la clave pública correspondiente asociada a la vista de catálogo solicitada.

Para configurar la duración del token o deshabilitar la emisión del token, consulte [Servicios > Vista de catálogo de ACO](/help/configuration-reference/services/aco-catalog-view.md).

Puede revisar estas vistas de catálogo y administrar sus claves asignadas desde la pestaña _[!UICONTROL Catalog Views]_&#x200B;del catálogo compartido o desde la sección&#x200B;_[!UICONTROL Catalog Views]_ de la empresa asociada; ambas muestran las mismas vistas de catálogo y las asignaciones de claves actuales. Consulte [Editar claves de acceso restringido](#edit-restricted-access-keys) para ver la ruta de navegación exacta desde cada ubicación.

Para supervisar la sincronización de datos del catálogo compartido con [!DNL Adobe Commerce Optimizer], consulte [Supervisión del estado de sincronización de la vista de catálogo](/help/systems/catalog-view-sync-status.md).

## Referencia de vistas de catálogo

{{$include /help/_includes/catalog-views-reference-table.md}}

## Editar claves de acceso restringido

{{$include /help/_includes/edit-restricted-access-keys.md}}

Para obtener más información, consulte [Administrar claves de acceso restringido](/help/systems/restricted-access-keys.md).

>[!MORELIKETHIS]
>
> - [Proyección de catálogo compartido B2B](https://experienceleague-review.adobe.com/en/docs/commerce/aco-optimizer-connector/b2b-shared-catalog-projection){target="_blank"}
> - [Servicios > Vista de catálogo de ACO](/help/configuration-reference/services/aco-catalog-view.md)
> - [Supervisión del estado de sincronización de vista de catálogo](/help/systems/catalog-view-sync-status.md)
> - [Administrar sus catálogos compartidos](catalog-shared-manage.md)
> - [Administrar cuentas de compañía](account-company-manage.md)

<!-- Last updated from includes: 2026-10-01 08:33:41 -->
