Below is a concise documentation-style page that explains Availability Sets, Fault Domains, and Update Domains in Azure. You can adapt this for your organization’s wiki, knowledge base, or internal documentation site.

---

# Understanding Availability Sets, Fault Domains, and Update Domains in Azure

Azure provides several high-availability features to ensure your virtual machines (VMs) remain up and running, even in cases of planned maintenance or unplanned outages. Two critical concepts that make this possible within an **Availability Set** are **Fault Domains** and **Update Domains**.

## 1. What is an Availability Set?

An **Availability Set** is a logical grouping of two or more VMs that helps ensure your application remains online during hardware or software failures. When you place your VMs into an Availability Set, Azure automatically distributes them across multiple **Fault Domains** and **Update Domains**.  

**Key benefits of using Availability Sets**:
- **Fault isolation**: Protects against rack-level failures (power, cooling, network).
- **Maintenance isolation**: Minimizes downtime during Azure’s planned maintenance events.
- **Uptime SLA**: With two or more VMs in an Availability Set, you qualify for Azure’s 99.95% uptime SLA for your VMs.

## 2. Fault Domains

A **Fault Domain (FD)** is a logical grouping of the underlying physical hardware that shares a common power source and network switch. By placing your VMs across multiple Fault Domains, you reduce the risk that a hardware failure (like a rack-level power outage) will bring down all VMs simultaneously.

### Key Points
- Think of a Fault Domain as a **single point of hardware failure**.
- Azure typically assigns each VM in an Availability Set to different Fault Domains automatically.
- The default number of Fault Domains varies by region; most regions currently offer up to **3 Fault Domains**.

## 3. Update Domains

An **Update Domain (UD)** is a logical grouping that Azure uses to sequentially apply patches and software updates. Azure never reboots two VMs in the same Update Domain at the same time. This approach ensures that part of your application remains online during planned maintenance.

### Key Points
- Azure updates VMs **one Update Domain at a time**.
- If you have five Update Domains (0 through 4), Azure will update UD0 first, then UD1, and so on, ensuring at least four of the five UDs remain running.
- By default, Azure assigns a **maximum of 5 Update Domains** for an Availability Set; however, you can configure up to 20.

## 4. How Fault Domains and Update Domains Work Together

When you create an Availability Set, Azure automatically balances VMs across both Fault and Update Domains. For instance, if you specify 2 Fault Domains and 5 Update Domains, Azure will distribute VMs in such a way that no single domain (fault or update) hosts too many of your VMs.

In practice, this means:
- In the event of a **rack failure** (Fault Domain outage), only a portion of your VMs are impacted.
- During **planned maintenance** (Update Domain restarts), only a portion of your VMs is rebooted at a time.

This combination helps achieve high availability while ensuring that your application remains accessible.

## 5. Availability Set vs. Availability Zones

While Availability Sets solve many redundancy challenges within a single Azure region’s data center, **Availability Zones** provide even higher resilience by spanning multiple data centers within the same region. Availability Zones can protect against larger-scale failures but may incur additional design complexity. If you’re looking to combine both strategies, you can use **zones** for more critical workloads and **sets** for workloads that only need protection within a single data center campus.

## 6. Best Practices

1. **Use multiple VMs**: Make sure to place at least two VMs in an Availability Set to gain Azure’s uptime SLA. A single VM does not qualify.
2. **Spread across tiers**: Distribute front-end and back-end VMs across multiple Fault and Update Domains.
3. **Consider scaling out**: If you anticipate more VMs in the future, plan your Update Domains accordingly (e.g., increase from the default 5 up to 20 if needed).
4. **Monitor with Azure Advisor**: The Azure Advisor tool can flag VMs not placed in an Availability Set or Availability Zone.

## 7. Additional Resources

- [Microsoft Docs: Manage the availability of virtual machines](https://learn.microsoft.com/azure/virtual-machines/manage-availability)
- [Microsoft Docs: High availability for applications](https://learn.microsoft.com/azure/architecture/checklist/availability)
- [Microsoft Docs: Introduction to Availability Zones](https://learn.microsoft.com/azure/availability-zones/az-overview)

---

**Summary**: By using Availability Sets, you help ensure high availability through the distribution of your VMs across different Fault Domains and Update Domains. Fault Domains protect your VMs from localized hardware failures, while Update Domains minimize downtime during routine maintenance. Adopting both is crucial for achieving a robust, resilient application architecture on Azure.