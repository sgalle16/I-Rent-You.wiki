## 1. Architecture & Data
### 1.1. Deployment Diagram  
Nuestra aplicación estará compuesta por tres capas principales: el cliente, el servidor y la base de datos. Esta arquitectura estará principalmente desarrollada en Django. En esta fase inicial, el servidor web estará integrado tanto con la base de datos como con el servidor web.

![Deployment_Diagram_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/f9520414-3b6d-4b6f-a5b5-c1b91c844415)

### 1.2. Component Diagram
Tenemos cuatro componentes que son fundamentales para el correcto funcionamiento de nuestra aplicación: Usuarios, Propiedades, Contratos y Pagos, todos respaldados por nuestra base de datos central.

Dependiendo del rol asignado a cada usuario, tendrán acceso a distintos módulos y vistas dentro de la aplicación. 
Para los Tenants (Inquilinos), se centra en la exploración de las disponibilidades de propiedades y navegación a través de las mismas, la generación de solicitudes y contratos para asociar y arrendar propiedades, y un sistema de rentas, como la gestión de pagos una vez que tengan una propiedad asociada y un contrato aprobado.

Por otro lado, los Lessors (Arrendadores) tendrán acceso a módulos y vistas relacionadas con la gestión de propiedades, donde podrán crear y administrar todos los aspectos administrativos de las propiedades que posean. Además, en este rol, también tendrán acceso al sistema de rentas, donde podrán consultar informes y rastrear los pagos realizados por sus respectivas propiedades.

Toda la información, independientemente del rol del usuario, se gestionará de manera centralizada a través de nuestra base de datos, garantizando la integridad y coherencia de los datos en toda la aplicación.

![Component_Diagram_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/36bfd8d5-49cc-44c8-8109-d4f4b9a50c6d)


### 1.3. Data Model   
El modelo de datos de nuestra aplicación se compone de cuatro entidades principales, las cuales desempeñarán un papel fundamental en la gestión de arrendamientos, pagos, vistas y la administración general de propiedades.

Para lograr un manejo eficiente de los datos y establecer relaciones adecuadas entre las diversas partes de nuestro proyecto, hemos optado por separar los dos roles principales de nuestros usuarios.

En este enfoque, las cuatro entidades principales son:

**Propiedades:** Esta entidad almacena información detallada sobre las propiedades disponibles para arrendamiento, como ubicación, características, disponibilidad y estado general. Cada propiedad está asociada a un Lessor (Arrendador) y puede estar vinculada a uno o varios Contratos.

**Contratos:** Aquí se registran todos los detalles de los contratos de arrendamiento, incluyendo fechas de inicio y finalización, términos y condiciones, así como información relevante sobre los Tenants (Inquilinos) involucrados. Cada contrato está relacionado con una propiedad y puede generar pagos asociados.

**Pagos:** La entidad de Pagos registra todas las transacciones financieras relacionadas con los contratos de arrendamiento. Esto incluye los montos, fechas de vencimiento y estado de pago. Cada pago está vinculado a un contrato específico y se asocia con el usuario (Tenant) que lo realiza.

**Usuarios:** Aquí gestionamos los perfiles de los usuarios, almacenando sus datos personales, roles (Tenant o Lessor), credenciales de acceso y otra información relevante. Esta entidad se utiliza para controlar el acceso a diferentes módulos y vistas de la aplicación, asegurando que cada usuario interactúe con la funcionalidad correspondiente a su rol.

La separación de roles de usuario nos permite un mejor control y gestión de las relaciones entre estas entidades, garantizando la integridad y coherencia de los datos en nuestra aplicación. Cada entidad desempeña un papel específico en la gestión de arrendamientos y pagos, lo que facilita la navegación y la administración tanto para los Tenants como para los Lessors.  

![Data_Model_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/79554724-c611-4363-a801-6dda7deee996)


## 2. Corporate Image
Our corporate image is integral to the identity of our project. It includes:
> Logo: Our logo, which can be an isotype, logotype, or a combination of both, serves as a visual representation of our brand.

> Slogan: Our slogan encapsulates the essence and message of our project.

> Main Interface Screenshots: We provide screenshots of the primary interfaces of our product that clearly demonstrate the integration of our brand identity elements.

![logo_color](https://github.com/sgalle16/I-Rent-You/assets/14111169/3ddabd33-bc80-4096-84d1-0918392d4e7a)



## 3. Repository 
You can access our project's GitHub repository by clicking on the following link: 

[I-Rent-You Github Repository](https://github.com/sgalle16/I-Rent-You)

In the repository, you'll find the following information:

**Commits:** Browse through the commit history, where each team member has made contributions with descriptive and clear comments.

**README File:** This file contains crucial information for setting up and running the program. 

## 4. Video 


## 5. Project Management
### 5.1. Backlog
The Backlog includes requirements with:

* Descriptions
* Acceptance Criteria
* Status (To Do, In Progress, Done)
* Tasks/User Histories - Here you can see the [Issues](https://github.com/sgalle16/I-Rent-You/issues) of the project
* Responsible Individuals

Visit the [GitHub Backlog Project](https://github.com/users/sgalle16/projects/1/views/1) for detailed information.

### 5.2. Weekly Meetings
Our weekly meetings play a crucial role in keeping our project on track and ensuring effective communication.

You can access detailed meeting records in the [GitHub Weekly Meetings](https://github.com/sgalle16/I-Rent-You/wiki/Weekly#work-weeks) section.

### 5.3. Retrospective
For a more detailed review of Sprint 3 Review, please visit the [Sprint 3 Retrospective](https://github.com/sgalle16/I-Rent-You/wiki/Retrospective#sprint-3) page

