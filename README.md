# Invented Yet?

Free prior-art patent search: describe an invention in plain English and find the closest earlier patents.

**Open the tool: https://inventedyet.com**

This repository only holds the web page. Searches run on small open models (BM25, PaECTER, bge-small and a
patent-trained reranker) on the site's own server; no paid or third-party AI service sees your text, and searches
are not stored. `api.json` holds the address of that server.

Data: Google Patents Public Data (IFI CLAIMS Patent Services and Google), CC BY 4.0.
Search aid only, not legal advice.
