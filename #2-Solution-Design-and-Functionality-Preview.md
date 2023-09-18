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

![Data_Model_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/8b0115db-de91-4943-ba8e-460334754b20)


## 2. Mockups 
![20230907_103446](https://github.com/sgalle16/I-Rent-You/assets/66366717/6571f82f-7e1b-4002-ab4b-5eb6e2245706)
![20230907_103503](https://github.com/sgalle16/I-Rent-You/assets/66366717/f0d90819-7e42-414e-b4df-840eff81ab5b)
![20230907_103552](https://github.com/sgalle16/I-Rent-You/assets/66366717/9020c54a-867a-453f-8e39-d465634bb57b)
![20230907_103626](https://github.com/sgalle16/I-Rent-You/assets/66366717/ae7f5c42-f83e-4b9a-b9f9-0d553a919bd5)
![20230907_104121](https://github.com/sgalle16/I-Rent-You/assets/66366717/3e84edc5-ebb9-4127-96df-5683d0c12c0e)
![20230907_104152](https://github.com/sgalle16/I-Rent-You/assets/66366717/fa4be912-27c9-43ed-82a2-a02778265e41)
![20230907_104209](https://github.com/sgalle16/I-Rent-You/assets/66366717/8ae5cb02-095e-4157-b1b0-8c6dd5a1b76a)
![20230907_104738](https://github.com/sgalle16/I-Rent-You/assets/66366717/ec2e8ef8-77c5-4f7f-9a2f-e7aa4a7fbf7a)



## 3. Repository 
https://github.com/sgalle16/I-Rent-You#readme

## 4. Video 
### [Video - Entrega 2](https://eafit-my.sharepoint.com/:v:/g/personal/sgalle16_eafit_edu_co/EdqQhImjdVlAtAo7KV5P9rkBdGIfL2NAZ4gE2kb4QpCLsA)

--- 

[Avance (preliminar) - Entrega 2](https://www.youtube.com/watch?v=t0uihD44eg4)