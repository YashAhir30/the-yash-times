# THE YASH TIMES
A local n8n prototype for gathering Hindi and English news and finding possible duplicate stories before editorial review.

## What is included
- **Setup:** Creates the news and feed-health data tables.
- **News collection:** Reads RSS feeds, normalizes articles, and checks for previously seen items.
- **Duplicate dry run:** Uses Ollama with BGE-M3 to find potentially overlapping articles across languages. A similarity score is not a verified duplicate.

## Try it locally
1. Install n8n and Ollama, and download the embedding model with `ollama pull bge-m3`.
2. Import the three JSON files in order. Run the setup once in a fresh test project; select the corresponding Data Table in each imported node. Use `vp_feed_health` for the feed-health save node and `vp_news_items` for the other table references.
3. Check the Ollama URL in the embedding node. If n8n is inside Docker on macOS and Ollama is on the host, use `http://host.docker.internal:11434` in place of the loopback host.
4. Use the manual triggers first. Review candidate pairs before grouping any stories. Separate coverage from independent sources can corroborate a story and should not be discarded.

The scheduled trigger is disabled in the portfolio export. These workflows do not publish to Instagram. The repository contains workflow definitions, not live news tables, credentials, or execution data.
