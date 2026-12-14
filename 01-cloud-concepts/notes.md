# Cloud Concepts

## 1. What is Cloud Computing?

Cloud computing is the delivery of computing services over the internet. These services can include virtual machines, databases, storage, networking, and more.

### Why is cloud computing beneficial?

One of the biggest benefits of cloud computing is that organizations don't have to purchase and maintain all of their own physical infrastructure.

Setting up an on-premises environment can be expensive. You would need hardware, physical space, and an IT team to maintain it. Security measures would also be necessary to protect the equipment and infrastructure.

With cloud computing, the provider handles the underlying physical infrastructure, and the organization can focus more on what it actually needs to run.

Another big advantage is flexibility. Organizations can scale their resources up or down depending on demand instead of having to purchase enough hardware to support their maximum possible workload.

**Example:** On a regular day, a small boutique might only need one register. However, on Black Friday, having additional registers would be extremely useful. Cloud computing works in a similar way by allowing organizations to increase their resources when demand increases and scale back down afterward.

## 2. Shared Responsibility Model

The shared responsibility model describes how responsibilities are divided between the cloud provider and the consumer. How much each side is responsible for depends on the type of service being used.

### On-Premises

With an on-premises environment, the organization is responsible for everything, from the physical infrastructure to the data.

This includes:

- Hardware and physical infrastructure
- Networking
- Security
- Operating systems
- Applications
- Data

**Example:** A company that owns and operates its own servers in an office or datacenter is responsible for maintaining the equipment, securing the environment, and managing the software running on it.

### Infrastructure as a Service (IaaS)

With IaaS, the cloud provider handles the physical infrastructure, while the consumer is responsible for managing the environment running on it.

**Example:** Microsoft manages the physical datacenters, but the customer is responsible for the operating system, applications, and data on their virtual machines.

Another example is a company using Amazon Web Services (AWS) EC2 virtual machines. The company can rent computing resources instead of purchasing physical servers. AWS manages the underlying infrastructure, while the company manages its virtual machines and the software running on them.

### Platform as a Service (PaaS)

PaaS shifts even more responsibility to the cloud provider. The provider manages the physical infrastructure, operating system, and platform.

This allows the customer to focus more on their applications and data instead of managing the underlying environment.

**Example:** A company using Azure App Service can deploy a web application without having to manage the physical servers or operating system. Microsoft manages the underlying platform, while the company focuses on its application and data.

### Software as a Service (SaaS)

SaaS puts most of the underlying responsibilities on the provider. The provider manages the infrastructure, platform, and application.

The customer still has responsibilities, though, such as managing their data, access, permissions, and configurations within the service.

**Examples:**

- **Shopify:** Businesses can use Shopify to manage their online stores, products, inventory, and orders without managing the servers or physical infrastructure.
- **Microsoft 365:** An organization can use applications like Outlook and Word without managing the underlying servers or physical infrastructure.

### Mental Notes

Shared responsibility is similar to a sliding scale. You start at on-premises, and as you move toward SaaS, more and more responsibility is placed on the provider.

However, that doesn't mean the customer has zero responsibility. Your data and access still matter regardless of which service you're using.

**An interesting distinction: Shopify as a customer, too**

Something I found interesting is that Shopify isn't just a SaaS provider. Shopify also relies on cloud infrastructure providers. Shopify has used AWS historically and has moved toward Google Cloud for its infrastructure.

This means Shopify can provide SaaS to businesses while also relying on another provider's cloud infrastructure behind the scenes.

## 3. Cloud Deployment Models

There are four cloud deployment models: public, private, hybrid, and multicloud.

### 1. Public Cloud

Public cloud infrastructure is provided by a cloud provider and used by multiple customers.

**Example:** An organization using Microsoft Azure is using a public cloud service. The underlying infrastructure is shared, but each customer's environment and data are logically isolated.

### 2. Private Cloud

Private cloud infrastructure is dedicated to one organization.

This gives the organization more control over its environment and how its resources are managed.

### 3. Hybrid Cloud

Hybrid cloud combines private or on-premises infrastructure with public cloud services.

**Example:** A company might keep certain systems in its own datacenter while using Azure for additional computing resources or applications.

### 4. Multicloud

Multicloud is when an organization uses multiple cloud providers.

**Example:** A company might use both Microsoft Azure and Amazon Web Services (AWS).

## 4. Consumption-Based Model

The consumption-based model is the idea of paying for the cloud resources you actually use instead of having to purchase all the infrastructure upfront.

I think of it like a restaurant where you could buy enough ingredients to prepare 1,000 meals, even if you don't end up making that many. Or you could order based on what you actually need.

Cloud computing works similarly, which gives organizations flexibility and helps them avoid paying for resources they don't need.

## 5. Scalability

Scalability is the ability to increase or decrease computing resources based on demand.

For example, a website might normally need two virtual machines but require ten during a period of increased traffic.

With cloud computing, the organization can scale up when demand increases and scale back down when traffic returns to normal.

This is one of the reasons cloud computing is so useful: organizations don't necessarily need to maintain enough physical hardware to handle their maximum possible demand all the time.

## 6. Cloud Pricing Models + Business Model Expenses

There are different pricing approaches depending on how an organization wants to use and pay for its resources.

### Pay-as-you-go

You pay for the resources you consume without making a long-term commitment. This provides flexibility because you can adjust your usage as needed.

