---
title: Cree y acceda a su cuenta de Commerce
description: Obtenga información sobre cómo crear una cuenta de [!DNL Commerce], iniciar sesión con un Adobe ID, vincular su ID de MAGE, restablecer su contraseña y compartir el acceso a la cuenta con usuarios de confianza.
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# Cree y acceda a su cuenta de [!DNL Commerce]

para los proyectos de Adobe Commerce implementados en la infraestructura en la nube o de forma local, una cuenta de [!DNL Commerce] es el punto de acceso central para administrar los servicios de Adobe Commerce. Desde el panel de cuentas, puede ver suscripciones, administrar las claves de API de [!DNL Commerce] Services, revisar la información de facturación histórica y colaborar con otros usuarios de su organización.

Hay dos identificadores involucrados al acceder a una cuenta de [!DNL Commerce]:

- Adobe ID: Inicio de sesión que utiliza para iniciar sesión en su cuenta de [!DNL Commerce].
- ID de IMAGEN: El identificador de su cuenta de [!DNL Commerce] y sus derechos. Se genera cuando la cuenta se crea y se vincula a su Adobe ID.

Este tema le ayuda a:

- Cree una cuenta de [!DNL Commerce], inicie sesión y restablezca la contraseña.
- Comprenda [los escenarios de ID de Adobe ID e ID de MAGE](#adobe-id-and-mage-id-scenarios) en situaciones comunes.
- Vea cómo la propiedad de [cuentas y licencias](#account-ownership-and-licenses) afectan sus derechos de acceso y asistencia, incluyendo cómo encontrar su organización de [!DNL Commerce].
- Comparta el acceso a su cuenta.

Para [enviar tu primer caso de soporte](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) o administrar tu relación de Adobe Commerce fuera de una tienda específica, empieza creando o accediendo a tu cuenta de [!DNL Commerce].

Acceda a su cuenta de [!DNL Commerce] en la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login). La información y los servicios disponibles dependen de la propiedad de la cuenta, los permisos y las autorizaciones de su organización.

Por ejemplo, solo el [Propietario de la licencia](#account-ownership-and-licenses) puede generar las claves de API de servicios [!DNL Commerce] necesarias para conectar los servicios de [!DNL Commerce] a los espacios de datos de SaaS. De forma predeterminada, cada proyecto incluye un espacio de datos de producción y dos espacios de datos de prueba. Los usuarios compartidos no pueden generar claves en nombre del propietario de la licencia. El propietario de la licencia puede compartir claves con el equipo de desarrollo según sea necesario.

La siguiente captura de pantalla muestra el panel de cuentas.

![Su cuenta de [!DNL Commerce]](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>La cuenta [!DNL Commerce] ya no proporciona acceso a los registros de facturación actuales. La sección [!UICONTROL Billing History] solo muestra facturas antiguas que se crearon antes de que Adobe moviera la facturación a un sistema independiente. Para las facturas emitidas después de diciembre de 2024, póngase en contacto con el administrador de éxito del cliente (CSM). Estas facturas no están disponibles en la página de cuenta [!DNL Commerce].

El inicio de sesión de la cuenta de [!DNL Commerce] es independiente del inicio de sesión del administrador de tienda. Normalmente, se utilizan credenciales diferentes para cada uno y el acceso a cada sistema se administra de forma independiente. Para usar tu Adobe ID para iniciar sesión también en el administrador de la tienda, consulta [Configurar la [!DNL Commerce] integración de administración con Adobe ID](/help/getting-started/adobe-ims-config.md) en la *Guía de integración de IMS para[!DNL Commerce]*.

## Crear una cuenta de [!DNL Commerce] {#create-a-commerce-account}

Cualquiera puede crear una cuenta gratuita de [!DNL Commerce]. La dirección de correo electrónico que utiliza solo puede asociarse a una cuenta de [!DNL Commerce].

>[!NOTE]
>
>Use un Adobe ID para crear y obtener acceso a una cuenta de [!DNL Commerce].
>
>Si es el nuevo propietario de una licencia o un propietario de una cuenta existente que no ha iniciado sesión desde agosto de 2022, debe crear o iniciar sesión con un Adobe ID con la misma dirección de correo electrónico que su ID de IMAGEN. Antes de conceder [acceso compartido](#providing-shared-access-to-your-commerce-account) o generar las claves de API de [!DNL Commerce] Services, debe vincular su Adobe ID a su ID de MAGE. Ver [Iniciar sesión en tu [!DNL Commerce] cuenta](#sign-in-to-your-commerce-account).

1. Vaya a la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login/).

1. Haga clic en **[!UICONTROL Sign in with Adobe ID]**.

1. Si no dispone de un Adobe ID, haga clic en **[!UICONTROL Create an account]**. De lo contrario, saltarse al último paso.

   ![Crear un vínculo de cuenta](./assets/account-create-link.png){width="700"}

1. Complete el formulario de registro.

   ![Información de la cuenta](./assets/account-create.png){width="700"}

1. Haga clic en **[!UICONTROL Create account]**.

1. Introduce el código de verificación enviado a tu dirección de correo electrónico.

   ![Introducir código de verificación](./assets/verification-code.png){width="700"}

1. Una vez creado y comprobado el Adobe ID, vuelva a la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login).

   Se genera un ID de IMAGEN que se vincula automáticamente a su Adobe ID.

>[!NOTE]
>
>Después de crear la cuenta, Adobe recomienda configurar la verificación de [dos pasos para tu Adobe ID](https://helpx.adobe.com/es/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html).

## Inicie sesión en su cuenta de [!DNL Commerce] {#sign-in-to-your-commerce-account}

Se requiere un Adobe ID para acceder a su cuenta de [!DNL Commerce]. Debe vincular un Adobe ID con la misma dirección de correo electrónico que su MAGEID si se encuentra en cualquiera de los siguientes grupos:
- **Nuevos propietarios de licencias**: Su licencia de Commerce se ha aprovisionado recientemente con un MAGEID y aún no la ha vinculado a un Adobe ID.
- **Titulares de cuentas heredadas**: Tiene una cuenta MAGEID anterior y no ha iniciado sesión desde agosto de 2022.

1. Vaya a la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login/).

1. Haga clic en **[!UICONTROL Sign in with Adobe ID]**.

   ![Iniciar sesión con la pantalla de inicio de sesión de Adobe](./assets/sign-in-with-adobe.png){width="700"}

1. Escriba su dirección de correo electrónico y haga clic en **[!UICONTROL Continue]**.

1. Para finalizar el inicio de sesión, siga las indicaciones.

   Se abre el panel de cuentas de [!DNL Commerce].

## Restablecer la contraseña

Restablezca la contraseña de su Adobe ID.

1. Vaya a la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login/).

1. Haga clic en **[!UICONTROL Sign in with Adobe ID]**.

1. Haga clic en **[!UICONTROL Get help signing in]**.

   ![Obtener ayuda para iniciar sesión](./assets/sign-in-get-help.png){width="700"}

1. Haga clic en **[!UICONTROL Reset your password]**.

   ![Cambiar la contraseña](./assets/change-password.png){width="700"}

1. Introduzca su dirección de correo electrónico.

1. Haga clic en **[!UICONTROL Continue]**.

   Para completar el restablecimiento, siga las indicaciones.

## Escenarios de ID de Adobe ID e ID de MAGE {#adobe-id-and-mage-id-scenarios}

Una cuenta clásica de [!DNL Commerce], también denominada cuenta de Magento, es la cuenta que posee su ID de MAGE y sus derechos. Lo administra desde la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login) e inicia sesión con un Adobe ID vinculado al ID de IMAGEN. Es independiente del acceso al proyecto en la nube.

