# Create orders from PDF purchase orders with Verso

An n8n workflow template for [Verso](https://versopage.com).

Verso reads the PDF purchase orders your customers send by email or upload, ties every value to the place it is printed on the page, and asks a person about anything doubtful. It then posts each approved order as JSON to this workflow, which looks up the first line's article in your system, creates the order with the idempotency key Verso sent, and answers Verso only after the order exists. A failed order never shows as delivered, and when your system honours the idempotency key, a retry never creates a second order.

## Who it is for

- A distributor or wholesaler whose customer orders arrive as PDFs and are typed into an ERP or order system by hand.
- An n8n or ERP consultant who connects Verso to a client's system.

## What you need

- A Verso account, with a connector whose endpoint is this workflow's webhook. Start at https://versopage.com.
- An n8n instance, cloud or self-hosted. The workflow uses only n8n's core nodes, at node versions n8n 2.49.9 ships.
- Your system's HTTP API: a way to look up an article, a way to create an order, and a credential n8n can send in a header.

## How to set it up

1. In n8n, import `verso-n8n-workflow.json` into a new workflow. Its notes explain each step.
2. Create a Header Auth credential with the header name and value your Verso connector sends, and attach it to the Verso delivery node.
3. In the Target address node, replace https://target.example.com with your system's base address.
4. Attach your system's credential to the Look up and Create nodes.
5. Change the Look up address and the Create body to match your system's API. The example sends the order number as `external_reference` and each line's article number and quantity.
6. Keep Look up and Create together under 30 seconds, the time Verso waits for an answer unless the connector sets another wait.
7. Activate the workflow, copy its production webhook URL, and enter it as your connector's endpoint in Verso.

## How Verso reads the answer

- 201: the order exists. Verso marks the document Delivered and never sends it again.
- 422: your system refused the lookup or the create. The document reads Rejected and your team is told; once the cause is fixed, an admin sends it again.
- 503: a later try may succeed, for example after a timeout or a 5xx from your system. Verso sends it again with the same Idempotency-Key, a limited number of times.

What Verso sends, every field of the payload and every status code are on the integration guide: https://versopage.com/integration-guide/

## License

MIT. See [LICENSE](LICENSE).
