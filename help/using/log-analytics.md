---
title: Iniciar sesión en Adobe Analytics
description: Obtenga información sobre cómo iniciar sesión en Adobe Analytics desde Adobe Dynamic Media Classic.
contentOwner: Rick Brough
content-type: reference
products: SG_EXPERIENCEMANAGER/Dynamic-Media-Classic
geptopics: SG_SCENESEVENONDEMAND_PK/categories/adobe_analytics_instrumentation_kit
feature: Dynamic Media Classic
role: Developer,Admin,User
exl-id: 261b8f7c-c61c-4ce3-b9dc-8549347aca2e
topic: Integrations, Development
level: Experienced
autotag-review: '2026-05-13T19:52:50.845Z'
TQID: 'https://experienceleague.adobe.com/llwbODw-3hpZraR8fGPHQ-tCXMuTJsJmir-0kfico00'
product_v2:
  - id: beaff0dd-a904-4c6b-8290-b527cd877d75
    internal-label: Dynamic Media Classic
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
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b6221d5efb5aecba4c9081939487591676dd3d23
workflow-type: tm+mt
source-wordcount: '856'
ht-degree: 0%
---
# Iniciar sesión en Adobe Analytics{#log-in-to-adobe-analytics}

Compruebe que es miembro del grupo Acceso a servicio Web de Adobe Analytics. Complete este paso antes de iniciar sesión para configurar los informes de Adobe Analytics y hacer coincidir las variables de los informes de Adobe Analytics con los eventos de Adobe Dynamic Media Classic. Los miembros de este grupo pueden acceder a todos los informes de los grupos de informes especificados. Realice esta acción mediante la API de servicios web de Experience Cloud, independientemente de los permisos configurados en la interfaz. Para agregar un miembro al grupo, en Adobe Analytics, ve a **[!UICONTROL Herramientas de administración]** > **[!UICONTROL Administración de usuarios]** > **[!UICONTROL Editar grupos]**.

Al iniciar sesión, tiene la opción de introducir su ID de organización de Experience Cloud para utilizar la implementación de análisis de vídeo más reciente. Si decide no introducir su ID, el sistema de informes de vídeo seguirá funcionando. Sin embargo, puede hacer que los datos no se integren correctamente con otros datos para ese cliente fuera de Adobe Dynamic Media Classic.

>[!NOTE]
>
>Si su cuenta de Adobe Analytics se ha migrado a la autenticación basada en IMS de Adobe (sistema Identity Management) para iniciar sesión, no funcionará al introducir credenciales directas.

## Inicie sesión en Adobe Analytics desde Adobe Dynamic Media Classic {#log-in-to-analytics-from-dmc}

Integre Dynamic Media Classic con OAuth de Adobe Analytics. La integración de Adobe Analytics OAuth con Dynamic Media Classic suele realizarse solo una vez por usuario.

