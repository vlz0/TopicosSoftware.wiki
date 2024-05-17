# Proyecto TechVanguard - Marketplace TEIS

<p align="center">
  <img src="https://github.com/vlz0/TopicosSoftware/assets/14111169/0767a609-88ab-435f-a13b-07bcb19cc18c" alt="TechVanguard Logo">
</p>

### Introducción
TechVanguard es una plataforma de ecommerce centrada en la compra y venta de videojuegos. Su objetivo es democratizar el acceso al mercado de videojuegos y fomentar la interacción entre los usuarios, ofreciendo transacciones seguras y promoviendo la economía circular del sector.
Ademas este proyecto es una aplicación de Marketplace desarrollada utilizando Django como framework principal, y Bootstrap como framework de CSS para la parte visual. La aplicación permite a los usuarios explorar y comprar productos, gestionar pedidos y realizar pagos de forma segura a través de Stripe.

**Desarrollado por:**
- [@Juan José Villada Calle](https://www.github.com/jvillada1)
- [@Santiago Gallego Quintero](https://github.com/sgalle16)
- [@Daniel Vélez Duque](https://www.github.com/vlz0)

### Arquitectura del Proyecto
El diagrama representa la arquitectura de la aplicación web de Marketplace desarrollada con Django, siguiendo el patrón Modelo-Vista-Template (MVT) e ilustra cómo se organizan y se comunican los diversos componentes del sistema.

<p align="center">
  <img src="https://github.com/vlz0/TopicosSoftware/assets/14111169/48ad4261-409c-4011-9611-c63c16de06aa" alt="Marketplace Architecture">
</p>

#### Componentes Principales
- **Capa de Presentación (Cliente)**:
  - **Usuario**: Interactúa con la aplicación a través de dispositivos como PC, laptops o móviles.
  - **Template**: Incluye HTML, CSS y JavaScript para la interfaz de usuario.

- **Capa de Negocio (Servidor Web)**:
  - **Productos, Órdenes, Carrito, Pago, Factura**: Representan las vistas de negocio de Django que manejan la lógica de la aplicación y las interacciones con el modelo de datos.
  - **Pago**: Procesa las transacciones económicas, integrando la API de Stripe para pagos con tarjetas.

- **Capa de Datos (Modelo)**:
  - **MySQL**: Base de datos utilizada para almacenar y gestionar los datos de la aplicación.

- **Pasarela de Pago - API de Terceros**:
  - **Stripe (Checkout, Webhook)**: Servicio de terceros para procesar pagos seguros, comunicándose con la aplicación a través de HTTPS.

### Tecnologías Utilizadas
- **Django**: Framework principal para el desarrollo full stack siguiendo el patrón MVT.
- **Docker y Docker Compose**: Para contenerizar y orquestar los servicios de la aplicación.
- **MySQL**: Base de datos utilizada para gestionar los datos.
- **NGINX**: Servidor web para servir la aplicación y manejar las peticiones HTTPS.
- **Stripe**: Servicio utilizado para el procesamiento seguro de pagos.

### Docker y Orquestación
Docker es utilizado para contenerizar y gestionar los entornos de la aplicación de manera eficiente y escalable. Cada componente de la aplicación, incluido el servidor web de Django, NGINX y la base de datos MySQL, se ejecuta en contenedores separados, lo que facilita la gestión de dependencias y la configuración del entorno.

#### Docker
Cada componente clave de la aplicación se ejecuta en su propio contenedor Docker, asegurando un entorno consistente y aislado para cada parte del sistema.

#### Docker Compose
Se utiliza para definir y ejecutar aplicaciones multi-contenedor. El archivo `docker-compose.yml` incluye configuraciones necesarias para iniciar todos los servicios con sus respectivas dependencias.

**Ventajas de Usar Docker**:
- **Consistencia del Entorno**: Garantiza que todos los entornos (desarrollo, pruebas, producción) sean consistentes.
- **Escalabilidad**: Facilita la escalabilidad de los servicios.
- **Gestión de Dependencias**: Maneja de manera eficiente las dependencias de cada componente.


### Base de Datos

MySQL es utilizado en lugar de SQLite para proporcionar un rendimiento superior en entornos de producción. La estructura de la base de datos se define mediante modelos de Django, que facilitan la migración y la gestión de la base de datos.

### API Interna para Productos
La aplicación cuenta con una API interna que permite la gestión de productos. Esta API facilita la integración y la automatización de las operaciones relacionadas con los productos en la plataforma.

### Integración de Stripe
Stripe se ha integrado para el manejo seguro de pagos, utilizando webhooks para recibir notificaciones sobre eventos de pago y confirmaciones, asegurando así una transacción segura y fluida.

### Seguridad
La aplicación implementa varias medidas de seguridad, incluyendo el uso de HTTPS para asegurar la transmisión de datos y el manejo seguro de claves API y tokens.

### Generación de Facturas
La aplicación incluye funcionalidad para generar facturas en formato PDF utilizando la librería ReportLab, gestionada a través del módulo `billing/utils.py`.

### Inversión de Dependencias
Se han aplicado principios de inversión de dependencias para mejorar la modularidad y escalabilidad del código, especialmente en la gestión de facturas y la integración de servicios externos.

### Uso de Bootstrap y JavaScript
La interfaz de usuario utiliza Bootstrap para estilos responsivos y JavaScript para mejorar la interactividad del frontend.

### Guía de Instalación y Configuración
Para ejecutar el proyecto utilizando Docker y Docker Compose, sigue estos pasos:

1. **Clonar el repositorio**:
    ```sh
    git clone https://github.com/vlz0/TopicosSoftware
    cd TopicosSoftware
    ```

2. **Crear y configurar el archivo `.env`** con las variables necesarias. Ejemplo de variables:
    ```
    STRIPE_SECRET_KEY="tu_clavesecreta"
    STRIPE_PUBLIC_KEY="tu_clavepublica"
    STRIPE_WEBHOOK_SECRET="tu_webhooksecreto"

    MYSQL_DATABASE=tu_base_de_datos
    MYSQL_USER=tu_usuario
    MYSQL_PASSWORD=tu_contraseña
    MYSQL_ROOT_PASSWORD=tu_contraseña_root
    MYSQL_HOST=db
    SECRET_KEY=tu_clave_secreta
    ```

3. **Construir y ejecutar los contenedores Docker**:
    ```sh
    docker-compose up --build -d
    ```

4. **Migrar la base de datos y cargar datos iniciales (opcional)**:
    ```sh
    docker-compose exec web python manage.py migrate
    docker-compose exec web python manage.py loaddata datadump.json
    ```

5. **Acceder a la aplicación**:
    - Abre tu navegador web y navega a `http://localhost:8000` o al dominio configurado.
