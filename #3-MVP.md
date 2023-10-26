## 1. Architecture & Data
### 1.1. Deployment Diagram  
Our application will be composed of three main layers: the client, the server, and the database. This architecture will be primarily developed in Django. In this initial phase, the web server will be integrated with both the database and the web server.

![Deployment_Diagram_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/f9520414-3b6d-4b6f-a5b5-c1b91c844415)


### 1.2. Component Diagram
We have four components that are fundamental for the correct functioning of our application: Users, Properties, Contracts and Payments, all supported by our central database.

Depending on the role assigned to each user, they will have access to different modules and views within the application. 
For Tenants, it focuses on the exploration of property availabilities and navigation through them, the generation of applications and contracts to associate and lease properties, and a rental system, such as the management of payments once they have an associated property and an approved contract.

On the other hand, Lessors will have access to modules and views related to property management, where they will be able to create and manage all administrative aspects of the properties they own. In addition, in this role, they will also have access to the rental system, where they will be able to consult reports and track payments made for their respective properties.

All information, regardless of the user's role, will be centrally managed through our database, ensuring data integrity and consistency throughout the application.

![Component_Diagram_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/36bfd8d5-49cc-44c8-8109-d4f4b9a50c6d)


### 1.3. Data Model   
The data model of our application is composed of four main entities, which will play a fundamental role in the management of leases, payments, views and general property management.

In order to achieve efficient data management and establish proper relationships between the various parts of our project, we have chosen to separate the two main roles of our users.

In this approach, the four main entities are:

**Properties:** This entity stores detailed information about the properties available for lease, such as location, characteristics, availability and general status. Each property is associated to a Lessor and can be linked to one or more Contracts.

**Contracts:** All details of the leases are recorded here, including start and end dates, terms and conditions, as well as relevant information about the Tenants involved. Each contract is related to a property and may generate associated payments.

**Payments:** The Payments entity records all financial transactions related to lease contracts. This includes amounts, due dates and payment status. Each payment is linked to a specific contract and is associated with the user (Tenant) making the payment.

**Users:** Here we manage user profiles, storing their personal data, roles (Tenant or Lessor), access credentials and other relevant information. This entity is used to control access to different modules and views of the application, ensuring that each user interacts with the functionality corresponding to their role.

The separation of user roles allows us to better control and manage the relationships between these entities, ensuring the integrity and consistency of the data in our application. Each entity has a specific role in the management of leases and payments, making navigation and administration easier for both Tenants and Lessors.  

![Data_Model_IRY](https://github.com/sgalle16/I-Rent-You/assets/14111169/79554724-c611-4363-a801-6dda7deee996)


## 2. Corporate Image
Our corporate image is integral to the identity of our project. It includes:
> Logo: Our logo, which can be an isotype, logotype, or a combination of both, serves as a visual representation of our brand.

> Slogan: Our slogan encapsulates the essence and message of our project.

> Main Interface Screenshots: We provide screenshots of the primary interfaces of our product that clearly demonstrate the integration of our brand identity elements.

![logo_color](https://github.com/sgalle16/I-Rent-You/assets/14111169/3ddabd33-bc80-4096-84d1-0918392d4e7a)

### Slogan
**"Tu hogar, tu elección. I Rent You."**

### Color palette
![color_palette_iry](https://github.com/sgalle16/I-Rent-You/assets/14111169/fa0fb0bc-1579-48e9-b1ee-4507b787e1eb)

### Screenshots
![1](https://github.com/sgalle16/I-Rent-You/assets/14111169/f7130003-cc4f-47da-a04d-5a053f60bf7d)
![2](https://github.com/sgalle16/I-Rent-You/assets/14111169/57214f4e-aff0-4ac5-bc55-95b01ecb5631)
![3](https://github.com/sgalle16/I-Rent-You/assets/14111169/bb6205dd-87f9-4801-9a24-71fb350fa9fe)
![4](https://github.com/sgalle16/I-Rent-You/assets/14111169/60e0f410-7d22-420b-89cb-08e024aa95ea)
![5](https://github.com/sgalle16/I-Rent-You/assets/14111169/c6eb2601-4eaa-47f0-b74b-674d6b01234a)
![6](https://github.com/sgalle16/I-Rent-You/assets/14111169/cece91ee-9b35-467f-b170-f2ceb589bf5b)


## 3. Repository 
You can access our project's GitHub repository by clicking on the following link: 

[I-Rent-You Github Repository](https://github.com/sgalle16/I-Rent-You)

In the repository, you'll find the following information:

**Commits:** Browse through the commit history, where each team member has made contributions with descriptive and clear comments.

**README File:** This file contains crucial information for setting up and running the program. 

## 4. Video 
[Link](https://youtu.be/ZskOMBb6nLk)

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
For a more detailed review of Sprint 3 Review, please visit the [Sprint 3 Retrospective](https://github.com/sgalle16/I-Rent-You/wiki/Retrospective#sprint-3) page.