1. Acceder a [Adobe Developer Console](https://developer.adobe.com/console). Asegúrese de que su cuenta tenga permisos de administrador para la organización para la que se requiere la integración.
1. Cerca de la esquina superior derecha de la página principal, en la lista desplegable, seleccione la empresa adecuada. (La captura de pantalla siguiente es solo con fines informativos; el nombre real de la compañía que seleccione puede variar).

   ![Crear un nuevo proyecto](assets/analytics-oauth1.png)

1. Select tiene una de las siguientes opciones:

   * En la parte superior de la página, en la ficha **[!UICONTROL Inicio]**, seleccione **[!UICONTROL Crear un nuevo proyecto]**.
   * En la parte superior de la página, seleccione la pestaña **[!UICONTROL Proyectos]**. Cerca de la esquina derecha de la página, seleccione **[!UICONTROL Crear un nuevo proyecto]**.

1. En la página del proyecto, seleccione **[!UICONTROL Agregar API]**.
1. En la página **[!UICONTROL Agregar una API]**, seleccione **[!UICONTROL Adobe Analytics]**.
1. Cerca de la esquina inferior derecha de la página, seleccione **[!UICONTROL Siguiente]**.

   ![Agregar una API](assets/analytics-oauth2.png)

1. En la página **[!UICONTROL `Configure API`]**, seleccione **[!UICONTROL AUTENTICACIÓN DE USUARIO OAuth]**.
1. Cerca de la esquina inferior derecha de la página, seleccione **[!UICONTROL Siguiente]**.
1. En la página **[!UICONTROL `Configure API`]**, seleccione **[!UICONTROL OAUTH 2.0 Web]**.
1. En el campo de texto **[!UICONTROL URI de redirección predeterminado]**, escriba la siguiente ruta exactamente como se muestra:

   `https://exploreadobe.com/dynamic-media-upgrade/`

1. En el campo de texto **[!UICONTROL Patrón de URI de redireccionamiento]**, escriba la siguiente ruta exactamente como se muestra:

   `https://exploreadobe\.com/dynamic-media-upgrade/`

1. En la esquina inferior derecha de la página, seleccione **[!UICONTROL Guardar la API configurada]**.
1. En el panel de navegación, en la parte izquierda de la página Adobe Analytics, en **[!UICONTROL Credenciales]**, seleccione **[!UICONTROL OAuth Web]**.
1. En **[!UICONTROL Detalles de credencial]**, haga lo siguiente:
   * En **[!UICONTROL ID de cliente]**, seleccione **[!UICONTROL Copiar]** para copiar el valor. Necesita este valor para la configuración posterior de Analytics en la aplicación de escritorio de Dynamic Media Classic.
   * En **[!UICONTROL Secreto de cliente]**, seleccione **[!UICONTROL Recuperar secreto de cliente]** para mostrar el valor asociado. Select **[!UICONTROL Copiar]** para copiar el valor. Necesita este valor para la configuración posterior de Adobe Analytics en la aplicación de escritorio de Dynamic Media Classic.

## Configuración de Adobe Analytics en Adobe Dynamic Media Classic {#configure-analytics-in-dmc}

>[!NOTE]
>
>Después de la configuración inicial de Adobe Analytics en Dynamic Media Classic, la única vez que debe repetir la configuración es en el siguiente caso:
>
>* Se agrega un nuevo informe en Analytics y el usuario desea comenzar a enviar datos a ese nuevo informe.
>* El servidor de seguimiento se actualiza en Adobe Analytics.
>* Se introduce una nueva variable de seguimiento en un informe y se desea vincular una variable específica del visualizador en la interfaz de usuario de Dynamic Media Classic a esa nueva variable de Analytics.
>

1. Cerca de la esquina superior derecha de la aplicación de escritorio de Adobe Dynamic Media Classic, vaya a **[!UICONTROL Configuración]** > **[!UICONTROL Configuración de la aplicación]**.
1. En el panel izquierdo, en **[!UICONTROL Configuración de aplicación]**, seleccione **[!UICONTROL Adobe Analytics]**.
1. En la página **[!UICONTROL Configuración de Adobe Analytics]**, seleccione **[!UICONTROL Inicio de sesión de Adobe Analytics]**.
1. En el cuadro de diálogo **[!UICONTROL Inicio de sesión de Adobe Analytics]**, en el campo **[!UICONTROL ID DE CLIENTE]** y en el campo **[!UICONTROL SECRETO DE CLIENTE]**, pegue los valores respectivos que ha copiado anteriormente.
1. En la esquina inferior derecha del cuadro de diálogo, seleccione **[!UICONTROL Login]** y realice su inicio de sesión en Adobe IMS (Identity Management Services).

   Cuando inicia sesión correctamente, vuelve a aparecer el cuadro de diálogo Inicio de sesión de Adobe Analytics, junto con la lista desplegable **[!UICONTROL COMPAÑÍAS]**, rellenada por las empresas disponibles para usted.

1. En la lista desplegable **[!UICONTROL COMPAÑÍAS]**, elija una empresa.

   Después de seleccionar una compañía, se muestra la lista desplegable **[!UICONTROL GRUPOS]**, que rellenan los grupos de informes disponibles para la compañía seleccionada.

1. En la lista desplegable **[!UICONTROL GRUPOS]**, elija un grupo de informes.

   >[!NOTE]
   >
   >De manera predeterminada, el usuario debe tener en cuenta que las listas desplegables **[!UICONTROL COMPANIES]** y **[!UICONTROL SUITES]** están vacías. Como tal, el usuario debe seleccionar un valor de cada lista.

1. Select **[!UICONTROL Aceptar]** para que pueda guardar la configuración.

   >[!NOTE]
   >
   >El campo **[!UICONTROL Adobe Analytics Server]** se rellena con un servidor de seguimiento de terceros sugerido que coincide con el área de nombres de Analytics cuando selecciona **[!UICONTROL Aceptar]**. Si utiliza un servidor de seguimiento diferente, actualícelo en este campo para evitar la pérdida de datos.

1. En la esquina inferior izquierda de la página Configuración de Adobe Analytics, seleccione **[!UICONTROL Guardar]** para asegurarse de que se ha actualizado la configuración de la cuenta de Adobe Analytics.

>[!MORELIKETHIS]
>
>* [Configurar informes de Adobe Analytics](configuring-analytics-reports.md#configuring_adobe_analytics_reports)
