# Taghouse Order Desk (prototype)

Live: https://ronit07.github.io/taghouse-order-desk/

A prototype I built with Claude for Taghouse International, my father's printing and design firm in Mumbai.
Orders there get posted in the company's WhatsApp group and copied by hand onto paper job cards. This prototype shows
what an automated version could look like:

1. **Order intake**: an order posted in the WhatsApp group (English or Hinglish) becomes a digital job card with the product, product sample, quantity, material, needed-by date, projected time and the export person who owns the order. Missing details are flagged, with a reply ready to post in the group.
2. **Approval starts production**: one click approves the job card instead of a paper sign-off, and flags it if the projected ready date misses the deadline.
3. **Production board**: Design check, Printing, Finishing, Packing, Dispatched, with late jobs flagged.
4. **Updates**: each stage change writes an email to the export person, ready to send.

## Honest status
- The orders here are made-up samples, not real customer data.
- Reading a new pasted message uses Claude and only works in the Claude-hosted version. On this page the four saved orders work.
- I tried automating the order process with the firm's 5-person order team before, and it didn't stick: I had limited time,
  and there wasn't much interest yet. This prototype is rough too. The lesson I took: start with the one step staff
  actually want fixed. I plan to rebuild it properly when I'm back in India after I graduate.

Single HTML file, no build step. State is saved in your browser's local storage.