La siguiente tabla muestra qué hacer con el Adobe ID y el ID de MAGE en cada situación y qué esperar después.

| Escenario | ¿Qué está pasando? | Qué hacer con Adobe ID | Qué hacer con el ID de MAGE/cuenta de [!DNL Commerce] | Resultado |
| --- | --- | --- | --- | --- |
| Nuevo en Adobe y [!DNL Commerce] | Sin Adobe ID, sin ID de IMAGEN | Cree una Adobe ID cuando se le solicite durante el inicio de sesión en la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login). | Una vez creado Adobe ID, vuelva a iniciar sesión. | Se crea una cuenta de [!DNL Commerce] y se genera un ID de MAGE que se vincula a Adobe ID |
| Tiene Adobe ID, pero aún no tiene un ID de IMAGEN | Solo utiliza otros productos de Adobe o nunca ha iniciado sesión desde la página de inicio de sesión de la cuenta [!DNL Commerce]. | Inicie sesión en la [cuenta de Adobe Commerce](https://account.magento.com/customer/account/login) con un Adobe ID. | El primer inicio de sesión correcto crea la cuenta de [!DNL Commerce] y el identificador de MAGE | El ID de imagen se crea y se vincula automáticamente |
| Cliente [!DNL Commerce] heredado con ID de MAGE antiguo | Tiene un ID de IMAGEN histórico, pero no tiene Adobe ID | Crear un Adobe ID en <https://account.adobe.com> utilizando el mismo correo electrónico que el ID de MAGE existente | Iniciar sesión en la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login) mediante **[!UICONTROL Sign in with Adobe ID]** | El ID de MAGE existente está vinculado al nuevo Adobe ID |
| Transferencia de cuenta a un nuevo propietario o dirección de correo electrónico | La ruta correcta depende de si el propietario actual y el nuevo propietario ya tienen ID de Adobe e ID de MAGE | Identifique el tipo de transferencia en [Transferir una cuenta de Adobe Commerce](commerce-account-transfer.md). Algunas rutas de transferencia utilizan una dirección de correo electrónico temporal. | Una vez completados los cambios del correo electrónico de Adobe ID, el nuevo propietario envía una solicitud de asistencia para que el equipo de asistencia pueda actualizar los registros de la cuenta. | El nuevo propietario tiene la cuenta [!DNL Commerce]. La propiedad del proyecto en la nube no cambia. |
| Solo utiliza el inicio de sesión en el proyecto de la nube (accounts.magento.cloud) | Puede acceder al proyecto en la nube, pero no a la cuenta clásica de [!DNL Commerce]. | Continúe utilizando Adobe ID para el proyecto de la nube | Si se necesitan Marketplace/licencias, inicie sesión en la [[!DNL Commerce] página de inicio de sesión de la cuenta](https://account.magento.com/customer/account/login) con la misma Adobe ID. | Se crea una cuenta de [!DNL Commerce] clásica y un ID de MAGE que se vinculan al Adobe ID. El acceso al proyecto en la nube sigue siendo independiente. Para conectar los inicios de sesión de accounts.magento.cloud y Magento.com, consulte [Vínculo Magento.com e inicios de sesión de cuenta de accounts.magento.cloud](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins). |
| Nuevo propietario de licencia con un MAGEID recién aprovisionado | Se han creado una nueva licencia de [!DNL Commerce] y un MAGEID para tu dirección de correo electrónico, pero aún no has iniciado sesión ni vinculado un Adobe ID. | Inicie sesión en la [página de inicio de sesión de la cuenta de Commerce](https://account.magento.com) con **[!UICONTROL Sign in with Adobe ID]**. | Introduzca la dirección de correo electrónico que coincida con la de la licencia o cree un nuevo Adobe ID en account.adobe.com con la misma dirección de correo electrónico. | Su Adobe ID está vinculado al MAGEID recién aprovisionado, lo que desbloquea los derechos de cuenta de [!DNL Commerce] y le permite conceder acceso compartido. |

Si espera [!DNL Commerce] derechos pero no ve un ID de MAGE, inicie sesión en la [[!DNL Commerce] cuenta](https://account.magento.com/customer/account/login) con el Adobe ID que usa la dirección de correo electrónico asociada con esos derechos. Si el ID de IMAGEN o los derechos siguen sin aparecer, póngase en contacto con el servicio de asistencia o con el propietario de la cuenta.

## Propiedad de la cuenta y licencias {#account-ownership-and-licenses}

La propiedad de la cuenta y la licencia de [!DNL Commerce] determinan lo que puede hacer con la cuenta y si existen derechos de asistencia disponibles.

El propietario de la cuenta, también denominado Propietario de la licencia, administra la cuenta de Commerce clásica y las responsabilidades empresariales asociadas con su licencia. El propietario de la cuenta puede conceder acceso compartido.

Una organización de [!DNL Commerce] es la entidad de soporte técnico de Adobe Experience League a la que están asociados su cuenta de [!DNL Commerce] y los derechos de soporte técnico. Select mantiene a la organización cuando envía o administra [!DNL Commerce] casos de asistencia.

- Si no eres el propietario de la cuenta, [crea tu [!DNL Commerce] cuenta](#create-a-commerce-account) primero y luego pídele al propietario de la cuenta que te conceda [acceso compartido](#providing-shared-access-to-your-commerce-account), lo que te da acceso limitado a la cuenta.
- Si el propietario de la cuenta no ha iniciado sesión desde agosto de 2022, debe crear un Adobe ID con la misma dirección de correo electrónico que su ID de MAGE. Para poder conceder acceso compartido, deben vincular Adobe ID al ID de IMAGEN. Ver [Iniciar sesión en tu [!DNL Commerce] cuenta](#sign-in-to-your-commerce-account).
- Si el propietario de la cuenta ha abandonado la compañía, ya no tiene acceso a la cuenta o si necesita transferir la cuenta a una dirección de correo electrónico diferente, use el [proceso de transferencia de cuenta](commerce-account-transfer.md) para transferir la propiedad a un nuevo contacto o dirección de correo electrónico.
- Si no encuentra su organización [!DNL Commerce] al enviar un [caso de soporte técnico](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case), verifique lo siguiente:
  - Confirme que ha seleccionado la organización correcta.
  - Confirme que su cuenta tiene los derechos de asistencia requeridos.
  - Si ambos son correctos, póngase en contacto con el Soporte técnico o con el propietario de la cuenta para investigar la asociación entre la cuenta y la organización.
- Si la licencia ha caducado, los derechos de asistencia no estarán disponibles hasta que se renueve la licencia.
- Si la licencia se vuelve a reservar con un nuevo contrato o se transfiere a una organización diferente, el nuevo propietario de la licencia debe vincular su Adobe ID al ID de MAGE asociado con la nueva licencia y conceder acceso compartido de nuevo. El acceso compartido desde el ID de MAGE anterior no se transfiere automáticamente.

  Si la nueva reserva también creó una nueva organización de [!DNL Commerce], los usuarios deben enviar casos de asistencia en la nueva organización porque la organización anterior ya no acepta nuevos casos.

## Compartir el acceso a su cuenta de [!DNL Commerce] {#providing-shared-access-to-your-commerce-account}

Los propietarios de cuentas pueden conceder acceso compartido a los empleados y proveedores de servicios de confianza para que trabajen con funciones de soporte y relacionadas con la cuenta, incluidas la apertura y el seguimiento de casos de soporte. El acceso compartido proporciona acceso limitado a su cuenta de [!DNL Commerce]. No transfiere la propiedad ni concede acceso al proyecto de la consola en la nube.

- Si no eres el propietario de la cuenta, [crea tu [!DNL Commerce] cuenta](#create-a-commerce-account) antes de pedirle al propietario de la cuenta que conceda el acceso compartido.

- Si el propietario de la cuenta ha abandonado la compañía o ya no tiene acceso a la cuenta, usa el [proceso de transferencia de cuenta](commerce-account-transfer.md) para transferir la propiedad a un nuevo contacto. El propietario de la cuenta configura el acceso compartido. La compatibilidad no lo configura.

>[!NOTE]
>
>Los usuarios compartidos no pueden conceder ni transferir el acceso compartido a otros usuarios.

Para ver los pasos detallados, consulta [Compartir una [!DNL Commerce] cuenta](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [Compartir una [!DNL Commerce] cuenta](commerce-account-share.md)—Conceder acceso limitado a usuarios de confianza
>- [Transferir una cuenta de Adobe Commerce](commerce-account-transfer.md)—Mover la propiedad a una nueva dirección de correo electrónico o contacto
>- [Protege tu [!DNL Commerce] cuenta](commerce-account-secure.md)—Habilita la autenticación de doble factor
>- [Guía del usuario de asistencia de Experience League para Adobe Commerce](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide): envíe y administre casos de asistencia
