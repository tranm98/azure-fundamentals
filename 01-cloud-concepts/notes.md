# Cloud Concepts\\
## **1.What is Cloud Computing?**\\
Cloud computing is the delivery of computing services over the internet. These services can include virtual machines, databases, storage, networking and more.\\
**Why is cloud computing beneficial?**\\
One of the biggest benefits of cloud computing is that the organization does not have to purchase and maintain all of the physical infrastructure.\\
Setting up an on-premises environment can be expensive. One would need hardware, physical space and an IT team to maintain it. The need for security or security measures may also be required.\\
With cloud computing, the providers handles the underlying physical infrastructure, and the organization can focus more on what it actually needs to run.\\
Another big advantage is the flexibility. It allows an organization to scale their resources up or down depending on the demand of having to purchase enough hardware to support the increased workload.\\
EX. one a regular day at a small boutique having only one register is sufficient but on Black Friday the need for extra would be extremely useful.\\
## **2.Shared Responsibility Model**\\
How responsibilities are divided between the cloud provider and the consumer. How much each side is responsible for depends on the type of service being used.\\
**On-Premises**\\
With an on-premises environment, the organization is responsible for everything, from the physical infrastructure to the data.\\
This includes:\\
-Hardware and physical infrastructure\\
-Networking\\
-Security\\
-Operatiing Systems\\
-Applications\\
-Data\\
Example: A company that owns and operates its own servers in an office or datacenter is responsible for maintaining the equipment, securing the environment, and managing the software running on it. \\
**Infrastructure as a Service(IaaS)**\\
With IaaS, the cloud provider handles the physical infrastructure, while the consumer is responsible for managing the environment running on it.\\
EX. Microsoft manages the physical datacenters, but the customer is responsible for the operating system, applications and data on their virtual machines.\\
EX. A company using Amazon Web Services (AWS) EC2 virtual machines can rent computing resources instead of purchasing physical servers. AWS manages the underlying infrastructure, while the company manages its virtual machines and the software running on them.\\ 
**Platform as a Service(PaaS)**\\
PaaS shifts even more responsibility to the cloud provider. The provider manages the physical infrastructure, operating system, and platform.\\
This allows the customer to focus more on their applications and data instead of managing the underlying environment. \\
Example: A company using Azure App Service can deploy a web application without having to manage the physical servers or operating system. Microsoft manages the underlying platform while the company focuses on its application and data \\
**Software as a Service(SaaS)** \\
SaaS puts most of responsibilities onto the provider. The provider manages the infrastructure, platform, and configurations within the service.\\
Examples:\\
-Shopify: Businesses can use shopify to manage their online store, products, inventory and order without managing the servers or even physical infrastructure.\\
-Microsoft 365: An organization can use Outlook and Word without managing the servers or even physical infrastructure.\\
**Mental Notes**\\
Shared responsibility is similar to a sliding scale where you start at on-premise and as you go towards SaaS more and more responsibility is placed on the provider. However, that doesn't mean the customer has zero responsibility. Your data and access still matter regardless of which service you're using. \\
An interesting distinction: Shopify as a customer, too\\
Something I found interesting is that shopify isn't just a SaaS provider. Shopify also relies on cloud infrastructure providers. They went from AWS to Google Cloud.\\
**3. Cloud Deployment Models**\\
There are 4 cloud deployment models: public, private, hybrid and multicloud.\\
1. Public Cloud- Public cloud infrastructure is porvided by a cloud provider and used by multiple customers. Ex. an organization using Microsoft Azure is using a public cloud service. Underyling infrastucture is shared but each customer environment and data are logically isolated.\\
2. Private Cloud- An infrastructure dedicated to one organization. This gives more control over its environment and how its resources are managed. \\
3. Hybrid Cloud- combines private or pn-premises infrastructure with public cloud services. Ex: a company might keep certain systems in its datacenter while using Azure for additional computing resources or applications.\\
4. Multicloud - when an organization uses multiple cloud providers. Ex: a company might use both Azure and AWS\\
**4. Consumption-Based Model**\\
The idea of paying for cloud resources you actually use instead of having to purchase all the infrastructure upfront.\\
It's kind of like a restaurant where you could buy enough ingredients to prepare 1000 meals, even if you don't make that, or you could order based on what you need.\\
Cloud computing works similarly which grants flexibility to organizations and helps them avoid paying for resources they don't need.\\
**5.Scalability**\\
Scalability is the ability to increase or decrease computing resources based on demand.\\
For example, a website might normally need two virtual machines but require ten during a period of increased traffic.\\
With cloud computing, the organization can scale up when demand increases and scale back down when traffic returns to normal.\\
This is one of the reasons cloud computing is so useful: organizations don't necessarily need to maintain enough physical hardware to handle their maximum possible demand all the time.\\
**6.Cloud Pricing Models**\\
There are different pricing approaches depending on how an organization wants to use and pay for its resources.\\
- Pay-as-you-go: You pay for the resources you consume without making a long-term commitment. This provides flexibility because you can adjust your usage as needed.\\
- Reserved Pricing: You commit to using certain resources for a specified period. In exchange, you may receive discounted pricing compared to pay-as-you-go rates. This can be useful when an organization knows it will need certain resources consistently and wants more predictable costs.\\
**Key Takeaways**\\
- Cloud computing provides services like virtual machines, databases, and storage over the internet.\\
- Organizations can avoid large upfront infrastructure costs and reduce the amount of physical hardware they need to maintain.\\
- The shared responsibility model explains how responsibilities are divided between the customer and cloud provider.\\
- IaaS, PaaS, and SaaS differ in how much of the underlying environment the provider manages.\\
- Public, private, hybrid, and multicloud describe different ways organizations use cloud infrastructure.\\
- Consumption-based pricing means paying for the resources you actually use.\\
- Scalability allows organizations to adjust resources based on demand.\\
- A company can provide SaaS to its customers while relying on another provider's cloud infrastructure behind the scenes.
