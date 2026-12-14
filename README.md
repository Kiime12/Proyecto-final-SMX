<h1><b>SparenSupers</b></h1>
Proyecto-final-SMX

<details>
 <summary><h2 style="display: inline-block;">Índice</h2></summary>
 
* [Introducción](#Introducción)
* [Briefing de ideas](#Briefing-de-ideas)
* [Arquitectura del software](#arquitectura-del-software)
* [Tecnologías a utilizar](#tecnologías-a-utilizar)
* [Red](#red)
* [Diagrama de la red](#diagrama-de-la-red)
* [Web](#web)
* [Diseño](#diseño)
* [Mockup](#mockup)
* [Mapa de navegabilidad](#mapa-de-navegabilidad)
* [Base de datos](#Base-de-datos)
* [Servicios](#servicios)
* [DNS](#dns)
* [DHCP](#dhcp)
* [Apache](#apache)
* [Firewall](#firewall)
* [Copias de seguridad](#copias-de-seguridad)
* [Conclusiones](#conclusiones)
* [Bibliografía](#bibliografía)
* [Guías de usuario](#guías-de-usuario)
</details>

<details>
 <summary><h2 style="display: inline-block;">Introducción</h2></summary>
SparenSupers es una aplicación web diseñada bajo una arquitectura cliente-servidor y dirigida a un público que busca ahorrar al hacer la compra, optimizando tanto su presupuesto como el tiempo invertido en comparar precios. A través de una interfaz intuitiva con una identidad visual cuidada en tonos granate, crema y gris oscuro, la plataforma centraliza el catálogo de distintos supermercados —con un prototipo inicial centrado en cuatro cadenas de Barcelona y una selección de unos veinte productos básicos—, permitiendo a los usuarios identificar de forma rápida dónde adquirir cada artículo al mejor coste y gestionar sus listas de compra sin desplazamientos ni gastos innecesarios. Además de ofrecer una experiencia ágil para el usuario final, este proyecto integra los conocimientos técnicos de administración de sistemas, redes, seguridad y desarrollo web, apoyándose en una base de datos relacional normalizada y en una infraestructura de red segmentada para garantizar el buen funcionamiento, la coherencia y la seguridad de todo el sistema.
</details>

<details>
 <summary><h2 style="display: inline-block;">Briefing</h2></summary>
La selección de mi idea nace de la necesidad de optimizar los recursos a la hora de hacer la compra, ayudando al usuario a ahorrar dinero, tiempo y, en la medida de lo posible, combustible en los desplazamientos.

  El objetivo principal de SparenSupers es crear una plataforma web que reúna los precios de las principales cadenas de supermercados (Mercadona, Dia, Lidl y Carrefour), mostrando los artículos ordenados de menor a mayor coste para facilitar la comparación. Además, la aplicación incorporará una lista de la compra interactiva para guardar los productos deseados de cada tienda y no olvidar nada. Como mejora adicional (si el tiempo de desarrollo lo permite), me gustaría integrar un sistema de rutas óptimas que calcule el recorrido más corto entre los supermercados seleccionados.

  Este proyecto va dirigido a cualquier persona que quiera evitar perder tiempo revisando catálogos por separado, logrando agilizar su planificación y reducir el gasto de su cesta básica.

  A nivel académico, los módulos del ciclo que más peso tendrán en el desarrollo son:

  * **Servicios en red:** para administrar el alojamiento, la configuración de puertos y la conectividad necesaria para mantener la web operativa.
  * **Seguridad informática:** para garantizar la protección del servidor, el cifrado del tráfico (HTTPS) y la privacidad de los datos de los usuarios.
  * **Aplicaciones web:** para diseñar una interfaz intuitiva y gestionar correctamente la base de datos de productos y precios.
 
</details>


<details>
 <summary><h2 style="display: inline-block;">Arquitectura</h2></summary>

  SparenSupers sigue una arquitectura cliente-servidor, separando la interfaz y las peticiones del usuario final del procesamiento lógico, el servidor web y el almacenamiento de datos. De este modo, cada componente cumple una función concreta y se integra con el resto para ofrecer la comparación de precios, la gestión de listas y las funciones adicionales del proyecto.

  ### Identificación de componentes

  | Componente de sistema | Tecnología o framework | Versión | Puerto | Descripción de uso o requisitos | Enlace a documentación o información adicional |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | **Hardware** | Servidor / VM (CPU multinúcleo, 4–8 GB RAM, 20–40 GB disco SSD, interfaz Ethernet) y estación cliente (PC/móvil con navegador y red) | N/A | no | Soporta el despliegue de la aplicación web, la base de datos y las pruebas de acceso desde clientes en la red. | [Guía de arquitectura y dimensionamiento](https://developer.mozilla.org/) |
  | **Sistema operativo** | Linux (Ubuntu Server) — Software libre | Ubuntu 24.04 LTS | no | Sistema operativo base del servidor por su estabilidad, seguridad y facilidad de administración en entornos web y de red. | [Documentación oficial de Debian](https://www.debian.org/doc/) quitar |
  | **Interfaz de usuario (Frontend)** | HTML5, CSS3 y JavaScript | HTML5 / CSS3 / JAVASCRIPT | 80 (HTTP) / 443 (HTTPS) | Presenta la interfaz de SparenSupers (identidad en tonos granate, crema y gris oscuro), permite comparar precios entre los 4 supermercados y 20 productos, gestionar listas y disparar la descarga en PDF o envío por correo. | [MDN Web Docs (HTML, CSS y JS)](https://developer.mozilla.org/) |
  | **Lógica de negocio (Backend)** | PHP | PHP 8.3 | 80 / 443 (vía servidor web) | Procesa las peticiones del cliente, calcula comparativas de precios, gestiona usuarios y listas de compra, y coordina la generación de PDFs y correos. | [Documentación oficial de PHP](https://www.php.net/docs.php) |
  | **Servidor web** | Apache HTTP Server | Apache 2.4 | 80 (HTTP) / 443 (HTTPS) | Recibe las solicitudes HTTP/HTTPS de los navegadores, sirve los recursos estáticos del frontend y ejecuta el código del backend. | [Documentación de Apache HTTP Server](https://httpd.apache.org/docs/) |
  | **Base de datos** | MySQL | MySQL 8.0 | 3306 | Almacena de forma relacional y normalizada clientes, supermercados, categorías, productos, listas y tablas intermedias (`Cliente_Lista`, `Lista-Producto`, `Super-Productos`). | [Documentación oficial de MySQL](https://dev.mysql.com/doc/) |
  | **Sistema gestor de base de datos** | MySQL Workbench | MySQL Workbench 8.0 | 3306 / 80 (vía web) | Permite diseñar y revisar el modelo ER, ejecutar scripts SQL, administrar tablas, claves y realizar consultas o copias de seguridad. | [Documentación de MySQL Workbench](https://dev.mysql.com/doc/workbench/en/) |
  | **Sistema de detección y prevención de intrusos (IPS)** | Suricata (Modo activo / Inline) | Suricata 8.0.8 | N/A (Inline / NFQUEUE) | Bloquea o descarta paquetes maliciosos antes de que lleguen a los servicios de SparenSupers (web/BD). | [Documentación oficial de Suricata](https://docs.suricata.io/) |
  | **Acceso remoto seguro y protección perimetral (CDN / Tunnel / WAF)** | Cloudflare (Cloudflare Tunnel `cloudflared` + SSL/TLS + WAF) | N/A (Servicio SaaS / `cloudflared` 2026.x) | 443 (HTTPS) | Publica y protege el acceso remoto a SparenSupers mediante túnel cifrado saliente (sin abrir puertos entrantes en el router), aportando certificado SSL/TLS, protección DDoS y filtrado WAF. | [Documentación de Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) |
  | **Firewall y router perimetral / de segmentación** | OPNsense | OPNsense 26.x (o versión instalada) | 80 / 443 (interfaz web de gestión) y tráfico enrutado entre zonas | Gestiona el enrutamiento, NAT y reglas de firewall entre la red externa y las zonas segmentadas (**DMZ**, **GESTIÓN** y **BACKUP**), aplicando políticas de acceso y control de tráfico para **SparenSupers**. | [Documentación oficial de OPNsense](https://docs.opnsense.org/) |
  | **Servidor de correo (Mail Server)** | Postfix (o servidor SMTP / mail relay) | Postfix 3.x (según distribución) | 25 (SMTP) / 587 (Submission) / 465 (SMTPS) | Gestiona el envío de correos electrónicos de **SparenSupers** (por ejemplo, envío de listas o avisos), aplicando cifrado TLS y control de acceso desde la red interna/aplicación. | [Documentación oficial de Postfix](https://www.postfix.org/documentation.html) |
  | **Servicios de APIs** |  |  |  |

  ### Flujo general de comunicación

  * El **cliente** (desde la red externa/casa) se conecta de forma cifrada a través de **Cloudflare** (túnel seguro y protección perimetral) hacia la infraestructura del centro.
  * El tráfico atraviesa el firewall perimetral (**OPNsense**, con servicios de **DHCP y DNS**) e inspeccionado en modo activo por **Suricata (IPS)** para filtrar y bloquear paquetes maliciosos antes de enrutar las peticiones hacia la zona **DMZ**.
  * En la **DMZ**, el **servidor web (Apache)** recibe la petición HTTP/HTTPS y el **backend (PHP)** procesa la lógica de **SparenSupers**, comunicándose de forma controlada con la zona de **Gestión**: consulta o actualiza los datos en **MySQL** (`3306`) y delega el envío de notificaciones o listas de compra al **servidor de correo (Postfix)** (`25` / `587`).
  * La respuesta vuelve de forma segura al navegador del usuario, mientras que la zona de **Backup** resguarda periódicamente las copias de seguridad y el equipo **Admin PC** gestiona los servidores mediante **MySQL Workbench** y administración remota.

</details>

<details>
  <summary><h2 style="display: inline-block;">Diagrama de red</h2></summary>

  ![Diagrama de red](AXOVIEW.png)
  
</details>

<details>
 <summary><h2 style="display: inline-block;">Tecnologías a utilizar</h2></summary>
  
</details>


<details>
<summary><h2 style="display: inline-block;">Red</h2></summary>
  
</details>


<details>
  <summary><h2 style="display: inline-block;">Web</h2></summary>
  
</details>

<details>
  <summary><h2 styles="display: inline-block;">Mockup</h2></summary>
  El diseño de SparenSupers se estructura sobre una jerarquía visual que prioriza los
contenedores principales en tono vino (#6B1E3A), una imagen que será de productos de 
supermercado y una cabecera fija con accesos directos y buscador. La interfaz equilibrará
su contenido gracias a las imágenes simétricas de supermercados escogidos, uniendo 
fondos claros (#FFFAF0, #FFEFAD) con textos oscuros (#1F2937) para asegurar una 
lectura limpia. 

Mediante una rejilla flexible, se organizan zonas diferenciadas que incluyen botones 
interactivos de acción rápida (+ y x). Gracias a la paleta de colores personalizada, una 
tipografía legible, iconos universales y un adecuado espacio en blanco, la web ofrece una 
respuesta fluida al usuario. 

Todo el proyecto se intentará adaptar a dispositivos móviles y de escritorio bajo criterios 
de accesibilidad, siguiendo un proceso de planificación, diseño con wireframes propios 
y testeos.

![Paleta de colores de SparenSupers](<AdobeColor-Mi tema de color.jpeg>)

</details>


<details>
  <summary><h2 styles="display: inline-block;">Diseño</h2></summary>

  ![Diseño de la web](1.png)
   ![Diseño de la web](2.png)
    ![Diseño de la web](3.png)
     ![Diseño de la web](4.png)
      ![Diseño de la web](5.png)
       ![Diseño de la web](6.png)
        ![Diseño de la web](7.png)
         ![Diseño de la web](8.png)
  
</details>


<details>
  <summary><h2 styles="display: inline-block;">Mapa de navegabilidad</h2></summary>

![Mapa de navegabilidad de SparenSupers](SparenSupers.png)

</details>


<details>
  <summary><h2 styles="display: inline-block;">Base de datos</h2></summary>
La base de datos de SparenSupers está diseñada bajo un modelo relacional y normalizado para centralizar el catálogo, los precios por supermercado y las listas de compra de forma ordenada, evitando duplicidades y facilitando futuras ampliaciones.

  ### Funciones que apoya la base de datos

  * **Comparación y ordenación de precios:** permite consultar artículos disponibles en distintos supermercados, ordenar resultados de menor a mayor precio y evaluar el coste real según formato o peso.
  * **Búsqueda y filtrado por categorías:** organiza el catálogo por secciones específicas (lácteos, verduras, congelados, etc.) o permite filtrar directamente por cadena de supermercado.
  * **Gestión de usuarios y listas personalizadas:** facilita el registro e inicio de sesión para crear, guardar y administrar múltiples listas de la compra, añadiendo o eliminando artículos.
  * **Exportación y envío de listas:** permite descargar la lista generada en PDF o enviarla al correo electrónico asociado a la cuenta.
  * **Localización de establecimientos:** registra la ubicación física de cada supermercado para facilitar la planificación de la compra.

  ### Entidades principales y estructura de datos

  * **Cliente:** almacena los datos personales y de acceso del usuario registrado (`IdCliente` PK INT, `Nombre` VARCHAR, `Apellidos` VARCHAR, `Correo electrónico` VARCHAR).
  * **Supermercados:** registra las cadenas comerciales y su dirección física (`IdSupermercado` PK INT, `Nombre` VARCHAR, `Dirección` VARCHAR).
  * **Productos:** contiene el catálogo con peso y precio por kilogramo o unidad (`IdProducto` PK INT, `IdCategoría` FK INT, `Peso producto` DECIMAL, `Precio/KG` DECIMAL).
  * **Lista Compra:** gestiona las listas creadas por el usuario (`IdLista` PK INT, `NombreLista` VARCHAR).
  * **Categorías / Categoría:** agrupa los productos en secciones para agilizar búsquedas y filtros (`IdCategoría` PK INT, `Nombre` VARCHAR).

  **Tablas intermedias (relaciones N:M):**

  * `Cliente_Lista`: `IdClienteLista` (PK, INT), `IdCliente` (FK, INT), `IdLista` (FK, INT).
  * `Lista_Producto`: `IdLista_Producto` (PK, INT), `IdProducto` (FK, INT), `IdLista` (FK, INT).
  * `Super_Productos`: `IdSuperProductos` (PK, INT), `IdSupermercado` (FK, INT), `IdProducto` (FK, INT).

  ### Diagrama entidad-relación

  ![Diagrama Entidad-Relación de SparenSupers](proyecto.png)

  ### Relaciones

  * **Cliente y Lista de la compra (N:M) mediante `Cliente_Lista`:** un cliente puede crear y gestionar varias listas (semanales, mensuales, etc.) y una lista puede asociarse o consultarse por varios usuarios sin duplicar información.
  * **Lista de la compra y Productos (N:M) mediante `Lista_Producto`:** una lista reúne distintos productos y un mismo producto puede aparecer en las listas de muchos usuarios, permitiendo añadir, quitar o repetir artículos.
  * **Supermercados y Productos (N:M) mediante `Super_Productos`:** cada supermercado ofrece múltiples artículos y un mismo producto puede venderse en distintas cadenas, permitiendo guardar y comparar precios según el establecimiento.
  * **Categorías y Productos (1:N):** una categoría agrupa varios productos, mientras que cada producto pertenece a una única categoría para mantener la navegación limpia.

  ### Simulación de datos

  Ejemplo de registros para validar claves y relaciones:

  * **Cliente:** `IdCliente: 1` | `Nombre: Laia` | `Apellidos: Navarro Godoy` | `Correo electrónico: laianago@gmail.com`
  * **Supermercados:** `IdSupermercado: 1` | `Nombre: Mercadona` | `Dirección: Carrer Barcelona, 1, 00000 Barcelona`
  * **Categorías:** `IdCategoría: 1` | `Nombre: Lácteos y bebidas vegetales`
  * **Productos:** `IdProducto: 1` | `IdCategoria: 1` (Lácteos y bebidas vegetales) | `Peso producto: 1,00 (Kg/L)` | `Precio/KG: 1,10€`
  * **Super-Productos:** `IdSuper_Productos: 1` | `IdSupermercado: 1` (Mercadona) | `IdProducto: 1`
  * **Lista de la Compra:** `IdLista: 1` | `Nombre: Compra semanal`
  * **Cliente_Lista:** `IdCliente Lista: 1` | `IdCliente: 1` (Laia Navarro Godoy) | `IdLista: 1` (Compra semanal)
  * **Lista_Producto:** `IdLista Producto: 1` | `IdLista: 1` (Compra semanal) | `IdProducto: 1`

  ### Reflexiones y dificultades

  Trabajar en el diseño de la base de datos de **SparenSupers** me ha enseñado lo importante que es tener una buena estructura antes de comenzar con el diseño visual de la web. Organizar bien las tablas evita que los datos se repitan sin necesidad, algo bastante importante cuando un mismo producto tiene precios distintos según el supermercado. Además, definir correctamente las claves primarias y foráneas permite que la aplicación cruce la información de las listas y los precios de forma rápida, segura y sin errores.

  Durante el proceso, me ha costado entender la gestión de las relaciones, ya que he tenido que analizar con detalle cómo estructurar las tablas intermedias y configurar sus claves foráneas para evitar duplicidades y asegurar la integridad de los datos.
  
</details>


<details>
  <summary><h2 styles="display: inline-block;">Servicios</h2></summary>
  - - - Explicado de un modo sencillo (vinculado al diagrama de red)
</details>


<details>
  <summary><h2 styles="display: inline-block;">DNS</h2></summary>
  
</details>


<details>
  <summary><h2 styles="display: inline-block;">DHCP</h2></summary>
  
</details>


<details>
  <summary><h2 styles="display: inline-block;">Apache</h2></summary>
  
</details>


<details>
  <summary><h2 style="display: inline-block;">Firewall</h2></summary>
  
</details>


<details>
  <summary><h2 style="display: inline-block;">Copias de seguridad</h2></summary>
  
</details>


<details>
  <summary><h2 style="display: inline-block;">Conclusiones</h2></summary>
</details>


<details>
  <summary><h2 style="display: inline-block;">Bibliografía</h2></summary>
  
</details>

<details>
  <summary><h2 style="display: inline-block;">Webgrafía</h2></summary>
  - Uso de Gemini para consultar como estructurar mi reositorio
</details>
<details>
  <summary><h2 style="display: inline-block;">Guías de usuario</h2></summary>
  
</details>