### Reserved Pricing

You commit to using certain resources for a specified period. In exchange, you may receive discounted pricing compared to pay-as-you-go rates.

This can be useful when an organization knows it will need certain resources consistently and wants more predictable costs.

## Capital Expenses(CapEx)
This refers to money spent on major, long=term assets: equipment, technology or even property. It's basically a lumpsum of money paid upfront, or through financing, that is a purchase that benefits the company for more than one tax year, a fixed asset.

It appears on a balance sheet and is considered an asset for accounting purposes. It can deprciate overtime, so the IRS expects it to be deducted over a number of years.

Real world examples are: you might need a larger work space, more equipment or maybe even a vehicle.

## Operating Expenses (OpEx)
These are costs that a company incurs overtime, from just normal business operations. These include and are not limited to rent, electric bill, payroll and insurance. They can be fixed or a variable and are used for a certain duration of time. 

OpEx resides on an income statement, as an expense for accounting purposes. So because of this the IRS will allow businesses that earn a profit to deduct expenses.

## 7. Benefits of Cloud Computing

Cloud computing isn't just about not having to buy your own servers. There are several other benefits that make it useful for businesses, especially when it comes to keeping services running, handling changes in demand, and managing resources.

### High Availability

High availability is about keeping a service up and running with as little downtime as possible.

Think about an online store. If one server has a problem, you don't want the entire website to become unavailable. Cloud providers offer options like redundancy and availability zones to help reduce the chance of an outage affecting everything.

**Mental note:** Availability is about whether a service is accessible when people need it.

### Scalability and Elasticity

We already covered scalability in Section 5, but there's another term worth knowing: elasticity.

Scalability is the ability to increase or decrease resources based on demand. Elasticity is the ability to adjust those resources as demand changes, often automatically.

**Example:** Imagine that same boutique during Black Friday. It needs more registers when customers start piling in, but it doesn't need all of them running once the rush is over.

That's the general idea behind elasticity: resources can adjust to what's actually needed instead of staying at peak capacity all the time.

### Reliability

Reliability is about how dependable a service is, including how well it handles problems and recovers when something goes wrong.

Cloud providers offer features like backups, replication, and disaster recovery to help protect data and restore services.

**Example:** If a business experiences a system failure, having backups and a recovery plan can make a huge difference. Instead of losing everything, it has a way to restore its data and get back up and running.

**Mental note:** High availability is about keeping a service accessible. Reliability is about being dependable, even when things don't go as planned.

### Predictability

One thing businesses need to be able to do is plan ahead. Cloud computing provides tools that help organizations monitor their resource usage, estimate costs, and keep track of performance.

For example, a business can look at its previous usage to get an idea of what its cloud bill might look like next month.

Of course, costs aren't automatically predictable just because you're using the cloud. If a business isn't monitoring its resources, it can still end up with a surprisingly expensive bill. (Definitely something to remember!)

### Security and Governance

Moving to the cloud doesn't mean security becomes someone else's problem entirely. Remember the shared responsibility model? That still applies here.

Cloud providers offer tools to help protect resources, such as encryption, firewalls, identity management, and access controls. Organizations are still responsible for making sure their own data and access permissions are properly managed.

Governance is a little different. It's about setting rules and making sure cloud resources are being used the way an organization intends.

**Example:** A company might restrict who can access certain resources or create policies that prevent employees from deploying resources in unapproved regions.

### Manageability

Manageability is about how easy it is to manage and maintain cloud resources.

Instead of having to do everything manually, administrators can use tools like the Azure portal, command-line tools, templates, and automation.

**Example:** When I created my Azure storage account for the static website lab, I used the Azure portal to configure the storage account and enable static website hosting. That's one example of managing cloud resources through a graphical interface.

Administrators can also automate repetitive tasks, which saves time and helps keep things consistent.

### Sustainability

Sustainability is about using resources more efficiently and reducing unnecessary waste.

Cloud providers operate large datacenters and can optimize how computing resources are used. Businesses can also scale down or shut off resources when they aren't needed instead of keeping extra hardware running all the time.

**Example:** If a business only needs additional computing power during busy periods, it can reduce those resources when demand drops.

**Mental note:** The cloud can help organizations use resources more efficiently, but that doesn't mean unlimited cloud usage has no environmental impact.

## 8. Key Takeaways

- Cloud computing provides services like virtual machines, databases, and storage over the internet.
- Organizations can avoid large upfront infrastructure costs and reduce the amount of physical hardware they need to maintain.
- The shared responsibility model explains how responsibilities are divided between the customer and cloud provider.
- IaaS, PaaS, and SaaS differ in how much of the underlying environment the provider manages.
- Public, private, hybrid, and multicloud describe different ways organizations use cloud infrastructure.
- Consumption-based pricing means paying for the resources you actually use.
- Scalability allows organizations to adjust resources based on demand, while elasticity can automate those adjustments.
- High availability is about keeping services accessible, while reliability is about being dependable and recovering when problems occur.
- Cloud tools can help organizations monitor costs and performance, manage resources, apply security controls, and use resources more efficiently.
- A company can provide SaaS to its customers while relying on another provider's cloud infrastructure behind the scenes.
- Cloud computing can shift spending from large upfront capital investments toward ongoing operational expenses. It doesn't mean a company eliminates all CapEx.
