# MPERP

MPERP is a Windows application for running a garment business. An operator can receive fabric, record where it is stored, schedule production from a garment recipe, invoice a customer and trace the accounting entries. This repository documents the application and its built-in assistant, **EvE**.

## What EvE does

Open **Ask EvE** anywhere in MPERP and ask a question in everyday language. EvE can find an invoice, compare sales across two periods, or help prepare a purchase order. You can follow up in the same conversation. If a figure looks unusual, you can open the records behind it.

### From a question to the invoices

> Compare net sales for February and March. Show me the invoices.

EvE identifies the requested periods and asks the ERP to calculate net sales from recorded invoices and credits. The answer includes document references you can open to inspect the available line items. Check the dates and books EvE selected before using the comparison.

### From a request to a purchase order

> Order 12 units of FAB-01 from SUP-01 at ₹45 each.

These are example codes. In the application, use an item and supplier from your own directory.

1. EvE looks up the item and supplier and asks for missing details, such as the delivery location.
2. It shows a draft with the supplier, location, quantity and unit price. You can check the details before anything is posted.
3. When you choose **Post purchase order**, MPERP validates and records the order. Receiving the fabric is a separate step in Purchasing.

### When something goes wrong

> Why did my customer receipt fail?

EvE looks for a recent error recorded by the ERP, shows the validation message and suggests what to check. If several transactions could match, provide the receipt reference or the time of the attempt.

## How it works on the PC

A local **Qwen2.5 1.5B** model runs on the CPU through **llama.cpp**. It interprets the question and selects an ERP tool. MPERP’s **Node.js** services read **SQLite** records, calculate totals and apply the same posting rules used by the transaction forms. Historical records are read-only. Separate market-research tools use the internet when you request public prices or news.
