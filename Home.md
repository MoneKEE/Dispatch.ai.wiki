# Welcome to the Freight-Dispatcher wiki!

## Background

The truck dispatch workflow automation usually involves coordinating between multiple parties such as shippers, dispatchers, drivers, and customers. The objective of this system is to automate the planning, scheduling, and monitoring of truck deliveries from origin to destination. Typically, a dispatch workflow might include assigning trucks based on load capacity, selecting routes, real-time tracking of trucks, managing driver shifts, and automating the communication between all parties involved. In addition to automating the truck dispatch workflow, the system should also manage the process of identifying and negotiating rates between shippers and trucking companies.

## Initial Assumptions:
* **The company operates a fleet of trucks and wants to automate the dispatch of these trucks.**
* **The system needs to assign trucks based on factors like capacity, route, driver availability, and order urgency.**
* **Real-time tracking and status updates are required to optimize the process.**
* **Integration with existing fleet management software or IoT devices (e.g., GPS) may be necessary.**
* **Manual intervention is minimized, with most of the workflow automated through system-generated notifications.**
* **The system should allow for dynamic rate negotiation either through:**
    1. Pre-defined rates: Set rules and templates for certain types of jobs that auto-fill rates.
    2. Real-time negotiations: Provide an interface for shippers and carriers to negotiate rates directly through the platform (bid/offer system)
* **Rate calculation is based on various factors:**
    1. Load size and type (e.g., refrigerated, hazardous, etc.)
    2. Distance and route conditions
    3. Current market trends
    4. Driver availability and experience
    5. Fuel costs and potential surcharges (e.g., tolls)
    6. Any other relevant costs (like penalties for delays)

*  **This automated system will need to integrate dispatch workflows with rate management, so that once a rate is agreed upon, the truck can be dispatched without further manual intervention.**