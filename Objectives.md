
Create a Microsoft Fabric workspace and configure storage and permissions.

Build a Fabric Lakehouse and load AdventureWorks datasets programmatically using notebooks.

Create and configure a Fabric Data Agent connected to Lakehouse tables.

Improve the agent’s responses using instructions and example queries.

Publish the agent and test it programmatically via API calls inside a Fabric notebook.

ontoso Analytics, a retail insights team, is transitioning its reporting workflows to Microsoft Fabric to improve data accessibility for analysts and business managers. The team wants to enable natural‑language data exploration so non‑technical users can get insights without writing SQL or navigating dashboards.

To achieve this, the team decides to build an intelligent analytics assistant powered by a Fabric Data Agent. The first step in this process is to prepare the underlying data in a Fabric Lakehouse. As outlined in the Fabric data agent tutorial, they begin by creating and populating a Lakehouse, which will hold curated retail datasets such as sales transactions, product inventory, and store profiles. This Lakehouse serves as the governed, centralized data source for downstream tasks.

Once the Lakehouse is set up, the next step is to make it accessible to conversational systems and automation tools. The team accomplishes this by creating a Fabric Data Agent and adding the Lakehouse as its connected data source, enabling secure, governed access to the data. This configuration allows the Data Agent to understand and query the Lakehouse content, forming the foundation for building natural‑language experiences across the organization.

With the Lakehouse connected through the Fabric Data Agent, Contoso can now integrate the agent into analytics applications, Copilot experiences, and internal tools—empowering business users to ask questions like “Show me today’s sales for the south region” or “Identify the lowest‑stock products across all stores” and receive data‑driven answers instantly.