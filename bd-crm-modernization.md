# Brazilian Direct

At Brazilian Direct, a family flooring business, I consulted alongside its development team on a CRM rebuild. I built integrations connecting accepted quotes, orders, and QuickBooks invoices, along with Gemini-assisted email triage that prepares replies for staff to review. The work became part of the client's MVP.

I was interested in how the business moved between a sale, its accounting records, and the conversations happening around it. Those activities depend on the same customer and transaction, even when they happen in different applications. My work brought that context into the CRM so staff could follow an order and prepare a reply with the relevant information in front of them.

## From an accepted quote to an invoice

I worked on the quote-to-order flow and the QuickBooks Online integration that carries the sale into accounting. An accepted quote needs to become an order the team can work with, then an invoice attached to the correct customer and transaction. Following that sequence meant understanding how the business's records corresponded to the objects expected by QuickBooks.

I mapped customer and order records into the invoice payload and connected the resulting invoice back to the CRM order. I wanted staff to be able to follow the sale across those systems from the record they were already using. That required handling both the data sent to QuickBooks and the response returned after the invoice was created. The CRM's order view brings the linked quote, line items, totals, and QuickBooks status together, so staff can see the accounting connection alongside the details of the sale.

![Brazilian Direct CRM order view with customer, line items, related quote, and QuickBooks status](./assets/brazilian-direct/order-and-accounting.png)

<p align="center"><sub>The CRM's order view, using sample records in a local preview.</sub></p>

## Helping the sales team handle incoming email

I also built a Gemini-assisted workflow for incoming email and customer-portal messages. It classifies the communication and prepares a reply using the relevant customer or quote context. The proposed response is saved as a draft, where staff can review, edit, send, or reject it. The classification includes a category, confidence level, and reason for the suggestion, giving the reviewer something to examine alongside the wording of the reply.

I wanted the draft to support the relationship the team already had with the customer. The review screen brings classification, customer and quote links, and the editable reply together. Someone answering a question can check the underlying record, adjust the wording, and decide what to send.

<p align="center"><img src="./assets/brazilian-direct/email-draft-review.png" alt="Email classification, linked quote and customer context, and an editable draft with send and reject controls" width="760"></p>
<p align="center"><sub>The staff review screen, with a sample message and draft reply.</sub></p>

```mermaid
flowchart LR
    quote[Accepted quote] --> order[Order]
    order --> invoice[QuickBooks Online invoice]
    inbound[Email or portal message] --> draft[Gemini classification and draft]
    draft --> review[Staff review and editing]
    review --> reply[Reply sent]
```

## Integrating with the existing application

The CRM uses Symfony 7 and API Platform, with Symfony Messenger handling background work such as email processing and draft generation. I built within the application's existing services, entities, and handlers, working alongside the development team responsible for maintaining the platform. Understanding those conventions was part of understanding how to contribute effectively to the rebuild.

The development environment uses Docker Compose, fixtures, and integration checks. QuickBooks payload checks and tests with the external service disconnected let us examine the mapping locally. I could work through the customer and order data, inspect the proposed invoice payload, and check how the integration handles a response before involving the external accounting system.

## What shipped

The quote-to-order work, QuickBooks invoice integration, and email triage with staff review became part of the client's MVP. My contribution connected work that staff already understood across sales, accounting, and customer communication.

[Get in touch](mailto:evanjcosgrove@gmail.com) · [More case studies](./README.md)
